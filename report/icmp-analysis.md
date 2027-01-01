# ICMP Traffic Analysis

## 1. Objective
To capture and analyze ICMP Echo Request and Echo Reply packets using Wireshark.

## 2. Tools Used
- Kali Linux
- Wireshark 4.6.0
- Ping utility

## 3. Methodology
The ping command was used to generate ICMP traffic:

`ping -c 5 1.1.1.1`

The Wireshark display filter `icmp` was applied to identify ICMP packets.

## 4. Observations

| Attribute | Echo Request | Echo Reply |
|---|---|---|
| Source IP | 10.0.2.15 | 1.1.1.1 |
| Destination IP | 1.1.1.1 | 10.0.2.15 |
| Protocol | ICMP | ICMP |
| Packet Length | 98 bytes | 98 bytes |
| Sequence Number | 2 | 2 |
| Observed TTL | 64 | 58 |

## 5. Findings
The ICMP Echo Request sent from the Kali Linux machine to 1.1.1.1 was successfully matched with its corresponding Echo Reply. The source and destination IP addresses were reversed in the response, and both packets shared the same sequence number.

## 6. Conclusion
The packet capture demonstrated successful identification of ICMP request and response traffic using Wireshark. This exercise improved understanding of basic network communication and packet analysis.

## Screenshot
![ICMP capture](../screenshots/02-icmp-traffic-analysis.png)
