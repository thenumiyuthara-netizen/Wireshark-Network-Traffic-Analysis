# Wireshark Network Traffic Analysis

## Project Overview

This project demonstrates practical network traffic analysis using Wireshark in a Kali Linux environment. It focuses on capturing, inspecting, and understanding different network protocols through real-time packet analysis.

The project covers four practical areas: ICMP, DNS, TCP, and HTTPS/TLS traffic analysis.

## Project Objectives

- Understand how network protocols communicate.
- Capture and analyze network packets using Wireshark.
- Identify ICMP requests and responses.
- Examine DNS queries and responses.
- Understand TCP connection establishment and termination.
- Observe TLS handshake communication and encrypted application data.
- Develop practical network troubleshooting and traffic analysis skills.

## Tools and Technologies

- **Operating System:** Kali Linux
- **Network Analysis Tool:** Wireshark 4.6.0
- **Command-Line Tools:** Terminal, `ping`, `nslookup`, `curl`
- **Network Interface:** eth0

## Practical Tasks

### 1. ICMP Traffic Analysis

**Objective:** Analyze ICMP request and response packets.

**Command used:**
`ping -c 5 1.1.1.1`

**Analysis:**
- Captured ICMP Echo Request and Echo Reply packets.
- Identified source and destination IP addresses.
- Examined packet identifiers and sequence numbers.
- Observed successful communication with 0% packet loss.

**Screenshot:**

![ICMP Traffic Analysis](screenshots/02-icmp-traffic-analysis.png)

**Report:** [View ICMP Analysis](report/icmp-analysis.md)

### 2. DNS Traffic Analysis

**Objective:** Understand how DNS resolves domain names into IP addresses.

**Command used:**
`nslookup example.com 8.8.8.8`

**Analysis:**
- Captured DNS queries and responses.
- Identified A and AAAA DNS records.
- Examined DNS server communication.
- Observed IPv4 and IPv6 address resolution.

**Screenshot:**

![DNS Traffic Analysis](screenshots/03-dns-traffic-analysis.png)

**Report:** [View DNS Analysis](report/dns-analysis.md)

### 3. TCP Traffic Analysis

**Objective:** Understand TCP connection establishment, data transfer, and termination.

**Command used:**
`curl http://example.com`

**Analysis:**
- Identified the TCP three-way handshake (SYN, SYN-ACK, ACK).
- Observed HTTP GET requests.
- Identified the HTTP/1.1 200 OK response.
- Examined FIN/ACK packets during connection termination.

**Screenshot:**

![TCP Traffic Analysis](screenshots/04-tcp-traffic-analysis.png)

**Report:** [View TCP Analysis](report/tcp-analysis.md)

### 4. HTTPS/TLS Traffic Analysis

**Objective:** Examine the TLS handshake and encrypted communication.

**Command used:**
`curl https://example.com`

**Analysis:**
- Identified the TLS Client Hello message.
- Observed the Server Hello response.
- Examined TLS Application Data packets.
- Understood how TLS protects application data through encryption.

**Screenshot:**

![TLS Traffic Analysis](screenshots/05-tls-traffic-analysis.png)

**Report:** [View TLS Analysis](report/tls-analysis.md)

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
## Security Insights

- HTTP traffic is unencrypted, so requests and responses can be read in a packet capture.
- TLS encrypts the application data, protecting its contents.
- The server name (SNI) was still visible in the TLS Client Hello.

## Skills Demonstrated

- Network Traffic Analysis
- Packet Capture and Inspection
- Wireshark Display Filters
- ICMP, DNS, TCP and TLS Protocol Analysis
- Basic Network Troubleshooting
- Technical Documentation and Reporting
- Kali Linux Fundamentals

## Learning Outcomes

Through this project, I gained hands-on experience in capturing and analyzing network traffic, identifying common network protocols, interpreting packet-level communication, and documenting technical findings.

## Disclaimer

This project was conducted in a controlled personal lab environment for educational and cybersecurity learning purposes.
