# Wireshark Network Traffic Analysis

## Project Overview
This project focuses on capturing and analyzing different types of network traffic using Wireshark in a Kali Linux environment. It demonstrates practical knowledge of network protocols, packet analysis, and secure communication.

## Objectives
- Understand basic network communication.
- Capture and analyze network packets.
- Identify common network protocols.
- Understand TCP connection establishment and termination.
- Examine DNS queries and responses.
- Explore encrypted HTTPS communication using TLS 1.3.

## Tools and Technologies
- Kali Linux
- Wireshark 4.6.0
- Ping
- nslookup
- curl

## Practical Tasks

### 1. ICMP Traffic Analysis
Captured and analyzed ICMP Echo Request and Echo Reply packets using the ping utility.

**Key Learning:** Understanding basic network connectivity and ICMP communication.

### 2. DNS Traffic Analysis
Captured DNS queries and responses using nslookup. Examined A and AAAA records for example.com.

**Key Learning:** Understanding domain name resolution and DNS record types.

### 3. TCP Traffic Analysis
Analyzed TCP communication, including the three-way handshake, HTTP GET request, server response, and connection termination.

**Key Learning:** Understanding TCP flags and connection management.

### 4. HTTPS/TLS Traffic Analysis
Captured HTTPS traffic and examined the TLS 1.3 handshake, including Client Hello, Server Hello, and encrypted Application Data.

**Key Learning:** Understanding secure communication and encrypted data transmission.

## Project Structure

```text
Wireshark-Network-Traffic-Analysis/
│
├── README.md
│
├── screenshots/
│   ├── 02-icmp-traffic-analysis.png
│   ├── 03-dns-traffic-analysis.png
│   ├── 04-tcp-traffic-analysis.png
│   └── 05-tls-traffic-analysis.png
│
├── packet-captures/
│   ├── icmp-analysis.pcapng
│   ├── dns-analysis.pcapng
│   ├── tcp-analysis.pcapng
│   └── tls-analysis.pcapng
│
└── report/
    ├── icmp-analysis.md
    ├── dns-analysis.md
    ├── tcp-analysis.md
    └── tls-analysis.md
```

## Skills Demonstrated
- Network Traffic Analysis
- Packet Capture and Inspection
- TCP/IP Fundamentals
- DNS Analysis
- ICMP Analysis
- HTTP and HTTPS
- TLS 1.3 Fundamentals
- Kali Linux
- Wireshark

## Conclusion
This beginner-level practical project provided hands-on experience in capturing and analyzing network traffic using Wireshark. It strengthened my understanding of network protocols, packet communication, and secure data transmission.

## Disclaimer
All traffic was generated for educational purposes in my own lab environment.
