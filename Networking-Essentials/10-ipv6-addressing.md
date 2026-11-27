# Module 10 – IPv6 Addressing

## 10.0 Introduction

IPv6 was developed to succeed IPv4 and address the limitations of the 32-bit IPv4 address space. IPv6 uses 128-bit addresses, providing an extremely large address space for the growing number of networked devices.

## 10.1 IPv4 Issues and the Need for IPv6

### IPv4 Address Exhaustion

- IPv4 uses 32-bit addresses, providing approximately 4.3 billion possible addresses.
- Growth of the Internet, mobile devices, and the Internet of Things (IoT) increased demand.
- IPv6 uses 128-bit addresses, providing approximately 340 undecillion possible addresses.
- The IETF developed IPv6 as the successor to IPv4.

### NAT and IPv4

Network Address Translation (NAT) helped extend the usable life of IPv4 by allowing multiple private hosts to share public IPv4 addresses. However, NAT can complicate some applications and end-to-end communication, including peer-to-peer applications, and may introduce additional processing and latency.

### IPv4 and IPv6 Coexistence

IPv4 and IPv6 coexist during the transition. Common migration techniques include:
- **Dual Stack:** A device or network runs IPv4 and IPv6 at the same time.
- **Tunneling:** IPv6 packets are encapsulated inside IPv4 packets to cross an IPv4 network.
- **Translation:** A mechanism translates between IPv4 and IPv6 packets, such as NAT64, allowing IPv6-only and IPv4-only systems to communicate.

The long-term goal is native IPv6 communication.

### ICMPv6

ICMPv6 provides error reporting and diagnostic functions and supports IPv6 operations, including Neighbor Discovery and address autoconfiguration. IPv6 does not use ARP; it uses ICMPv6 Neighbor Discovery.

## 10.2 IPv6 Address Representation

### Hexadecimal

**Hexadecimal:** A base-16 numbering system that uses the digits 0–9 and the letters A–F.
*(A base-16 numbering system that uses the digits 0–9 and the letters A–F.)*

The hexadecimal values A–F represent decimal values 10–15. For example, hexadecimal F equals decimal 15.

### IPv6 Address Structure

- An IPv6 address contains 128 bits.
- It is represented by 32 hexadecimal digits.
- The address is divided into eight 16-bit blocks called **hextets**.
- Each hextet contains four hexadecimal digits.
- The preferred written format is x:x:x:x:x:x:x:x.
- Hexadecimal letters may be uppercase or lowercase; IPv6 addresses are not case-sensitive.

An IPv4 octet contains 8 bits, while an IPv6 hextet contains 16 bits.

### Rule 1 – Omit Leading Zeros

Leading zeros may be omitted within each hextet. Zeros at the end of a hextet must not be removed. An all-zero hextet is represented by a single 0.

Example:
- Expanded: 2001:0DB8:000A:0001:0000:0000:0000:0001
- With leading zeros omitted: 2001:DB8:A:1:0:0:0:1

### Rule 2 – Double Colon (::)

A single contiguous sequence of one or more all-zero hextets may be replaced by ::.

Rules:
- :: may appear only once in an IPv6 address.
- It represents one or more consecutive zero hextets.
- When more than one zero run exists, compress the longest run.
- If two runs have the same length, compress the first run.

Example:
2001:0DB8:CAFE:0001:0000:0000:0000:0001
becomes
2001:DB8:CAFE:1::1

Using :: more than once would make it impossible to determine exactly how many zero hextets were omitted.

## 10.3 Module Review – IPv6 Transition

### Translation and Tunneling

- **NAT64 / Translation:** Translates between IPv6 and IPv4 so IPv6-only and IPv4-only devices can communicate.
- **Tunneling:** Encapsulates an IPv6 packet inside an IPv4 packet so it can cross an IPv4 network.

These techniques solve different transition problems and should not be confused.

## Key Takeaways

- IPv4 uses 32 bits; IPv6 uses 128 bits.
- IPv6 addresses are written as eight 16-bit hexadecimal hextets.
- Hexadecimal uses digits 0–9 and letters A–F.
- Omit leading zeros within a hextet, not trailing zeros.
- Use :: to compress one contiguous run of zero hextets, and only once per address.
- IPv6 uses ICMPv6 Neighbor Discovery rather than ARP.
- Dual Stack, Tunneling, and Translation support coexistence and migration from IPv4 to IPv6.
