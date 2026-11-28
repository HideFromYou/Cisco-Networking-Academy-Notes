# Module 14 – Routing Between Networks

## 14.0 Introduction

Routing allows devices on different IP networks to communicate. As networks grow, a single access-layer network may need to be divided into multiple smaller networks for broadcast containment, security, physical location, or logical grouping.

The module covered why routing is needed, how routers use routing tables, and how to create and verify a LAN.

## 14.1 The Need for Routing

### Dividing a Local Network

A **Broadcast Domain** is the area of a network in which devices receive a Layer 2 broadcast from one another.

- Switches forward broadcasts within the same broadcast domain.
- Routers separate broadcast domains.
- Each router interface connected to a different IP network provides connectivity to that Layer 3 network.

Common reasons to divide a network include:

- **Broadcast containment:** limit broadcast traffic to the local network where it is needed.
- **Security requirements:** separate groups of computers that should not freely share the same network.
- **Physical locations:** interconnect local networks in geographically separated locations.
- **Logical grouping:** group departments or users with common access requirements.

The distribution layer connects independent local networks and controls traffic flowing between them.

### Why Routing Is Needed

**Routing:** The process of identifying a path to forward packets toward a destination network.

A router connects multiple Layer 3 IP networks. A switch makes forwarding decisions using Layer 2 MAC addresses, while a router makes routing decisions using Layer 3 IP addresses.

When a host determines that a destination is on a remote network, it sends the packet to its default gateway. The router:

1. Receives the Layer 2 frame and removes its Layer 2 encapsulation.
2. Examines the destination IP address in the Layer 3 packet.
3. Consults its routing table to select a path and outgoing interface.
4. Creates a new Layer 2 frame for the next link and forwards the packet.

During ordinary routing (without NAT), the source and destination IP addresses normally remain unchanged. The Layer 2 source and destination MAC addresses are appropriate for the next local link and therefore change at each routed hop.

## 14.2 The Routing Table

### Packet Forwarding

A router compares the destination network portion of an IP address with entries in its routing table. If it finds a matching route, it forwards the packet through the interface associated with the selected path.

A router forwards a packet toward either:
- A directly connected network containing the destination host.
- Another router (the next hop) on the path to the destination network.

A router does not forward an ordinary limited broadcast such as 255.255.255.255 to another network. It may inspect and act on particular broadcasts addressed to its services, but it does not propagate them as normal routed traffic.

### Routing Table Entries

A routing table contains network prefixes and information about how to reach those networks; it is not simply a list of every individual host.

Routes can be added in two main ways:

- **Dynamic routing:** routes are learned and updated using information exchanged with other routers.
- **Static routing:** routes are manually configured by an administrator.

A directly connected route identifies a network attached to one of the router's own interfaces. For example:

| Type | Network | Interface |
|---|---|---|
| C – Directly Connected | 10.0.0.0/8 | FastEthernet0/0 |
| C – Directly Connected | 172.16.0.0/16 | FastEthernet0/1 |

If the router has no matching route and no usable default route, it drops the packet.

### Default Route

A **Default Route** is used when no more specific route matches the destination network. It commonly directs traffic to an upstream router.

### Default Gateway

**Default Gateway:** The IP address of the router interface on the host's local network that the host uses to reach destinations outside its own subnet.

- The default gateway is an IPv4/IPv6 Layer 3 address, not a MAC address.
- It must be reachable on the host's local network.
- For a local destination, a host resolves the destination host's MAC address and sends directly.
- For a remote destination, a host resolves the default gateway's MAC address and sends the Ethernet frame to the router. The IP packet remains addressed to the final destination.

If a default gateway is missing or incorrect, local-subnet communication may still work, while communication with remote networks fails.

## 14.3 Create a LAN

### LAN Characteristics

**LAN (Local Area Network):** A local network, or a group of interconnected local networks, under the same administrative control.

LANs commonly use Ethernet or wireless protocols and typically provide high data rates. A LAN can span multiple buildings and include many hosts.

An **Intranet** is a private network accessible to an organization's members, employees, or other authorized users.

A LAN can place all hosts in one local IP network or divide them into multiple networks connected through a distribution-layer device such as a router.

### One Local Segment vs. Multiple Segments

**One local segment:**
- Hosts share one broadcast domain and can discover local peers using ARP.
- The design is simpler and can cost less.
- Hosts can communicate directly within the subnet.
- As the network grows, broadcasts and other traffic can consume more resources.
- Security and quality-of-service policies may be harder to apply between groups that share the same segment.

**Multiple network segments:**
- Routers connect the separate IP networks and keep their broadcast domains distinct.
- Broadcast traffic is contained within smaller areas.
- Segmentation can support security policies and quality-of-service requirements.
- Routing adds configuration and operational complexity and can introduce latency.

### Packet Tracer – Observe Traffic Flow in a Routed Network

The activity demonstrated an initially flat network with Sales, Finance, and Accounting departments in one IP network.

