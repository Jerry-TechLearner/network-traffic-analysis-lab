# Lab 05 – Kali Linux Deployment and Network Connectivity Verification

## 1. Overview
This lab deployed Kali Linux as the security-testing workstation and verified the basic network path between lab systems. Kali was connected to the same isolated Proxmox bridge as Windows, with pfSense providing the default gateway.

## 2. Objectives
- Create a Kali Linux VM in Proxmox.
- Configure virtual hardware suitable for security tools.
- Install Kali Linux and complete initial setup.
- Verify its IP address and routing table.
- Test connectivity to pfSense, Windows, and the Internet.
- Prepare the environment for Wireshark exercises.

## 3. Kali VM Configuration

| Setting | Value |
|---|---|
| VM name | `KALI01` |
| VM ID | `102` |
| Guest OS | Kali Linux |
| Firmware | OVMF (UEFI) |
| Machine type | Q35 |
| CPU | 2 cores, host type |
| Memory | 4096 MB (4 GB) |
| Disk | 50 GB VirtIO SCSI |
| Network | VirtIO on `vmbr1` |
| QEMU Guest Agent | Enabled |

The disk was ultimately configured as 50 GB rather than the earlier 40 GB planning value.

## 4. Kali Installation
The Kali installer was started from the attached installation ISO. The guided installation used:
- Graphical installation and English language.
- Hostname: `kali01`.
- Domain name: left blank.
- Local user: `cyberadmin`.
- Local time zone: `Asia/Kathmandu` where available.
- Guided partitioning using the available virtual disk.
- A single-partition layout for the lab VM.
- GRUB installation to the VM's virtual disk.

The installation ISO was detached after installation so the VM would boot from its virtual disk. No password is included in this report.

## 5. Network Placement

| Device | Address | Role |
|---|---|---|
| pfSense LAN | `192.168.10.1` | Default gateway |
| Windows 10 | `192.168.10.100` | Client/target |
| Kali Linux | `192.168.10.102` in the later lab configuration | Security-testing workstation |

The Kali address should be rechecked against the current VM if the environment has since changed.

## 6. Connectivity Verification
The verification workflow included:

```bash
ip addr
ip route
ping -c 4 192.168.10.1
ping -c 4 192.168.10.100
ping -c 4 8.8.8.8
ping -c 4 google.com
```

These checks identify the assigned address, default route, gateway reachability, client-to-client communication, routed external connectivity, and DNS resolution.

The project proceeded to Wireshark fundamentals after the Kali environment and basic lab connectivity checks were established. The available project record does not preserve a complete packet-loss transcript for every Kali ping, so exact ping statistics are not asserted here.

## 7. Security Considerations
- Kali was connected to the isolated `vmbr1` network.
- Scanning and attack simulations were intended only for lab-owned targets.
- Windows and Kali operated behind the pfSense lab gateway.
- Kali was designated as the security-testing source for subsequent exercises.

## 8. Evidence
Include only screenshots actually saved. Relevant evidence may include the Proxmox VM list, Kali VM hardware tab, Kali desktop, `ip addr`, `ip route`, and connectivity checks.

Suggested locations: `Screenshots/01-Proxmox/` and `Screenshots/04-Kali/`.

## 9. Conclusion
Kali Linux was deployed as the lab's security-testing workstation and attached to the isolated internal bridge. Together with Windows 10 and pfSense, it completed the core environment needed for later traffic generation and analysis.

**Lab status:** Kali VM deployment and initial network verification completed.
