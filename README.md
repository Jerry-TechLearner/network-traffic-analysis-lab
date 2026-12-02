# Network Traffic Analysis Lab

A hands-on cybersecurity home lab focused on network traffic monitoring, packet analysis, network security investigation, and understanding common network-based attack patterns.

Built using Proxmox VE, pfSense, Kali Linux, Windows 10, and Wireshark.

## Project Overview

This project documents the design, deployment, configuration, and investigation activities performed in a virtualized network security lab.

The primary objective was to develop practical skills in network traffic analysis by generating controlled network activity, capturing packets, examining network protocols, and correlating packet-level observations with endpoint security events.

The lab provides a controlled environment for studying normal network communication and identifying suspicious or potentially malicious patterns.

## Lab Architecture

The environment is hosted on a Proxmox VE virtualization platform.

### Network Topology

```text
                  Home / Upstream Network
                           |
                        vmbr0
                           |
                    pfSense Firewall
                     WAN | LAN
                         |
                       vmbr1
                  192.168.10.0/24
                         |
              +----------+----------+
              |                     |
        Windows 10 VM             Kali Linux VM
        192.168.10.100            192.168.10.102
              |                     |
              +----------+----------+
                         |
                     Wireshark
                 Traffic Analysis
```

### Proxmox Virtualization Environment

![Proxmox dashboard showing Kali Linux VM hardware configuration](Screenshots/01-Proxmox/21-CreatingVM(KALI01)-Hardware-tab.png)

*Proxmox VE dashboard displaying Proxmox dashboard,3 virtual machines that will be used in this lab.*


### pfSense Firewall Configuration

![pfSense LAN interface configuration](Screenshots/02-pfSense/02-LAN-Configured.png)

*pfSense WAN & LAN interface configuration for the isolated network.*


### Lab Components

| Component | Purpose |
|---|---|
| Proxmox VE | Virtualization platform hosting the lab |
| pfSense | Firewall, routing, and network gateway |
| Windows 10 | Target workstation and endpoint event investigation |
| Kali Linux | Security testing and controlled traffic generation |
| Wireshark | Packet capture and network protocol analysis |

### Network Configuration

| Device / Interface | IP Address |
|---|---|
| pfSense LAN | 192.168.10.1/24 |
| Windows 10 | 192.168.10.100/24 |
| Kali Linux | 192.168.10.102/24 |
| Lab network | 192.168.10.0/24 |
| Proxmox bridge for upstream connectivity | vmbr0 |
| Isolated lab network bridge | vmbr1 |

## Lab Exercises

The project was completed through 11 documented lab exercises.

| Lab | Exercise | Focus |
|---|---|---|
| 01 | [Lab 01 – Proxmox Lab Preparation](Reports/Lab-01-Proxmox-Lab-Preparation.md) | Virtualization host preparation and lab planning |
| 02 | [Lab 02 – Network Infrastructure and pfSense VM Deployment](Reports/Lab-02-Network-Infrastructure-and-pfSense-VM-Deployment.md) | Virtual network design and firewall deployment |
| 03 | [Lab 03 – pfSense Installation and Configuration](Reports/Lab-03-pfSense-Installation-and-Configuration.md) | Firewall installation, interface configuration, and network services |
| 04 | [Lab 04 – Windows 10 Client Deployment](Reports/Lab-04-Windows-10-Client-Deployment.md) | Windows endpoint deployment and connectivity verification |
| 05 | [Lab 05 – Kali Linux Deployment and Network Connectivity](Reports/Lab-05-Kali-Linux-Deployment-and-Network-Connectivity.md) | Security testing workstation deployment |
| 06 | [Lab 06 – Wireshark Fundamentals and First Capture](Reports/Lab-06-Wireshark-Fundamentals-and-First-Capture.md) | Packet capture, display filters, and initial traffic inspection |
| 07 | [Lab 07 – Deep Packet Analysis](Reports/Lab-07-Deep-Packet-Analysis.md) | Detailed examination of network communication |
| 08 | [Lab 08 – Port Scanning Analysis](Reports/Lab-08-Port-Scanning-Analysis.md) | Nmap scanning behavior and TCP port investigation |
| 09 | [Lab 09 – SMB Authentication Investigation](Reports/Lab-09-SMB-Authentication-Investigation.md) | SMB authentication analysis and Windows event correlation |
| 10 | [Lab 10 – DNS Traffic Analysis](Reports/Lab-10-DNS-Traffic-Analysis.md) | DNS records, query patterns, and response analysis |
| 11 | [Lab 11 – HTTP/HTTPS Traffic Analysis](Reports/Lab-11-HTTP-HTTPS-Traffic-Analysis.md) | Web traffic inspection and TLS communication analysis |

## Security Investigations and Findings

### 1. Port Scanning Investigation

Performed controlled Nmap scanning against the Windows lab workstation.

Investigation included:

- TCP SYN scanning behavior.
- Service version detection.
- Open, filtered, and closed port observations.
- TCP connection patterns and response analysis.
- Identification of an exposed service on TCP port 5357.

### 2. SMB Authentication Investigation

Performed controlled SMB authentication testing against the Windows workstation.

Investigation included:

- SMB communication over TCP port 445.
- NTLMSSP authentication exchange.
- Authentication failure analysis.
- Wireshark packet inspection.
- Correlation of network activity with Windows Security Event ID 4625 (failed logon) and Event ID 4624 (successful logon).

The investigation demonstrated how packet-level evidence can be correlated with endpoint security logs.

### 3. DNS Traffic Analysis

Examined DNS requests and responses generated within the lab.

Investigation included:

