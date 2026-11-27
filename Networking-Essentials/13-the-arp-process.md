# Module 13 – The ARP Process

## 13.0 Introduction

Devices use logical IP addresses to identify network-layer destinations and physical MAC addresses for local Ethernet delivery. A device's IP configuration can change as it joins different networks, while its hardware MAC address is generally associated with its network interface. Some modern devices use MAC randomization, but the course introduces the basic MAC/IP distinction.

## 13.1 MAC and IP Addresses

### Physical and Logical Addresses

**MAC Address (Media Access Control Address):** A Layer 2 address used to identify a network interface for communication on a local network.
*(A Layer 2 address used to identify a network interface for communication on a local network.)*

**IP Address:** A logical Layer 3 address used to identify a source and destination across IP networks.
*(A logical Layer 3 address used to identify a source and destination across IP networks.)*

- MAC addresses are used for local frame delivery on an Ethernet link.
- IP addresses identify the source and destination of the packet and support routing between networks.
- IPv4 uses ARP to resolve a local IPv4 address to a MAC address.
- IPv6 uses ICMPv6 Neighbor Discovery rather than ARP.

### Communication on the Same Network

Example:
- PC1 IPv4: 192.168.10.10/24, MAC: aa-aa-aa
- PC2 IPv4: 192.168.10.11/24, MAC: 55-55-55

When PC1 sends a packet to PC2 on the same subnet:
- Ethernet source MAC: aa-aa-aa
- Ethernet destination MAC: 55-55-55
- IP source: 192.168.10.10
- IP destination: 192.168.10.11

The frame is addressed directly to the destination host's MAC address.

### Communication with a Remote Network

When PC1 sends a packet to a host on a remote network, it sends the Ethernet frame to its default gateway. The IP packet remains addressed to the final destination while the Layer 2 frame is addressed to the next hop.

Example topology addresses:
- PC1: IP 192.168.10.10, MAC aa-aa-aa
- R1 LAN interface: IP 192.168.10.1, MAC bb-bb-bb
- R1 transit interface: IP 209.165.200.225, MAC cc-cc-cc
- R2 transit interface: IP 209.165.200.226, MAC dd-dd-dd
- R2 LAN interface: IP 10.1.1.1, MAC ee-ee-ee
- PC2: IP 10.1.1.10, MAC 55-55-55

The packet's IP source and destination remain 192.168.10.10 and 10.1.1.10 during ordinary routing. The Ethernet MAC addresses change on each Layer 2 link:

| Link | Ethernet source MAC | Ethernet destination MAC | IP source → destination |
|---|---|---|---|
| PC1 → R1 | aa-aa-aa | bb-bb-bb | 192.168.10.10 → 10.1.1.10 |
| R1 → R2 | cc-cc-cc | dd-dd-dd | 192.168.10.10 → 10.1.1.10 |
| R2 → PC2 | ee-ee-ee | 55-55-55 | 192.168.10.10 → 10.1.1.10 |

**Core principle:** MAC addresses are used for the current local link and can change at each router hop; the IP source and destination normally remain the same end-to-end, unless a mechanism such as NAT changes them.

### Packet Tracer – Identify MAC and IP Addresses

The local ping activity used:
- Source PC: 172.16.31.3
- Destination PC: 172.16.31.2

For the Echo Request:
- Source MAC: 0060.7036.2849
- Destination MAC: 000C.85CC.1DA7
- Source IPv4: 172.16.31.3
- Destination IPv4: 172.16.31.2

The switch forwarded the frame without changing its MAC or IP addresses.

For the Echo Reply, the addresses were reversed:
- Source MAC: 000C.85CC.1DA7
- Destination MAC: 0060.7036.2849
- Source IPv4: 172.16.31.2
- Destination IPv4: 172.16.31.3
- ICMP Type: 0x00 (Echo Reply)

## 13.2 Broadcast Domains and Access Layer Communication

