# Module 15 – TCP and UDP

## 15.0 Introduction

**Module objective:** Explain how clients access internet services.

The module compares the two main Transport Layer protocols, TCP and UDP, and explains how port numbers identify services and distinguish simultaneous conversations between client and server applications.

A video-conferencing example introduces the difference: a brief loss of audio/video data may be less disruptive than waiting for retransmission, while applications that require complete and correctly ordered data need reliable delivery.

## 15.1 TCP and UDP

### User Datagram Protocol (UDP)

**UDP (User Datagram Protocol):** A connectionless Transport Layer protocol that provides a best-effort delivery service without acknowledgments, sequence numbers, or transport-layer retransmissions.

- UDP is commonly used for streaming audio/video, VoIP, and other real-time communications.
- It has less protocol overhead than TCP.
- The sender does not wait for acknowledgments before continuing to send data.
- Lost UDP datagrams are not retransmitted by UDP.
- Datagrams may arrive out of order; UDP itself does not provide sequencing or reassembly in the original sending order.
- A small amount of packet loss may be less noticeable in a real-time stream than the delay caused by waiting for retransmission.

### Transmission Control Protocol (TCP)

**TCP (Transmission Control Protocol):** A connection-oriented Transport Layer protocol that provides reliable, ordered delivery of data.

TCP provides mechanisms that help ensure data reaches the receiving application correctly:

- **Sequence Numbers:** identify the position/order of bytes in the data stream so the receiver can put received data in the correct order.
- **Acknowledgments (ACKs):** the receiver confirms which data has been received.
- **Retransmission:** if data is considered lost (for example, when an acknowledgment is not received within the required time), TCP retransmits the missing data.
- **Flow control:** TCP adjusts the amount of unacknowledged data that can be in transit, helping the sender avoid overwhelming the receiver.

TCP's reliability creates additional communication and processing overhead. The amount of data sent before an acknowledgment is received can vary according to network conditions and the TCP window.

### TCP vs. UDP

| Feature | TCP | UDP |
|---|---|---|
| Delivery model | Reliable | Best effort |
| Connection | Connection-oriented | Connectionless |
| Acknowledgments | Yes | No |
| Sequence information | Yes | No |
| Transport-layer retransmission | Yes | No |
| Ordering | Provides ordered byte-stream delivery | Does not guarantee order |
| Overhead | Higher | Lower |
| Typical use in this lesson | Web and other applications needing reliable delivery | Streaming audio/video, VoIP, real-time communications |

**Important distinction:** UDP does not guarantee delivery, ordering, or retransmission. TCP provides reliable, ordered delivery through its transport mechanisms. Both protocols carry application data and use port numbers.

## 15.2 Port Numbers

### Purpose of Transport Layer Ports

A **Port Number** is a numeric identifier in a TCP or UDP segment. It helps identify the application/service involved in a communication and distinguish conversations between clients and servers.

Each message sent by a host using TCP or UDP contains:
- A **Source Port**, identifying the sending application/conversation on the source host.
- A **Destination Port**, identifying the requested service/application on the destination host.

The destination port tells the receiving server which service the client is requesting. For example:
- A web browser normally sends an HTTP request to destination port **80**.
- An FTP client uses destination port **21** for the FTP control service.
- An email client/server may use a service-specific port such as **25** for SMTP.

A server can provide multiple services at the same time because each service listens on its assigned port.

### Port Number Ranges

The course describes three port categories, spanning port numbers 1 through 65,535:

| Category | Range | Description |
|---|---:|---|
| Well-Known Ports | 1–1023 | Common services and applications; commonly used as destination ports |
| Registered Ports | 1024–49151 | Can be used as source or destination ports; organizations can register ports for specific applications |
| Private / Dynamic Ports | 49152–65535 | Often used as dynamically assigned source ports by client applications |

Port numbers are assigned and managed through the Internet Assigned Numbers Authority (IANA), within the ICANN ecosystem.

### Common Well-Known Ports in the Course Table

