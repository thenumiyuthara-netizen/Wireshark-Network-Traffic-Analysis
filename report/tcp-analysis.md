# TCP Traffic Analysis

## 1. Objective
To capture and analyze TCP communication using Wireshark.

## 2. Tools Used
- Kali Linux
- Wireshark 4.6.0
- curl

## 3. Methodology
The following command was used to generate HTTP traffic over TCP:

`curl http://example.com`

The Wireshark display filter `tcp` was applied to identify TCP packets.

## 4. Observations
The packet capture showed a successful TCP three-way handshake:

1. **SYN** – The client initiated a connection.
2. **SYN-ACK** – The server acknowledged the request.
3. **ACK** – The client confirmed the connection.

An HTTP GET request was sent to the server, and the server returned an HTTP 200 OK response. The TCP connection was subsequently closed using FIN and ACK packets.

## 5. Findings
The captured packets demonstrated TCP communication between the Kali Linux machine and the server. The connection used port 80 and IPv6 addresses. The handshake, HTTP request, server response, and connection termination were identified.

## 6. Conclusion
The analysis demonstrated how TCP establishes, maintains, and terminates a network connection. Wireshark helped identify TCP flags and HTTP communication.

## Screenshot
![TCP capture](../screenshots/04-tcp-traffic-analysis.png)
