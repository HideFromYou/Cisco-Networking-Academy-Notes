# Networking Essentials

Notes from Cisco Networking Academy's **Networking Essentials** course (94), taken via E-Learning NKUA. Prepares for the **Cisco Certified Support Technician (CCST) Networking** certification. 70 hours, 39 modules, 48 labs (Cisco Packet Tracer).

## Modules

| # | Module | Status |
|---|---|---|
| 01 | Communication in a Connected World | ✅ |
| 02 | Network Components, Types, and Connections | ✅ |
| 03 | Wireless and Mobile Networks | ✅ |
| 04 | Build a Home Network | ✅ |
| 05 | Communication Principles | ✅ |
| 06 | Network Media | ✅ |
| 07 | The Access Layer | ✅ |
| 08 | The Internet Protocol | ✅ |
| 09 | IPv4 and Network Segmentation | ✅ |
| 10 | IPv6 Addressing Formats and Rules | ✅ |
| 11 | Dynamic Addressing with DHCP | ✅ |
| 12 | Gateways to Other Networks | ✅ |
| 13 | The ARP Process | ✅ |
| 14 | Routing Between Networks | ✅ |
| 15 | TCP and UDP | ✅ |
| 16 | Application Layer Services | ✅ |
| 17 | Network Testing Utilities | ✅ |
| 18 | Network Design | 🟡 In progress (18.0 Introduction) |
| 19 | Cloud and Virtualization | ⬜ |
| 20 | Number Systems | ⬜ |
| 21 | Ethernet Switching | ⬜ |
| 22 | Network Layer | ⬜ |
| 23 | IPv4 Address Structure | ⬜ |
| 24 | Address Resolution | ⬜ |
| 25 | IP Addressing Services | ⬜ |
| 26 | Transport Layer | ⬜ |
| 27 | The Cisco IOS Command Line | ⬜ |
| 28 | Build a Small Cisco Network | ⬜ |
| 29 | ICMP | ⬜ |
| 30 | Physical Layer | ⬜ |
| 31 | Data Link Layer | ⬜ |
| 32 | Routing at the Network Layer | ⬜ |
| 33 | IPv6 Addressing | ⬜ |
| 34 | IPv6 Neighbor Discovery | ⬜ |
| 35 | Cisco Switches and Routers | ⬜ |
| 36 | Troubleshoot Common Network Problems | ⬜ |
| 37 | Network Support | ⬜ |
| 38 | Cybersecurity Threats, Vulnerabilities, and Attacks | ⬜ |
| 39 | Network Security | ⬜ |

## Checkpoint Exams

Each block of modules ends with a checkpoint exam, and the course ends with the final exam.

| After module | Checkpoint Exam | Status |
|---|---|---|
| 04 | Build a Small Network | ✅ |
| 07 | Network Access | ✅ |
| 11 | The Internet Protocol | ✅ |
| 14 | Communication Between Networks | ✅ |
| 17 | Protocols for Specific Tasks | 🟡 Worked through; final result not recorded |
| 20 | Characteristics of Network Design | ⬜ |
| 23 | Network Addressing | ⬜ |
| 26 | ARP, DNS, DHCP and the Transport Layer | ⬜ |
| 29 | Configure Cisco Devices | ⬜ |
| 32 | Physical, Data Link, and Network Layers | ⬜ |
| 34 | IP Addressing | ⬜ |
| 36 | Cisco Devices and Troubleshooting Network Issues | ⬜ |
| 39 | Course Final Exam | ⬜ |

## Schedule

Modules unlock in batches (NKUA timetable). Live sessions are Wednesdays, 19:00-21:30.

| Unlock date | Modules | Live session |
|---|---|---|
| 2026-10-16 | 1-4 | |
| 2026-10-30 | 5-7 | |
| 2026-11-04 | | 1st live |
| 2026-11-13 | 8-10 | |
| 2026-11-20 | 11-14 | |
| 2026-11-25 | | 2nd live |
| 2026-11-27 | 15-17 | |
| 2026-12-04 | 18-20 | |
| 2026-12-11 | 21-23 | |
| 2027-01-08 | 24-27 | |
| 2027-01-13 | | 3rd live |
| 2027-01-15 | 28-30 | |
| 2027-01-22 | 31-35 | |
| 2027-01-27 | | 4th live |
| 2027-01-29 | 36-39 | |
| 2027-01-30 | Final exam opens | |
| 2027-02-08 | Final exam submission deadline | |

## Skills Practiced

- Understanding application-layer services and common protocols (DNS, HTTP/HTTPS, FTP, SMTP, POP3, IMAP).
- Breaking down URL components (scheme, hostname, path, fragment).
- Using Windows network utilities: `ping`, `tracert`, `netstat`, and `ipconfig`.
- Inspecting DNS resolver cache with `ipconfig /displaydns` and clearing it with `ipconfig /flushdns`.

## Key Takeaways

- The internet is a cooperative interconnection of independently owned networks; bandwidth is a medium's theoretical capacity, throughput the rate actually achieved, bounded by the slowest link.
- Client and server are software roles on a host; peer-to-peer is simple but lacks central administration, security, and scalability.
- A smartphone uses several wireless technologies (cellular, GPS, Wi-Fi, Bluetooth, NFC); Wi-Fi needs WPA2 or higher.
- A home network is a small LAN behind an integrated router; Wi-Fi uses the unlicensed 2.4 GHz and 5 GHz bands under IEEE 802.11, and the router's default password should be changed.
- Network protocols define how devices format, transmit, and interpret messages; common standards enable interoperability between devices from different manufacturers.
- The TCP/IP model has four layers and the OSI reference model has seven; the models provide complementary ways to describe network communication.
- Network media include copper, fiber-optic cable, and wireless. The appropriate medium depends on distance, environment, required data rate, and cost.
- Ethernet frames carry data across a local link using source and destination MAC addresses. Switches learn source MAC addresses and use their MAC address tables to forward frames.
- IPv4 addresses are 32-bit logical addresses divided into network and host portions by a subnet mask; a /24 prefix identifies 24 network bits.
- ICMP ping tests IP reachability, while HTTP browsing tests application-layer communication over a TCP connection.
- IPv4 supports unicast, broadcast, and multicast. RFC 1918 defines private address blocks, while NAT/PAT enable private networks to communicate through public IPv4 addressing.
- Routers separate broadcast domains. Subnetting reduces broadcast-domain size and supports performance and security policies.
- TCP provides reliable, ordered delivery using acknowledgments, sequence information, and retransmissions; UDP provides best-effort delivery with lower overhead for delay-sensitive applications.
- TCP and UDP port numbers identify application services and distinguish simultaneous conversations. A socket combines an IP address and port; a socket pair identifies both endpoints.
- `netstat` displays active network connections, local and remote addresses/ports, protocols, and connection states; `netstat -n` displays numeric addresses and ports.
- Application-layer services include DNS for name resolution, HTTP/HTTPS for web resources, FTP for file transfer, and SMTP/POP3/IMAP for email.
- A URL identifies the scheme/protocol, host/domain, and resource path; it may also include a fragment.
- `ping` tests reachability with ICMP, `tracert` displays responding hops along a route, and `ipconfig` displays local TCP/IP configuration.
- `ipconfig /displaydns` displays the local DNS cache, while `ipconfig /flushdns` clears it.
- Reliable network design considers fault tolerance, scalability, QoS, and security; hierarchical design supports structured growth.
