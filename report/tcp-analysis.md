# TCP Traffic Analysis

## 1. Objective

The objective of this practical task was to understand how the Transmission Control Protocol (TCP) establishes, maintains, and terminates network connections through packet-level analysis using Wireshark.

## 2. Tools Used

- Kali Linux
- Wireshark 4.6.0
- Terminal
- cURL
- Network interface: eth0

## 3. Methodology

The following steps were performed to capture and analyze TCP traffic:

1. Started a live packet capture on the `eth0` network interface using Wireshark.
2. Generated HTTP traffic by executing the following command in the Kali Linux terminal:

   `curl http://example.com`

3. Applied the Wireshark display filter:

   `tcp`

4. Examined the captured packets to identify the TCP connection establishment, data transfer, and connection termination processes.
5. Saved the packet capture as `tcp-analysis.pcapng`.

## 4. Observations

The captured traffic demonstrated the communication between the Kali Linux system and the remote web server.

The following TCP activities were identified:

| Packet No. | Description |
|---|---|
| 5 | SYN (client port 57934 to server port 80) |
| 6 | SYN-ACK |
| 7 | ACK |
| 8 | HTTP GET / |
| 12 | HTTP/1.1 200 OK |
| 14, 16 | FIN-ACK from client and server |
| 17 | Final ACK |

This connection used IPv6.

### 4.1 TCP Three-Way Handshake

The TCP connection was established through three steps:

- **SYN:** The client initiated a connection request to the server.
- **SYN-ACK:** The server acknowledged the request and responded.
- **ACK:** The client acknowledged the server's response.

This process confirmed the establishment of a TCP connection.

### 4.2 HTTP Request and Response

After establishing the TCP connection, the client sent an HTTP GET request to the web server.

The server responded with an HTTP/1.1 200 OK status, indicating that the request was successfully processed.

### 4.3 TCP Connection Termination

The captured packets also showed FIN/ACK flags, demonstrating the TCP connection termination process.

These packets indicated that the communication session was being closed gracefully.

## 5. Additional Packet Analysis

The captured packets demonstrated the relationship between TCP and HTTP communication.

- TCP provides reliable, connection-oriented data transmission.
- HTTP requests and responses are transmitted over the TCP connection in this practical exercise.
- TCP flags help identify different stages of a network connection.
- The three-way handshake is essential for establishing a TCP session.

## 6. Screenshots

The following screenshot shows the TCP traffic captured and analyzed using Wireshark.

![TCP Traffic Analysis](../screenshots/04-tcp-traffic-analysis.png)

## 7. Key Findings

- Successfully captured TCP traffic using Wireshark.
- Identified the TCP three-way handshake process.
- Observed HTTP GET requests and HTTP 200 OK responses.
- Identified FIN/ACK packets during connection termination.
- Gained practical experience in analyzing TCP communication at the packet level.

## 8. Conclusion

This practical exercise provided hands-on experience in understanding TCP communication and analyzing network packets using Wireshark. It improved my understanding of connection establishment, data transmission, and connection termination processes.

**Disclaimer:** This analysis was conducted in a controlled personal lab environment for educational purposes.
