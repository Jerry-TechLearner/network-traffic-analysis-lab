# Lab 02 – Network Infrastructure Design and pfSense VM Deployment

## 1. Overview
This lab introduced the network architecture required for the Network Traffic Analysis environment and deployed a virtual pfSense firewall/router in Proxmox. The firewall prevents lab clients from being placed directly on the home network and provides a controlled path between the isolated lab segment and the external network.

## 2. Objectives
- Understand switching, routing, default gateways, DHCP, and NAT.
- Design separate WAN and LAN networks.
- Deploy the pfSense virtual machine.
- Connect its WAN and LAN adapters to the correct Proxmox bridges.
- Verify the VM hardware before installation.

## 3. Target Architecture

```text
                    Internet
                       |
                 Home Router
                       |
                    vmbr0
                       |
                 pfSense WAN
                  PFSENSE01
                 pfSense LAN
                       |
                    vmbr1
                       |
          +------------+------------+
          |                         |
     Windows 10                  Kali Linux
     Client/Target                Security VM
```

`vmbr0` represents the external/home-network side. `vmbr1` represents the isolated lab network. pfSense routes traffic between these networks and provides firewall, NAT, and DHCP services.

## 4. Why pfSense Was Introduced
A virtual bridge behaves like a Layer 2 switch. It allows connected systems to communicate within the same network, but it does not provide routing to other networks by itself.

pfSense was introduced to provide:
- Routing between the lab LAN and WAN.
- Network Address Translation (NAT).
- DHCP address assignment for lab clients.
- DNS forwarding/resolution.
- Stateful firewall policy enforcement.

## 5. pfSense VM Design

| Setting | Configuration |
|---|---|
| VM name | `PFSENSE01` |
| Guest OS | pfSense CE (2.7.2 in original plan) |
| CPU | 2 cores |
| Memory | 4 GB |
| Virtual disk | 20 GB |
| Firmware | OVMF (UEFI) |
| Network model | VirtIO |
| WAN bridge | `vmbr0` |
| LAN bridge | `vmbr1` |

The first network adapter was connected to `vmbr0`. A second VirtIO adapter was added and connected to `vmbr1`. The Proxmox firewall option on these virtual NICs was disabled for this lab design, with pfSense serving as the lab firewall.

## 6. Implementation
1. Reviewed the planned WAN/LAN architecture.
2. Created the `PFSENSE01` virtual machine.
3. Configured its CPU, memory, disk, firmware, and virtual hardware.
4. Connected the first network adapter to `vmbr0`.
5. Added a second network adapter connected to `vmbr1`.
6. Reviewed the VM hardware before starting installation.

## 7. Hardware Verification

| Proxmox device | Bridge | Intended role |
|---|---|---|
| `net0` | `vmbr0` | WAN |
| `net1` | `vmbr1` | LAN |

This adapter order was later reflected inside pfSense as `vtnet0` for WAN and `vtnet1` for LAN.

## 8. Security Considerations
- Lab clients were designed to connect to the internal `vmbr1` bridge.
- WAN and LAN interfaces were kept separate.
- Scanning and attack simulations were intended to remain within the controlled environment.
- The management network was not intended to be a target for attack simulations.

## 9. Evidence
Include only screenshots actually saved. Relevant evidence may include the pfSense VM creation confirmation page and Proxmox hardware tab showing `net0` on `vmbr0` and `net1` on `vmbr1`.

Suggested location: `Screenshots/01-Proxmox/`.

## 10. Conclusion
The network design and pfSense VM deployment established the routing and firewall component required for the lab. The two-adapter design separated the external WAN side from the internal lab LAN.

**Lab status:** Network architecture and pfSense VM deployment completed. pfSense installation and interface configuration are documented in Lab 03.
