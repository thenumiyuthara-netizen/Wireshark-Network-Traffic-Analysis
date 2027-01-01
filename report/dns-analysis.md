# DNS Traffic Analysis

## 1. Objective
To capture and analyze DNS queries and responses using Wireshark.

## 2. Tools Used
- Kali Linux
- Wireshark 4.6.0
- nslookup

## 3. Methodology
The following command was executed to generate DNS traffic:

`nslookup example.com 8.8.8.8`

The Wireshark display filter `dns` was applied to identify DNS packets.

## 4. Observations

| Packet | Description |
|---|---|
| 1 | DNS A query for example.com |
| 2 | DNS A response |
| 3 | DNS AAAA query for example.com |
| 4 | DNS AAAA response |

**DNS Server:** 8.8.8.8

**Client IP:** 10.0.2.15

**IPv4 addresses returned:**
- 172.66.147.243
- 104.20.23.154

**IPv6 addresses returned:**
- 2606:4700:10::ac42:93f3
- 2606:4700:10::6814:179a

## 5. Findings
A DNS query was sent from the Kali Linux machine to Google Public DNS to resolve example.com. The DNS server returned two IPv4 addresses through A records and two IPv6 addresses through AAAA records. The matching query and response identifiers confirmed successful DNS communication.

## 6. Conclusion
This exercise demonstrated how DNS translates domain names into IP addresses. Wireshark helped identify DNS queries, responses, and record types.

## Screenshot
![DNS capture](../screenshots/03-dns-traffic-analysis.png)