| Port | Transport | Application / Service |
|---:|---|---|
| 20 | TCP | FTP – Data |
| 21 | TCP | FTP – Control |
| 22 | TCP | Secure Shell (SSH) |
| 23 | TCP | Telnet |
| 25 | TCP | Simple Mail Transfer Protocol (SMTP) |
| 53 | UDP, TCP | Domain Name System (DNS) |
| 67 | UDP | Dynamic Host Configuration Protocol (DHCP) – Server |
| 68 | UDP | DHCP – Client |
| 69 | UDP | Trivial File Transfer Protocol (TFTP) |
| 80 | TCP | Hypertext Transfer Protocol (HTTP) |
| 110 | TCP | Post Office Protocol version 3 (POP3) |
| 143 | TCP | Internet Message Access Protocol (IMAP) |

### Source and Destination Port Example

When a client requests a web page:
- The client selects a temporary/dynamic source port, for example TCP **5305**.
- The destination port is TCP **80**, the HTTP service.
- The server's response uses source port **80** and destination port **5305**.

The source port acts as a return identifier for the requesting application. The client uses it to associate the returning data with the correct application/conversation.

A separate application can use a different source port at the same time. For example, an FTP client can use source port **5307** while requesting the FTP service on destination port **21**.

### Socket Pairs

A **Socket** is the combination of an IP address and a port number.

- Client socket: `192.168.1.5:1099`
- Web server socket: `192.168.1.7:80`

Together, they form a **Socket Pair**:

`192.168.1.5:1099, 192.168.1.7:80`

The socket pair identifies the two endpoints of a communication. Ports allow multiple processes on one client to communicate simultaneously and allow multiple connections to a server to be distinguished.

#### Packet Example – Simultaneous FTP and Web Requests

The course diagram shows the same client and server IP/MAC addresses being used for two different application conversations:

| Field | FTP connection | Web connection |
|---|---|---|
| Source IP | 192.168.1.5 | 192.168.1.5 |
| Destination IP | 192.168.1.7 | 192.168.1.7 |
| Source port | 1305 | 1099 |
| Destination port | 21 | 80 |
| Application | FTP | HTTP / Web |

The Layer 2 MAC addresses and Layer 3 IP addresses can be the same for both conversations; the transport-layer port numbers distinguish the application conversations.

### The `netstat` Command

**netstat** is a network utility used to inspect active network connections on a host. It can display:
- Protocol in use (for example, TCP).
- Local address and port number.
- Foreign/remote address and port number.
- Connection state.

Example states include `ESTABLISHED`, indicating an established TCP connection.

The course highlights that unexplained TCP connections can be a security concern because they may indicate an unexpected process or remote system communicating with the local host.

Useful command:

```bash
netstat
```

By default, `netstat` may resolve IP addresses to hostnames and port numbers to well-known service names. The `-n` option displays IP addresses and port numbers numerically:

```bash
netstat -n
```

## 15.3 TCP and UDP Summary

### TCP and UDP – Key Points

- UDP is a best-effort delivery system that does not require acknowledgments. It is suitable for streaming audio/video and VoIP, where low delay is important.
- TCP uses sequence information and acknowledgments. If data is considered lost, TCP retransmits the missing portion rather than requiring the entire message to be sent again.
- TCP provides reliable, ordered delivery; UDP does not provide transport-layer acknowledgments, sequencing, or retransmissions.
- The choice between TCP and UDP depends on application requirements, especially reliability versus transmission delay.

### Port Numbers – Key Points

- TCP and UDP use source and destination port numbers to identify application services and distinguish conversations.
- The destination port identifies the service requested on the destination host.
- The source port is dynamically selected by the client and helps identify the conversation and route the response to the correct application.
- A host can run multiple network applications simultaneously because each conversation can use a different source port.
- A socket combines an IP address and a port number; a socket pair identifies the two endpoints of a communication.
- `netstat` displays active connections, local and remote endpoints, protocols, and connection states. `netstat -n` displays numeric addresses and ports.

## Progress

The course interface showed Module 15 at **91%** while the TCP and UDP quiz (15.3.3) was still in progress. The module is therefore recorded as **in progress**, not completed. The quiz result should be updated after it is finished.