**Part 1 – Observe the unrouted LAN**

- The ARP cache on Sales1 was cleared.
- Sales1 used IPv4 address 192.168.1.6; Sales2 used 192.168.1.5.
- A ping between the Sales workstations succeeded.
- In Simulation Mode, an ARP Request was flooded by the switches throughout the shared broadcast domain.
- Hosts in Sales, Finance, and Accounting received the broadcast. The router received it on its interface but did not forward it into another network.

This demonstrated how a single large broadcast domain can cause devices to receive and process broadcasts that are not relevant to them.

**Part 2 – Reconfigure the LAN for routing**

The activity required separating the departmental LANs and connecting their switches to the Edge router rather than linking the department switches together. The router interfaces provide the Layer 3 boundaries between the networks. Hosts on the affected segments must obtain the correct IP configuration after the topology is changed.

**Part 3 – Observe the routed LAN**

After segmentation, a local ARP broadcast is limited to its own departmental broadcast domain. The router interface can receive the broadcast, but the router does not forward it into the other departmental networks.

**Main observation:** Multiple routed segments reduce the scope of broadcasts and can improve network efficiency, security, and manageability.

### Packet Tracer – Create a LAN

The activity connected two PCs and a printer to a switch, with an office router providing the local gateway and connectivity toward the ISP.

#### Addressing and Configuration

| Device / Interface | IPv4 address | Subnet mask | Notes |
|---|---|---|---|
| Office Router G0/0 | 209.165.200.234 | 255.255.255.252 | ISP-facing interface |
| Office Router G0/1 | 192.168.1.1 | 255.255.255.0 | LAN interface / default gateway |
| Admin PC | 192.168.1.2 | 255.255.255.0 | Received through DHCP |
| Manager PC | DHCP assigned | 255.255.255.0 | Received through DHCP |
| Printer | 192.168.1.100 | 255.255.255.0 | Static configuration |
| www.cisco.pt server | 209.165.200.225 | — | Web and DNS server in the activity |

The Admin PC also received:
- Default gateway: 192.168.1.1
- DNS server: 209.165.200.225

The printer was configured with the static address 192.168.1.100 and the LAN gateway 192.168.1.1.

#### Connectivity Verification

- The Admin PC successfully pinged the printer at 192.168.1.100.
- The Manager PC also successfully pinged the printer.
- The Admin PC accessed the web server using its IPv4 address.
- DNS resolution for www.cisco.pt was verified, and the site was accessed using the hostname.

#### Networking Commands

The activity introduced commands used to inspect host network configuration and the path to a destination:

- `ipconfig`: displays basic IP configuration, including IPv4 address, subnet mask, and default gateway.
- `ipconfig /all`: displays additional details such as the physical (MAC) address, DHCP status and server, DNS servers, and lease information.
- `tracert www.cisco.pt`: traces the Layer 3 path toward the destination and displays the intermediate hops that respond.

## 14.4 Module Summary and Quiz Takeaways

### Key Concepts

- Routing connects different Layer 3 IP networks.
- Switches forward using Layer 2 MAC addresses; routers route using Layer 3 IP addresses.
- Routers separate broadcast domains.
- A host uses its default gateway to reach destinations outside its local subnet.
- A routing table contains network prefixes and paths to reach them.
- A router uses a matching route or a default route; without either, it drops the packet.
- During ordinary routing, the Layer 2 header is removed and a new Layer 2 header is created for the outgoing link.
- MAC addresses change at each routed hop; source and destination IP addresses normally remain the same unless NAT is involved.
- A router does not forward an ordinary broadcast to another network.
- The router's default gateway address configured on a host is the IP address of the router interface on the same LAN.

### Important Address Distinctions

- `FF:FF:FF:FF:FF:FF` is the Ethernet broadcast destination MAC address (Layer 2).
- `255.255.255.255` is the IPv4 limited broadcast destination address (Layer 3).
- `255.255.255.255` can also appear as a subnet mask representing `/32` when used in that separate context.

### Commands Practiced

| Command | Purpose |
|---|---|
| `ipconfig` | View basic host IP configuration |
| `ipconfig /all` | View detailed host configuration, MAC, DHCP, DNS, and lease information |
| `ping <destination>` | Test IP reachability using ICMP Echo |
| `tracert <destination>` | Display the route/hops toward a destination |
| `arp -a` | Display the local ARP cache (IP-to-MAC mappings) |

## Key Takeaways

- Routing enables communication between different IP networks.
- The routing table guides the router's forwarding decision.
- The default gateway is the local router interface's IP address.
- Routers contain broadcasts within their originating broadcast domains.
- Each routed hop uses a new Layer 2 frame, while the Layer 3 source and destination normally remain unchanged.
- Network segmentation can reduce broadcast traffic and improve security and manageability.
- Packet Tracer activities demonstrated both an unrouted shared LAN and a LAN divided into routed segments.
