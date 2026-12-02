# Lab 09 — SMB Authentication Failure and Detection

## 1. Executive Summary

This investigation demonstrates how repeated failed SMB authentication attempts can be identified and correlated using network traffic analysis and Windows Security Event Logs.

A controlled authentication test was performed against a Windows 10 lab machine using Kali Linux as the client. Five intentionally incorrect password attempts were generated against a dedicated local test account, followed by one successful authentication.

Wireshark captured the SMB2/NTLMSSP authentication exchanges, while Windows Security Event Viewer recorded the corresponding authentication events.

### Key findings

| Finding | Result |
|---|---|
| SMB service | Accessible on TCP 445 |
| Failed authentication attempts | 5 |
| Successful authentication attempts | 1 |
| SMB protocol | SMB2 |
| Authentication mechanism | NTLMSSP |
| Windows failed logon events | Event ID 4625 — 5 entries |
| Windows successful logon event | Event ID 4624 — 1 corresponding entry |
| Logon type | 3 — Network |
| Source IP | 192.168.10.102 |
| Destination IP | 192.168.10.100 |
| Test account | WORKGROUP\labtest |

**Conclusion:** The five failed authentication attempts and subsequent successful authentication were observable in both the network capture and Windows Security logs. This demonstrates a practical method for investigating repeated SMB authentication failures.

---

## 2. Lab Environment and Network Topology

### Infrastructure

| Component | Configuration |
|---|---|
| Virtualization platform | Proxmox VE |
| Firewall/router | pfSense |
| Attacker/client | Kali Linux |
| Target | Windows 10 |
| Packet analysis tool | Wireshark |
| Network authentication tool | smbclient |
| Host investigation tool | Windows Event Viewer |

### Network addressing

| Device | IP address | Role |
|---|---|---|
| pfSense LAN | 192.168.10.1 | Default gateway |
| Kali Linux | 192.168.10.102 | SMB client / test attacker |
| Windows 10 | 192.168.10.100 | SMB server / target |

The test was performed inside the isolated home lab network.

### Account used

- Username: `labtest`
- Domain/workgroup: `WORKGROUP`
- Purpose: Controlled SMB authentication testing
- Password: Disposable lab-only credentials

No production accounts or real user passwords were used.

---

## 3. Objective

The objectives of this investigation were:

1. Verify SMB connectivity between Kali Linux and Windows 10.
2. Establish a legitimate successful SMB authentication baseline.
3. Generate five controlled failed authentication attempts.
4. Capture SMB2 and NTLMSSP traffic using Wireshark.
5. Identify the network indicators of failed and successful authentication.
6. Correlate packet evidence with Windows Security Event IDs 4625 and 4624.
7. Develop detection logic and recommend defensive controls.

---

## 4. SMB Service Verification

Before conducting the authentication test, SMB connectivity was verified from Kali Linux.

### Commands executed

On Windows PowerShell:

```powershell
Get-Service LanmanServer
Get-NetTCPConnection -LocalPort 445 -State Listen
```

On Kali Linux:

```bash
nc -zv 192.168.10.100 445
nmap -p 445 192.168.10.100
```

The SMB service was accessible on TCP port 445.

### Share enumeration

A legitimate authentication test was performed:

```bash
smbclient -L //192.168.10.100 -U labtest
```

The server returned the following shares:

| Share | Type |
|---|---|
| ADMIN$ | Disk |
| C$ | Disk |
| IPC$ | IPC |

The subsequent SMB1 workgroup-listing message indicated that the legacy SMB1 browsing operation was unavailable. It did not invalidate the successful SMB2 connection and share enumeration.

**Finding:** SMB connectivity and legitimate authentication were established before generating failed authentication attempts.

---

## 5. Controlled Authentication Test

The test consisted of five incorrect password attempts followed by one legitimate successful authentication.

### Failed authentication attempts

Executed on Kali Linux:

```bash
for i in {1..5}; do
    smbclient -L //192.168.10.100 -U labtest%WrongPassword123
    sleep 2
done
```

The server rejected the incorrect credentials.

The expected authentication failure message was:

```text
NT_STATUS_LOGON_FAILURE
```

### Successful authentication

After the five failures, a legitimate authentication was performed:

```bash
smbclient -L //192.168.10.100 -U labtest
```

The correct disposable lab password was entered.

The server returned the available SMB shares, confirming successful authentication.

### Authentication sequence

| Attempt | Authentication result |
|---|---|
| 1 | Failed |
| 2 | Failed |
| 3 | Failed |
| 4 | Failed |
| 5 | Failed |
| 6 | Successful |