- A, AAAA, MX, NS, TXT, and PTR record inspection.
- Successful DNS resolution.
- NXDOMAIN and NODATA response differences.
- Randomized subdomain query simulation.
- Analysis of repeated DNS queries and response patterns.

Controlled simulations were used to understand DNS patterns that may warrant further investigation.

### 4. HTTP and HTTPS Traffic Analysis

Captured and examined web traffic using Wireshark.

Investigation included:

- HTTP GET requests and HTTP 200 OK responses.
- HTTP stream reconstruction and readable HTML inspection.
- HTTPS TLS 1.2 handshake analysis.
- Client Hello and Server Hello inspection.
- Server Name Indication (SNI) analysis.
- Encrypted Application Data examination.
- JA3, JA3S, and JA4 TLS fingerprint observations.


### Wireshark Traffic Analysis Evidence

#### DNS Traffic Analysis — Lab 10

![Wireshark DNS baseline traffic](Screenshots/05-Wireshark/12-Lab10-Wireshark-DNS-Baseline.png)

*Wireshark capture showing baseline DNS queries and responses.*

#### HTTP Traffic Analysis — Lab 11

![Wireshark HTTP GET request](Screenshots/05-Wireshark/22-Lab11-Wireshark-HTTP-GET-Request.png)

*HTTP GET request captured and inspected using Wireshark.*

#### HTTPS and TLS Handshake Analysis — Lab 11

![Wireshark TLS handshake](Screenshots/05-Wireshark/26-Lab11-Wireshark-TLS-Handshake.png)

*TLS handshake inspection showing the initial HTTPS connection establishment.*


### Security Investigation Evidence

#### Port Scanning and Open-Port Analysis — Lab 8

![Wireshark open port analysis of Windows VM](Screenshots/06-Attacks/06-Wireshark-Open-Port-WindowsVM-Analysis.png)

*Wireshark analysis of network traffic involving an open port on the Windows lab workstation.*

#### SMB Successful Authentication — Lab 9

![SMB successful authentication](Screenshots/06-Attacks/10-Lab09-SMB-Successful-Authentication.png)

*Captured SMB authentication activity showing a successful authentication event.*

#### SMB Authentication Failure — Lab 9

![SMB authentication failure in Wireshark](Screenshots/06-Attacks/14-Lab09-Wireshark-SMB-Authentication-Failure.png)

*Wireshark inspection of SMB authentication failure and NTLMSSP exchange.*


## Tools and Technologies

- **Proxmox VE:** Virtualization and lab infrastructure.
- **pfSense:** Firewall and network gateway.
- **Kali Linux:** Security testing and traffic generation.
- **Windows 10:** Endpoint testing and event-log investigation.
- **Wireshark:** Packet capture and protocol analysis.
- **Nmap:** Network scanning and service discovery.
- **smbclient:** SMB connectivity and authentication testing.
- **Windows Event Viewer:** Security event investigation.

## Repository Structure

```text
network-traffic-analysis-lab/
│
├── README.md
│
├── Reports/
│   ├── Lab-01-Proxmox-Lab-Preparation.md
│   ├── Lab-02-Network-Infrastructure-and-pfSense-VM-Deployment.md
│   ├── Lab-03-pfSense-Installation-and-Configuration.md
│   ├── Lab-04-Windows-10-Client-Deployment.md
│   ├── Lab-05-Kali-Linux-Deployment-and-Network-Connectivity.md
│   ├── Lab-06-Wireshark-Fundamentals-and-First-Capture.md
│   ├── Lab-07-Packet-Analysis.md
│   ├── Lab-08-Port-Scanning-Analysis.md
│   ├── Lab-09-SMB Authentication Failure and Detection.md
│   ├── Lab-10-DNS-Traffic-Analysis.md
│   ├── Lab-11-HTTP-HTTPS-Traffic-Analysis.md
│
├── Screenshots/
│
├── PCAP/
│   └── README.md
│
├── Notes/
```

The Reports directory contains individual Markdown documentation for the lab exercises. The Screenshots directory is used for visual evidence.

Packet capture files are retained locally and excluded from Git tracking through `.gitignore` to avoid publishing potentially sensitive network traffic.

## Skills Demonstrated

- Virtualized network lab deployment.
- Network segmentation and firewall configuration.
- TCP/IP communication analysis.
- Packet capture and protocol inspection.
- Network scanning and service discovery.
- SMB and NTLM authentication investigation.
- DNS traffic analysis.
- HTTP and HTTPS inspection.
- TLS handshake and fingerprint analysis.
- Windows security event investigation.
- Correlation of network and endpoint evidence.
- Technical documentation and investigation reporting.

## Screenshots and Visual Evidence

Screenshots documenting the lab deployment, network configuration, testing activities, and traffic investigations are organized by category.

| Folder | Evidence |
|---|---|
| `01-Proxmox` | Proxmox VE configuration and virtual machine deployment |
| `02-pfSense` | Firewall interfaces and network configuration |
| `03-Windows` | Windows workstation configuration and event investigation |
| `04-Kali` | Kali Linux configuration and testing activities |
| `05-Wireshark` | Packet captures and protocol analysis screenshots |
| `06-Attacks` | Controlled security testing and investigation evidence |

The screenshots provide supporting visual evidence for the corresponding lab reports.

## Project Objectives

This project was developed to strengthen practical cybersecurity knowledge through hands-on network monitoring and investigation.

It demonstrates the process of building a controlled lab environment, generating network activity, collecting packet-level evidence, analyzing protocol behavior, and documenting investigation findings.

**Note:** All scanning and authentication testing described in this project was performed within the controlled home lab environment.
