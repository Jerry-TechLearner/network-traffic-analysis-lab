# Lab 06 – Wireshark Fundamentals and First Packet Capture

## 1. Overview
This lab introduced Wireshark as the primary packet-capture and network-analysis tool. A first capture was generated from the Windows 10 lab client, and common protocol display filters and Follow TCP Stream were introduced.

The capture created in this exercise became the baseline packet file used in the following deep packet analysis lab.

## 2. Objectives
- Identify the correct network interface for packet capture.
- Start and stop a live packet capture.
- Generate controlled network traffic.
- Recognize ARP, ICMP, DNS, and TCP packets.
- Apply Wireshark display filters.
- Reconstruct a TCP conversation using Follow TCP Stream.
- Save a packet capture in PCAPNG format.

## 3. Lab Environment

| Component | Address / Role |
|---|---|
| pfSense LAN | `192.168.10.1` – default gateway |
| Windows 10 | `192.168.10.100` – traffic-generation and capture workstation |
| Kali Linux | Lab security-testing workstation |
| Wireshark | Packet capture and analysis |
| Npcap | Windows packet-capture driver |

For the initial exercise, Wireshark was installed and used on the Windows 10 VM. Npcap was selected during installation to provide packet-capture access to the Windows network interface.

## 4. Traffic Generation
A capture was started on the Windows Ethernet interface. The following commands were used to generate basic network traffic:

```cmd
ping 192.168.10.1
ping 192.168.10.101
ping google.com
```

The second command was intended to target the Kali VM's current address; the address should be adjusted if the Kali lease differs.

These tests generate traffic useful for recognizing ARP activity, ICMP Echo Requests and Replies, DNS queries and responses, and TCP traffic from normal background network activity. The capture was stopped after the test traffic was generated.

## 5. Wireshark Display Filters

| Filter | Purpose |
|---|---|
| `arp` | Display Address Resolution Protocol packets |
| `icmp` | Display ping request and reply packets |
| `dns` | Display DNS queries and responses |
| `tcp` | Display TCP packets |

Display filters change which packets are shown; they do not remove packets from the underlying capture.

## 6. TCP Stream Inspection
A TCP packet was selected and the following Wireshark option was used:

**Right-click packet → Follow → TCP Stream**

Follow TCP Stream reconstructs the application conversation carried by the selected TCP connection, where payload is available and supported by Wireshark's dissectors. This helps an analyst review a bidirectional conversation without inspecting every packet individually.

## 7. Saving the Capture
The initial capture was saved in PCAPNG format using the filename:

`Lab6_FirstCapture.pcapng`

The subsequent Lab 07 exercise explicitly reused this capture as its starting point for packet-by-packet inspection. The original PCAPNG file should be retained locally as primary evidence. It is excluded from the current Git upload until its contents have been reviewed for sensitive data.

## 8. Analysis Concepts Introduced

| Protocol | Function |
|---|---|
| ARP | Resolves an IPv4 address to a MAC address on the local network |
| ICMP | Supports diagnostics such as ping |
| DNS | Resolves hostnames to IP addresses |
| TCP | Provides reliable, connection-oriented transport |
| UDP | Provides connectionless transport |
| HTTP | Transfers web content without transport encryption |
| HTTPS/TLS | Protects application data using encryption |

The first capture focused on basic network activity and protocol recognition. Detailed field-by-field inspection was carried forward into Lab 07.

## 9. Evidence
Include only screenshots actually captured and saved. Suggested evidence includes the live-capture interface, `arp`, `icmp`, `dns`, and `tcp` filter results, the Follow TCP Stream window, and the saved `Lab6_FirstCapture.pcapng` file.

Suggested screenshot location: `Screenshots/06-Wireshark/`.

## 10. Limitations and Evidence Handling
The initial exercise was a fundamentals capture, not a full protocol investigation. Detailed interpretation of Ethernet, IPv4, ICMP, DNS, and TCP fields was performed in Lab 07.

Original packet captures may contain hostnames, DNS history, internal addresses, and authentication-related material. The raw PCAPNG file should remain private until inspected and sanitized for publication.

## 11. Conclusion
Wireshark was introduced as the packet-analysis platform for the project. A first packet capture was generated, common display filters were applied, and Follow TCP Stream was used to reconstruct a TCP conversation. The resulting PCAPNG capture became the baseline artifact for Lab 07's deeper packet analysis.

**Lab status:** Wireshark fundamentals and the first packet-capture exercise completed; detailed packet-field analysis continued in Lab 07.