Total authentication attempts: **6**

Failed attempts: **5**

Successful attempts: **1**

---

## 6. Wireshark Packet Analysis

### Capture configuration

The packet capture was performed on the Kali Linux network interface.

Display filter:

```text
ip.addr == 192.168.10.100 && tcp.port == 445
```

For SMB2 analysis:

```text
smb2
```

### Failed authentication packet sequence

One failed authentication exchange was examined in detail.

| Packet No. | Direction | Wireshark Info | Interpretation |
|---|---|---|---|
| 7801 | Kali ? Windows | Session Setup Request, NTLMSSP_NEGOTIATE | Client initiates authentication |
| 7802 | Windows ? Kali | STATUS_MORE_PROCESSING_REQUIRED, NTLMSSP_CHALLENGE | Server sends authentication challenge |
| 7803 | Kali ? Windows | Session Setup Request, NTLMSSP_AUTH | Client sends NTLM authentication response |
| 7804 | Windows ? Kali | STATUS_LOGON_FAILURE | Server rejects authentication |

### Important packet findings

**Packet 7801 — NTLMSSP_NEGOTIATE**

The client initiates the SMB session setup and negotiates NTLM authentication.

**Packet 7802 — NTLMSSP_CHALLENGE**

Windows responds with an NTLM challenge. `STATUS_MORE_PROCESSING_REQUIRED` is an intermediate authentication status, not an authentication failure.

**Packet 7803 — NTLMSSP_AUTH**

The client submits its NTLM authentication response for:

```text
WORKGROUP\labtest
```

**Packet 7804 — STATUS_LOGON_FAILURE**

The Windows SMB server rejects the authentication attempt.

The NTSTATUS value is:

```text
0xC000006D
```

This identifies the generic logon failure status.

### Repeated failure detection

Wireshark identified:

- Five `STATUS_LOGON_FAILURE` responses.
- The same target Windows machine.
- The same source Kali machine.
- The same test account.

This provides packet-level evidence of repeated failed SMB authentication attempts.

### Successful authentication packet

The final successful Session Setup Response contained:

```text
NT Status: STATUS_SUCCESS (0x00000000)
Command: Session Setup (1)
Session Id: 0x0000380000000015
Acct: labtest
Domain: WORKGROUP
Host: KALI01
```

Interpretation:

- `STATUS_SUCCESS` confirms successful authentication.
- `labtest` identifies the authenticated account.
- `WORKGROUP` identifies the account's workgroup context.
- `KALI01` identifies the client hostname reported in the SMB authentication exchange.
- The Session ID identifies the established SMB session.

Wireshark reported an approximately 3.2 ms response time for this successful exchange.

### Network analysis conclusion

The packet capture clearly demonstrates the difference between failed and successful SMB authentication.

| Authentication | NTSTATUS | Interpretation |
|---|---|---|
| Failed | 0xC000006D | STATUS_LOGON_FAILURE |
| Successful | 0x00000000 | STATUS_SUCCESS |

The NTLM password itself was not transmitted in plaintext. NTLM uses a challenge-response authentication mechanism.

---

## 7. Windows Security Event Log Analysis

After analyzing the network traffic, Windows Security Event Viewer was used to investigate the same authentication activity from the target machine's perspective.

Location:

```text
Event Viewer
  ? Windows Logs
    ? Security
```

The Security log was filtered using:

```text
4624,4625
```

### Event ID 4625 — Failed Logon

Five failed logon events were identified for the `labtest` account.

Relevant event information:

| Field | Observed value |
|---|---|
| Event ID | 4625 |
| Account | labtest |
| Logon Type | 3 |
| Source Network Address | 192.168.10.102 |
| Authentication activity | Failed |
| Destination | Windows 10 — 192.168.10.100 |

Logon Type 3 represents a network logon.

The source network address matched the Kali Linux machine used in the test.

### Event ID 4624 — Successful Logon

The corresponding successful logon event was located by comparing its timestamp with the successful authentication observed in Wireshark.

The event contained the relevant network and system information.

Important fields included:

- Account Name: `labtest`
- Account Domain: `WORKGROUP`
- Logon Type: 3
- Source Network Address: `192.168.10.102`
- Workstation information, where populated
- Authentication package information

### Event correlation

The initial successful event examined was unrelated to the test. After matching timestamps between Wireshark and Windows Event Viewer, the correct 4624 event was identified.

This is an important investigation lesson: Event IDs should not be correlated based only on their type or account name. Timestamp, account, logon type, and source address should also be checked.

