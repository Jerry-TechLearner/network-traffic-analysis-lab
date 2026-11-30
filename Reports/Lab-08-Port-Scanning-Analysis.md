# Lab 08 – Port Scanning Detection & Analysis

## Objective

Simulate TCP reconnaissance using Nmap and analyze the resulting
network traffic using Wireshark.

## Lab Environment

| Device | IP | Role |
|---|---|---|
| Kali | 192.168.10.X | Attacker |
| Windows 10 | 192.168.10.100 | Victim |
| pfSense | 192.168.10.1 | Firewall/Gateway |

## Tools

- Kali Linux
- Nmap
- Wireshark
- pfSense
- Windows 10

## Attack Simulation

Command:

sudo nmap -sS 192.168.10.100

## Observed Results

[Record your actual Nmap results here.]

## Packet Analysis

### Open Ports

[Record actual ports.]

### Closed Ports

[Record actual ports.]

### TCP Behavior

Open ports demonstrated:

SYN → SYN/ACK → RST

Closed ports demonstrated:

SYN → RST/ACK

## Detection Indicators

- Large number of TCP SYN packets
- Multiple destination ports
- Same source IP targeting one host
- Short intervals between probes

## Security Impact

Port scanning can provide an attacker with information about
available services and potential attack surfaces.

## Recommended Detection

Monitor for:

- High numbers of SYN packets
- Multiple destination ports from a single source
- Repeated connection attempts
- Network reconnaissance patterns

## Remediation

- Restrict unnecessary exposed services
- Apply host-based firewall rules
- Segment sensitive systems
- Monitor network reconnaissance
- Investigate unexpected scanning sources

## Lessons Learned

- How TCP SYN scanning works
- How Nmap identifies ports
- How Wireshark exposes reconnaissance traffic
- How to distinguish open and closed TCP ports