# Lab 04 – Windows 10 Client Deployment and Configuration

## 1. Overview
This lab installed and configured the Windows 10 virtual machine as the primary client and later target workstation for network-security exercises. The VM was connected to the isolated lab network and configured with VirtIO drivers and guest integration tools.

## 2. Objectives
- Install Windows 10 on the Proxmox VM.
- Complete OOBE using a local account.
- Install VirtIO guest tools and verify device status.
- Confirm Windows obtains its network configuration from pfSense.
- Test gateway connectivity, external IP connectivity, and DNS resolution.

## 3. Virtual Machine Configuration

| Setting | Value |
|---|---|
| Proxmox VM name | `WIN10-CLIENT01` |
| Guest OS | Windows 10 |
| Firmware | OVMF (UEFI) |
| Machine type | Q35 |
| TPM | Version 2.0 |
| CPU | 2 cores, host type |
| Memory | 6144 MB |
| Disk | 40 GB VirtIO SCSI |
| Network | VirtIO on `vmbr1` |
| QEMU Guest Agent | Enabled |

## 4. Windows Installation
Windows Setup was booted from the installation ISO. The VirtIO storage driver was loaded during setup so Windows could detect the virtual disk. Windows was installed to the 40 GB virtual disk and OOBE was completed using a local account.

The operating-system hostname observed later in `ipconfig /all` was `DESKTOP-A6H07UE`. The Proxmox VM name remained `WIN10-CLIENT01`.

## 5. VirtIO Guest Tools
The VirtIO guest tools ISO was attached to the VM. The bundled installer `virtio-win-guest-tools.exe` was used to install guest drivers and integration components.

The user confirmed that installation completed and Device Manager displayed no yellow warning icons afterward.

## 6. Network Configuration

| Setting | Observed value |
|---|---|
| IPv4 address | `192.168.10.100` |
| Subnet mask | `255.255.255.0` |
| Default gateway | `192.168.10.1` |
| DHCP server | `192.168.10.1` |
| DNS server | `192.168.10.1` |
| Adapter | Red Hat VirtIO Ethernet Adapter |
| Connection-specific suffix | `home.arpa` |

The client was placed on the intended `192.168.10.0/24` lab network.

## 7. Connectivity Testing and DNS Troubleshooting

| Test | Recorded result |
|---|---|
| `ping 192.168.10.1` | Successful |
| `ping 8.8.8.8` | Successful |
| `ping google.com` – initial test | Failed because DNS resolution was unavailable |
| `nslookup google.com` – after pfSense DNS configuration | Successful |
| `ping google.com` – after DNS configuration | Successful |

The initial failure distinguished IP connectivity from DNS name resolution. Windows could reach the gateway and an external IP address, but could not initially resolve a hostname. After pfSense DNS configuration, Windows successfully queried the pfSense DNS service.

## 8. Security and Operational Notes
- The Windows client was connected to the isolated lab bridge.
- A local lab account was used for repeatable testing.
- No real production credentials are documented here.
- VirtIO drivers were installed to support the virtual hardware.
- The VM was prepared as a client/target for later controlled exercises.

## 9. Evidence
Include only screenshots actually saved. Relevant evidence may include OOBE screens, Windows desktop, VirtIO installation, Device Manager, `ipconfig /all`, successful gateway ping, external IP ping, and successful `nslookup`.

Suggested location: `Screenshots/03-Windows/`.

## 10. Conclusion
The Windows 10 VM was installed and integrated into the isolated lab network. VirtIO guest tools were installed, and the client obtained `192.168.10.100/24` from pfSense. Initial DNS troubleshooting demonstrated the difference between IP connectivity and name resolution. After pfSense DNS configuration was corrected, hostname resolution and external connectivity tests succeeded.

**Lab status:** Windows client deployment, VirtIO installation, DHCP verification, and DNS/connectivity validation completed.
