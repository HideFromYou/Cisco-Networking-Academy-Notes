# Module 12 – Gateways to Other Networks

## 12.0 Introduction

A host can communicate directly with devices on its local network. To reach a destination on another IP network, it sends traffic to a router interface on the local subnet. That router interface is the host's default gateway.

## 12.1 Default Gateway

**Default Gateway:** The IP address of the router interface on the local network that a host uses to reach destinations outside its own subnet.
*(The IP address of the router interface on the local network that a host uses to reach destinations outside its own subnet.)*

- The default gateway is a logical Layer 3 address (an IP address), not a MAC address.
- It must be reachable on the host's local network.
- A host compares the destination IP address with its own network/subnet information.
- If the destination is local, the host can communicate directly at Layer 2.
- If the destination is remote, the host sends the frame to the MAC address of its default gateway.

If the default gateway is missing or incorrect, local-subnet communication may still work, but communication with remote networks will fail.

## 12.2 NAT on a Wireless Router

### Private LAN and Public WAN

A home wireless router commonly connects a private LAN, where local devices use private IPv4 addresses, to a WAN/Internet interface that uses an address assigned by the ISP or upstream network.

The router can provide DHCP service to LAN clients and obtain WAN configuration as a DHCP client.

### NAT and PAT

**NAT (Network Address Translation):** Translates IP addresses as packets pass between networks, commonly translating a private source address to a public address.
*(Translates IP addresses as packets pass between networks, commonly translating a private source address to a public address.)*

**PAT (Port Address Translation):** Uses transport-layer port numbers to allow multiple internal connections/devices to share one public IPv4 address.
*(Uses transport-layer port numbers to allow multiple internal connections/devices to share one public IPv4 address.)*

NAT/PAT allows multiple devices using private addresses to access external networks through a public address.

## 12.3 Packet Tracer – Examine NAT on a Wireless Router

The completed activity used the following original wireless-router configuration:

### WAN / Internet Interface

| Setting | Value |
|---|---|
| Internet IPv4 address | 209.165.200.227 |
| Subnet mask | 255.255.255.224 |
| Default gateway | 209.165.200.225 |
| DNS server | 209.165.200.226 |

### LAN Interface and DHCP

| Setting | Value |
|---|---|
| LAN IPv4 address | 192.168.1.1 |
| Subnet mask | 255.255.255.0 |
| DHCP range | 192.168.1.100 – 192.168.1.149 |

The PCs received:
- PC4: 192.168.1.100
- PC5: 192.168.1.101
- PC6: 192.168.1.102
- PC7: 192.168.1.103

The HTTP server was ciscolearn.nat.com, with IPv4 address 209.165.200.228.

### Observing NAT in Simulation Mode

For the HTTP request from PC4 to the web server:

**Before NAT, leaving the LAN host:**
- Source IP: 192.168.1.100
- Destination IP: 209.165.200.228
- TCP source port: 1026
- TCP destination port: 80

**After NAT, leaving the wireless router toward the WAN:**
- Source IP: 209.165.200.227
- Destination IP: 209.165.200.228
- TCP source port: 1026
- TCP destination port: 80

The server's response was addressed to the router's public address and TCP port 1026; the router used its translation state to deliver the response to the internal client.

The activity demonstrated that NAT changes the source IP address for outbound traffic. With PAT, port information is also used to keep multiple internal connections distinct.

## Key Takeaways

- The default gateway is the local router interface's IP address, not its MAC address.
- A wrong default gateway can prevent remote-network communication while local communication continues.
- Home routers commonly use private addressing on the LAN and public addressing on the WAN.
- NAT translates addresses; PAT uses port numbers so multiple internal devices can share a public IPv4 address.
- In the Packet Tracer activity, the source IP changed from 192.168.1.100 to 209.165.200.227 as the request passed through NAT.
