# Lab 07 – Deep Packet Analysis

## Objective
Analyze captured network traffic using Wireshark.

## Protocols Observed
- ARP
- ICMP
- DNS
- TCP

## Findings

### ARP
Windows broadcast an ARP request to discover the MAC address of the pfSense gateway.

### ICMP
ICMP Echo Request and Echo Reply packets confirmed successful connectivity between the Windows VM and the gateway.

### DNS
DNS queries for google.com were resolved successfully by pfSense.

### TCP
A standard three-way handshake (SYN → SYN/ACK → ACK) was observed before TCP communication.

## Conclusion
The packet capture demonstrated normal LAN communication and internet name resolution. All analyzed protocols behaved as expected.