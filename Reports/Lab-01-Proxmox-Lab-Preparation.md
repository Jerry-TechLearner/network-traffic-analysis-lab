# Lab 01 – Proxmox Lab Preparation and Isolated Network Design

## 1. Overview
This lab established the virtualization foundation for the Network Traffic Analysis project. The existing Proxmox VE host was prepared for a dedicated virtual environment. The key design requirement was to keep experimental traffic separate from the normal home network.

## 2. Objectives
- Review the Proxmox host and existing network configuration.
- Plan a virtual network for packet analysis and controlled security testing.
- Create an isolated Linux bridge for lab VMs.
- Design the Windows 10 analysis workstation.

## 3. Lab Environment

| Component | Configuration |
|---|---|
| Hypervisor | Proxmox VE 9.1.6 at project start |
| Host CPU | Intel Core i7-4790 @ 3.60 GHz |
| Host memory | 24 GB DDR3 |
| Lab storage allocation | Approximately 100 GB |
| Management bridge | `vmbr0` |
| Internal lab bridge | `vmbr1` |
| Windows VM | `WIN10-CLIENT01` |

Proxmox was already installed before this project began. This lab focused on preparing its networking and virtual-machine design.

## 4. Isolated Network Design

The existing `vmbr0` bridge connected the Proxmox host to the physical home network. A second bridge, `vmbr1`, was created as an internal-only Layer 2 segment.

| Setting | `vmbr1` value |
|---|---|
| Type | Linux Bridge |
| Bridge ports | Empty |
| IPv4/CIDR | Not configured |
| Gateway | Not configured |
| Autostart | Enabled |
| VLAN aware | Disabled |

Leaving the bridge-port field empty means `vmbr1` is not directly attached to a physical network interface. VMs attached to it can communicate on the internal virtual segment without being directly placed on the home LAN.

## 5. Windows Analysis Workstation Design

| Setting | Configuration |
|---|---|
| VM ID | `100` |
| Name | `WIN10-CLIENT01` |
| Guest OS | Windows 10 |
| Firmware | OVMF (UEFI) |
| Machine type | Q35 |
| TPM | Version 2.0 |
| CPU | Host, 2 cores |
| Memory | 6144 MB (6 GB) |
| Disk | 40 GB |
| SCSI controller | VirtIO SCSI Single |
| Network adapter | VirtIO |
| Bridge | `vmbr1` |
| QEMU Guest Agent | Enabled |

The VM configuration was reviewed before creation. The review confirmed the intended OS, firmware, chipset, CPU, memory, disk, VirtIO media, and isolated network attachment.

## 6. Implementation and Verification
1. Reviewed the Proxmox host and management network.
2. Created the `vmbr1` Linux bridge.
3. Verified that it had no physical bridge port, IP address, or gateway.
4. Confirmed autostart was enabled and VLAN awareness was disabled.
5. Created the Windows 10 VM using the planned virtual hardware.
6. Reviewed the VM configuration before creating it.
7. Confirmed the VM was connected to `vmbr1`, not directly to the home-network bridge.

## 7. Security and Design Considerations
- Lab systems were intended to use the isolated bridge rather than connect directly to the home LAN.
- VirtIO was selected for efficient paravirtualized disk and network I/O.
- Attack simulations were restricted to systems under the user's control.

## 8. Evidence
Include only screenshots actually saved. Relevant evidence may include the Proxmox network page showing `vmbr1`, the bridge configuration, and the Windows VM summary/hardware page.

Suggested locations: `Screenshots/01-Proxmox/` and `Screenshots/03-Windows/`.

## 9. Conclusion
The Proxmox environment was prepared for a segmented network-analysis lab. The internal bridge provided a dedicated virtual network, and the Windows 10 workstation was designed to use that isolated segment. This established the foundation for deploying a firewall and additional lab systems.

**Lab status:** Proxmox lab preparation, isolated bridge creation, and Windows VM design completed.
