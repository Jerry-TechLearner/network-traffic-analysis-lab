# Lab 03 – pfSense Installation and Network Configuration

## 1. Overview
This lab installed pfSense on the Proxmox virtual machine and configured its WAN and LAN interfaces. The LAN was assigned a separate IPv4 subnet, and DHCP and DNS services were configured to support the lab clients.

## 2. Objectives
- Install pfSense on its virtual disk.
- Assign the correct WAN and LAN interfaces.
- Configure the internal LAN subnet.
- Enable DHCP for lab clients.
- Configure DNS and verify name resolution.
- Understand routing, NAT, default gateways, and DNS forwarding.

## 3. Lab Environment

| Component | Configuration |
|---|---|
| Firewall/router VM | `PFSENSE01` |
| WAN interface | `vtnet0` on `vmbr0` |
| LAN interface | `vtnet1` on `vmbr1` |
| Home network | `192.168.1.0/24` |
| Lab network | `192.168.10.0/24` |

## 4. Installation
The VM was started from the attached pfSense installation media. The installation included selecting the install option, accepting the default keymap, selecting ZFS, choosing a stripe layout for the single virtual disk, selecting the 20 GB disk, and confirming installation. The ISO was detached before rebooting into the installed system.

VLAN setup was skipped because VLANs were not required for this project.

## 5. Interface Assignment

| pfSense interface | Proxmox adapter | Bridge | Role |
|---|---|---|---|
| `vtnet0` | `net0` | `vmbr0` | WAN |
| `vtnet1` | `net1` | `vmbr1` | LAN |

## 6. IP Addressing and DHCP

| Setting | Observed/configured value |
|---|---|
| WAN | `192.168.1.71/24` (DHCP lease during initial setup) |
| LAN | `192.168.10.1/24` |
| LAN subnet | `192.168.10.0/24` |
| DHCP | Enabled on LAN |
| DHCP range | `192.168.10.100–192.168.10.200` |

The LAN was moved away from the home network's `192.168.1.0/24` subnet to avoid overlapping address spaces.

## 7. WebConfigurator Setup

| Setting | Value |
|---|---|
| Hostname | `PFSENSE01` |
| Domain | `lab.local` |
| Primary DNS | `1.1.1.1` |
| Secondary DNS | `8.8.8.8` |
| Time zone | `Asia/Kathmandu` |
| WAN configuration | DHCP |
| LAN address | `192.168.10.1` |
| DNS Resolver | Enabled |

The default administrative password was changed during setup. Credentials are intentionally not included in this report.

## 8. Verification and Troubleshooting
The pfSense console displayed:
- WAN: `vtnet0` – `192.168.1.71/24`
- LAN: `vtnet1` – `192.168.10.1/24`

The Windows client later confirmed that it received its lab address and used pfSense as its gateway and DNS server.

An initial Windows test showed that gateway and public-IP connectivity worked, while hostname resolution failed. This isolated the issue to DNS rather than basic IP routing. The pfSense web setup wizard was then completed with upstream DNS servers `1.1.1.1` and `8.8.8.8`, and DNS Resolver was enabled. Subsequent `nslookup google.com` and `ping google.com` tests succeeded; the recorded lookup returned `142.250.66.14`.

## 9. Key Findings
- WAN and LAN were assigned to the intended virtual interfaces.
- The lab LAN used a distinct `192.168.10.0/24` subnet.
- DHCP was configured for `192.168.10.100–192.168.10.200`.
- The Windows client used `192.168.10.1` as its gateway and DNS server.
- Initial DNS failure was isolated and resolved through pfSense DNS configuration.
- Routing/NAT and DNS resolution were verified from Windows after configuration.

## 10. Evidence
Include only screenshots actually saved. Relevant evidence may include the pfSense console, interface assignments, LAN/DHCP configuration, setup wizard, DNS Resolver settings, and Windows `nslookup` output.

Suggested locations: `Screenshots/02-pfSense/` and `Screenshots/03-Windows/`.

## 11. Conclusion
pfSense was installed and configured as the gateway for the isolated lab network. WAN connected to the home network through `vmbr0`, while LAN provided the `192.168.10.0/24` network through `vmbr1`. DHCP and DNS services were configured, and the initial DNS issue was resolved.

**Lab status:** pfSense installation, interface assignment, LAN addressing, DHCP, and DNS configuration completed.