---

## 8. Cross-Layer Evidence Correlation

The most important outcome of this investigation is that network-level and host-level evidence independently confirmed the controlled authentication activity.

| Investigation indicator | Wireshark | Windows Security |
|---|---|---|
| Five failed attempts | Five STATUS_LOGON_FAILURE responses | Five Event ID 4625 entries |
| Successful authentication | STATUS_SUCCESS | Corresponding Event ID 4624 |
| Source machine | 192.168.10.102 | 192.168.10.102 |
| Destination machine | 192.168.10.100 | Windows target |
| Account | WORKGROUP\labtest | WORKGROUP\labtest |
| Network logon | SMB2 Session Setup | Logon Type 3 |

### Correlation conclusion

The following evidence is consistent across both sources:

1. Kali Linux initiated SMB authentication requests.
2. Windows rejected five authentication attempts.
3. Windows recorded five failed logon events.
4. A subsequent authentication was accepted.
5. The successful authentication was visible in both the packet capture and Windows Security logs.
6. The source IP address and account details matched.

**This confirms that the controlled SMB authentication sequence was successfully captured and correlated across network and endpoint evidence.**

---

## 9. Attack Timeline

The following timeline represents the sequence of activities performed during the investigation. Exact timestamps should be taken from the original PCAP and Windows event records when publishing a timestamped incident timeline.

| Sequence | Activity | Evidence |
|---|---|---|
| 1 | SMB connectivity verified | TCP 445 connectivity test |
| 2 | Legitimate SMB authentication established | SMB share enumeration |
| 3 | First incorrect authentication attempt | NTLMSSP exchange and 4625 |
| 4 | Second incorrect authentication attempt | NTLMSSP exchange and 4625 |
| 5 | Third incorrect authentication attempt | NTLMSSP exchange and 4625 |
| 6 | Fourth incorrect authentication attempt | NTLMSSP exchange and 4625 |
| 7 | Fifth incorrect authentication attempt | NTLMSSP exchange and 4625 |
| 8 | Legitimate authentication performed | STATUS_SUCCESS and 4624 |
| 9 | Packet and event correlation completed | PCAP and Security logs |

### Investigation classification

This was a controlled password-guessing simulation.

The activity demonstrates indicators associated with brute-force attempts, but it does not establish that an actual unauthorized attacker compromised the machine.

---

## 10. Detection Logic

A defender can use the observed indicators to identify suspicious SMB authentication activity.

### Network-level detection

Monitor SMB2 Session Setup responses for repeated authentication failures.

Relevant Wireshark display filter:

```text
smb2.nt_status == 0xc000006d
```

This filter can be used to isolate failed SMB2 authentication responses where the Wireshark version exposes the field.

For broader inspection:

```text
ip.addr == 192.168.10.100 && tcp.port == 445
```

### Host-level detection

Monitor Windows Security events:

- Event ID 4625 — Failed logon.
- Event ID 4624 — Successful logon.

Prioritize events where:

- Logon Type is 3.
- The target account is the same across repeated failures.
- The source IP address remains the same.
- Multiple failures occur within a short period.
- A successful logon follows repeated failures.

### Example detection rule

A basic SIEM detection concept:

```text
IF
    Event ID = 4625
    AND Logon Type = 3
GROUP BY
    Source IP
    Target Account
WITHIN
    5 minutes
TRIGGER
    When failed attempts >= 5
THEN
    Generate SMB authentication failure alert
```

A second correlation rule can identify a successful logon following the failures:

```text
IF
    Multiple Event ID 4625 events
    AND a subsequent Event ID 4624
    AND the same source IP and account
THEN
    Raise priority for investigation
```

These are illustrative detection thresholds for this lab, not universal security standards. Production environments should tune thresholds based on normal authentication patterns, account lockout policies, and business requirements.

### Detection limitations

- A single failed login is not proof of malicious activity.
- Legitimate users can generate repeated failures because of expired passwords or misconfigured services.
- Distributed password guessing can originate from multiple IP addresses.
- Event log retention and auditing configuration affect available evidence.
- Encrypted SMB traffic can limit visibility into application-level details for network monitoring, depending on the capture point and encryption configuration.

---

## 11. Security Risks Identified

SMB authentication failures can indicate several potential security issues:

1. Password guessing against exposed SMB services.
2. Unauthorized attempts to access administrative shares.
3. Repeated authentication attempts against valid accounts.
4. Password reuse or weak password practices.
5. Potential lateral movement attempts within an internal network.

