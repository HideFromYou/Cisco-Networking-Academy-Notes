# Module 11 – Dynamic Addressing with DHCP

## 11.0 Introduction

A host needs valid network configuration to communicate. This configuration can be entered manually or assigned automatically by a DHCP server. Dynamic Host Configuration Protocol (DHCP) reduces the work and errors associated with manually configuring large numbers of devices.

## 11.1 Static and Dynamic Addressing

### Static Addressing

**Static IP Addressing:** Network configuration is manually entered on a device.
*(Network configuration is manually entered on a device.)*

At minimum, an IPv4 host generally needs an IP address, subnet mask, and default gateway. Static addressing is useful for devices that should retain a predictable address, such as printers, servers, and network infrastructure devices.

- Provides stable, predictable addressing.
- Requires manual configuration and accurate address documentation.
- Manual entry can introduce configuration errors.
- Addresses are normally assigned permanently and are not routinely returned to a shared pool.

### Dynamic Addressing

**Dynamic IP Addressing:** Network configuration is automatically provided to a host by a DHCP server.
*(Network configuration is automatically provided to a host by a DHCP server.)*

DHCP can provide an IP address, subnet mask, default gateway, and other configuration such as DNS server information.

- Reduces administrator workload in larger networks.
- Reduces manual configuration errors.
- Uses leases, so an address is assigned for a limited period.
- An address can return to the available pool when a lease expires or is released, allowing reuse.
- Is convenient for mobile and frequently changing client devices.

### DHCP Client and DHCP Server Roles

- A **DHCP client** requests network configuration.
- A **DHCP server** supplies the configuration and manages address leases.

A home wireless router commonly performs both roles:
- On its WAN/Internet interface, it may act as a DHCP client and receive configuration from the ISP.
- On its LAN, it acts as a DHCP server and assigns private addresses to local clients.

In larger networks, DHCP may be provided by a dedicated Windows or Linux server. A router or other network device can also provide DHCP service.

## 11.2 DHCP Operation and Configuration

### 11.2.1 How DHCP Works – DORA

The common DHCPv4 address assignment exchange is known as **DORA**:

1. **Discover:** The client broadcasts a DHCP Discover message to locate DHCP servers. The message identifies the client, including its MAC address.
2. **Offer:** A DHCP server responds with an offer containing a proposed IP address and configuration such as the subnet mask and default gateway.
3. **Request:** The client sends a DHCP Request indicating that it wants to use the offered configuration.
4. **Acknowledgment (ACK):** The server confirms the lease and records the address assignment for the client.

The example used in the course video offered the client 192.168.1.15.

### 11.2.2 DHCP Service Configuration

A home wireless router often has DHCP enabled by default. Its LAN interface has an IP address that clients can use as their default gateway.

The DHCP configuration determines the pool from which client addresses are assigned. In the course demonstration, the router assigned addresses beginning at .100 to three PCs, which received .100, .101, and .102 in that example.

The exact address a client receives depends on the DHCP pool and lease state; device labels do not guarantee a particular allocation order.

### 11.2.3 Packet Tracer – Configure DHCP on a Wireless Router

The activity used the following initial wireless-router LAN/DHCP settings:

| Setting | Value |
|---|---|
| Router LAN IP address | 192.168.0.1 |
| Subnet mask | 255.255.255.0 |
| DHCP server | Enabled |
| Starting IP address | 192.168.0.100 |
| Maximum users | 50 |
| Lease duration | 1 day |

Observed final client addresses in the activity:

| Device | Final IPv4 address |
|---|---|
| PC0 | 192.168.0.101 |
| PC1 | 192.168.0.103 |
| PC2 | 192.168.0.102 |

PC1 initially had an APIPA address (169.254.x.x) because it had not obtained a DHCP lease. After renewing its address, it received 192.168.0.103.

This demonstrates that DHCP assignments do not necessarily follow PC numbering or a predictable order, and that a client may temporarily show an APIPA address when DHCP configuration fails.

## Key Takeaways

- Static addressing is manually configured and is useful when a stable address is required.
- Dynamic addressing uses DHCP to assign configuration automatically through leases.
- DHCP clients request configuration; DHCP servers provide it.
- DORA means Discover, Offer, Request, Acknowledgment.
- A home router can be a DHCP client on its WAN interface and a DHCP server on its LAN.
- An address in 169.254.0.0/16 can indicate that a host failed to obtain normal DHCP configuration.
