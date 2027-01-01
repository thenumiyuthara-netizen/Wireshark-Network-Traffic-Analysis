# TLS (HTTPS) Traffic Analysis

## 1. Objective
To capture and analyze HTTPS communication using Wireshark and understand the TLS 1.3 handshake process.

## 2. Tools Used
- Kali Linux
- Wireshark 4.6.0
- curl
- example.com

## 3. Methodology
A live packet capture was started on the eth0 network interface. The following command was executed in the Kali Linux terminal:

`curl https://example.com`

The Wireshark display filter `tls` was applied to identify TLS traffic.

## 4. Observations

| Packet No. | Protocol | Description |
|---|---|---|
| 33 | TLS 1.3 | Client Hello (SNI=example.com) |
| 37 | TLS 1.3 | Server Hello, Change Cipher Spec |
| 39 | TLS 1.3 | Application Data |
| 41 | TLS 1.3 | Change Cipher Spec, Application Data |
| 43–53 | TLS 1.3 | Encrypted Application Data |

## 5. Findings
The packet capture showed a TLS 1.3 connection between the Kali Linux machine and the server hosting example.com.

The Client Hello packet indicated the requested server name as example.com. The server responded with a Server Hello message. Following the handshake, encrypted Application Data packets were exchanged between the client and server.

The captured traffic demonstrated how TLS protects data during HTTPS communication.

## 6. Conclusion
This practical exercise helped demonstrate the TLS 1.3 handshake and encrypted data transmission. Wireshark was useful for identifying TLS packets and understanding the basic operation of secure HTTPS communication.

## Screenshot
![TLS capture](../screenshots/05-tls-traffic-analysis.png)