The presence of `ADMIN$` and `C$` during share enumeration also demonstrates why administrative shares and account privileges should be controlled carefully.

This investigation did not demonstrate unauthorized access to those administrative shares; it demonstrated successful authentication and share enumeration.

---

## 12. Remediation and Defensive Recommendations

### 12.1 Restrict SMB network access

- Allow TCP 445 only from trusted networks and devices.
- Block unnecessary SMB access between network segments.
- Do not expose SMB directly to the public internet.
- Review Windows Defender Firewall inbound SMB rules.

### 12.2 Strengthen authentication security

- Use unique, strong passwords.
- Apply an appropriate account lockout or smart lockout policy.
- Avoid shared administrative accounts.
- Remove unused local accounts.
- Apply least-privilege permissions.

### 12.3 Harden SMB configuration

- Disable SMB1 wherever it is not required.
- Prefer modern SMB2/SMB3 configurations.
- Enable SMB signing where appropriate.
- Use SMB encryption where required by the environment.
- Keep Windows security updates current.

### 12.4 Improve monitoring

- Enable auditing for successful and failed logons.
- Monitor Windows Security Event IDs 4624 and 4625.
- Monitor repeated failures from the same source.
- Correlate network and endpoint logs.
- Forward important security logs to a centralized SIEM platform.

### 12.5 Improve incident response

When repeated SMB authentication failures are detected:

1. Identify the source IP address.
2. Identify the targeted account.
3. Determine whether the activity is legitimate or suspicious.
4. Check for a subsequent successful authentication.
5. Review the account's privileges and accessed resources.
6. Investigate other activity from the same source.
7. Contain the source or disable compromised credentials when justified.
8. Document findings and preserve relevant evidence.

---

## 13. Evidence and Project Files

### Packet capture

Save the original capture as:

```text
PCAPs/Lab09-SMB-Authentication-Attack.pcapng
```

### Screenshots

Use the existing permanent screenshot structure.

```text
Screenshots/
+-- 01-Proxmox/
+-- 02-pfSense/
+-- 03-Windows/
¦   +-- Lab09-Windows-SMB-Service-Status.png
¦   +-- Lab09-Windows-Event-4625-Failed-Logon.png
¦   +-- Lab09-Windows-Event-4624-Successful-Logon.png
¦   +-- Lab09-Windows-Logon-Auditing-Enabled.png
+-- 04-Kali/
¦   +-- Lab09-Kali-SMB-Connectivity-Test.png
+-- 05-Ubuntu/
+-- 06-Wireshark/
+-- 07-Attacks/
    +-- Lab09-SMB-Port-Verification.png
    +-- Lab09-SMB-Successful-Authentication.png
    +-- Lab09-SMB-Failed-Authentication.png
    +-- Lab09-Wireshark-SMB-Authentication-Attempts.png
    +-- Lab09-Wireshark-SMB-Authentication-Failure.png
```

Only retain screenshot entries for evidence actually captured.

### Recommended project report location

```text
Documentation/Reports/Lab-09-SMB-Authentication-Investigation.md
```

---

## 14. Lessons Learned

Through this investigation, the following practical skills were demonstrated:

- Verifying SMB service availability using Nmap and Netcat.
- Enumerating SMB shares using smbclient.
- Understanding SMB2 Session Setup and NTLMSSP negotiation.
- Identifying NTLM authentication challenges and responses.
- Recognizing `STATUS_LOGON_FAILURE` and `STATUS_SUCCESS`.
- Capturing and filtering SMB traffic in Wireshark.
- Investigating Windows Security Event IDs 4624 and 4625.
- Correlating network packet evidence with endpoint security logs.
- Developing a basic authentication failure detection rule.
- Recommending defensive controls for SMB services.

---

## 15. Final Conclusion

This lab successfully demonstrated how repeated SMB authentication failures can be investigated through packet-level analysis and Windows endpoint security logs.

Five controlled failed authentication attempts were generated against the Windows 10 target, followed by one successful authentication using the dedicated test account.

Wireshark captured the corresponding SMB2/NTLMSSP exchanges and identified five `STATUS_LOGON_FAILURE` responses and one `STATUS_SUCCESS` response.

Windows Security Event Viewer independently recorded five Event ID 4625 failures and the corresponding Event ID 4624 successful network logon.

The matching account, source address, logon type, and event timing provided the necessary correlation between the two evidence sources.

**Final outcome:** A complete controlled SMB authentication investigation was performed, captured, analyzed, and documented. The findings demonstrate practical knowledge of network traffic analysis, Windows security auditing, authentication monitoring, and basic threat detection.