### Ethernet Broadcast

An Ethernet broadcast frame uses the destination MAC address:

FF:FF:FF:FF:FF:FF

All 48 bits are set to 1.

A Layer 2 switch floods a broadcast frame out all appropriate ports except the port on which it arrived. Devices in the same broadcast domain receive the frame. A router does not forward an ordinary Layer 2 broadcast to another network.

### Broadcast Domains

**Broadcast Domain:** The set of devices that receive a Layer 2 broadcast from one another.
*(The set of devices that receive a Layer 2 broadcast from one another.)*

A LAN containing one or more interconnected Ethernet switches can form a broadcast domain. Routers separate broadcast domains.

Excessive broadcast traffic can consume network resources because hosts must receive and process broadcasts. Dividing a large network into smaller networks can reduce the size of each broadcast domain.

### Access Layer Communication and NIC Filtering

A NIC accepts an Ethernet frame when its destination MAC address is:
- The NIC's own MAC address.
- The Ethernet broadcast address.

Multicast traffic is also accepted by interfaces configured or subscribed to receive the relevant multicast group. Applications use logical destination IP addresses to identify the intended IP endpoint, while Ethernet delivery uses MAC addresses on the local link.

### ARP – Address Resolution Protocol

**ARP (Address Resolution Protocol):** Resolves an IPv4 address to the corresponding MAC address on the local network.
*(Resolves an IPv4 address to the corresponding MAC address on the local network.)*

When a host knows the destination IPv4 address but does not know its MAC address:

1. The host checks its ARP table for an existing IP-to-MAC mapping.
2. If no suitable entry exists, it sends an ARP Request in an Ethernet frame addressed to FF:FF:FF:FF:FF:FF.
3. Switches flood the broadcast within the local broadcast domain, except out the incoming port.
4. Each receiving host examines the target IPv4 address in the ARP Request.
5. The host whose IPv4 address matches the target responds with an ARP Reply containing its MAC address.
6. The original sender stores the IP-to-MAC mapping in its ARP table and can send the Ethernet frame to that MAC address.

If the sender already has a valid ARP table entry, it can send the frame without first issuing another ARP Request.

Only the device whose IPv4 address matches the requested target normally sends the ARP Reply. All devices in the broadcast domain receive the ARP Request, but receiving the request does not mean every device replies.

### ARP and Remote Destinations

ARP resolves the MAC address needed on the local link. If the final IP destination is on a remote network, the sender resolves the MAC address of its default gateway, not the MAC address of the remote host.

- Destination on the same subnet: resolve the destination host's MAC.
- Destination on a different subnet: resolve the default gateway's MAC.

### Packet Tracer / Quiz Takeaways

- Ethernet broadcast destination MAC: FF:FF:FF:FF:FF:FF.
- A switch floods a broadcast out all ports except the incoming port; another connected switch continues flooding within the same broadcast domain.
- Broadcast frames are received by hosts in the broadcast domain; for an ARP Request, only the host with the matching target IPv4 address sends an ARP Reply.
- A router does not forward an ordinary Ethernet broadcast to another network.
- The source MAC in a frame sent by a router onto a LAN is the MAC of that router's outgoing interface.
- When the destination is remote, ARP is used to discover the MAC address of the default gateway.

## Key Takeaways

- MAC addresses provide local Layer 2 delivery; IP addresses provide logical Layer 3 addressing.
- On a remote route, the Layer 2 MAC addresses change at each hop, while the IP source and destination normally remain the same.
- IPv4 uses ARP; IPv6 uses ICMPv6 Neighbor Discovery.
- Ethernet broadcast uses FF:FF:FF:FF:FF:FF.
- Switches flood broadcasts within a broadcast domain; routers separate broadcast domains.
- ARP checks the ARP table first and broadcasts a request only when a suitable mapping is missing.
- ARP resolves the next-hop MAC on the local link; for a remote destination, that next hop is the default gateway.
