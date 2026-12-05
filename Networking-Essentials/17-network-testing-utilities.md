# Module 17 – Network Testing Utilities

## 17.0 Introduction

**Module focus:** Command-line utilities used to test network connectivity, inspect routes, and troubleshoot host networking.

Network testing utilities help determine whether a destination is reachable, identify the path packets take, and inspect local network configuration and connections.

## 17.1 Ping

**ping** tests IP reachability by sending ICMP Echo Requests and listening for ICMP Echo Replies.

Example:

```cmd
ping 8.8.8.8
```

What it can help identify:
- Whether a destination responds to ICMP Echo Requests.
- Approximate round-trip time (latency).
- Packet loss during the test.

**Important:** A failed ping does not always mean the host is offline. Firewalls or network policies may block ICMP.

### Useful Windows ping options

| Option | Function |
|---|---|
| `ping -a` | Attempts to resolve an address to a hostname |
| `ping -4` | Forces the use of IPv4 |
| `ping -6` | Forces the use of IPv6 |
| `ping -t` | Pings continuously until stopped manually |

Examples:

```cmd
ping -4 8.8.8.8
ping -6 2001:4860:4860::8888
ping -t 192.168.1.1
```

Stop a continuous ping with **Ctrl+C**.

## 17.2 Tracert / Traceroute

**tracert** (Windows) and **traceroute** (Linux/macOS) help identify the routers or Layer 3 hops along the path toward a destination.

Windows example:

```cmd
tracert 8.8.8.8
```

How it works at a high level:
1. The utility sends probes with progressively increasing TTL (Time To Live) values.
2. Each router decreases the TTL as it forwards a packet.
3. When TTL reaches zero, a router may return an ICMP Time Exceeded message.
4. By collecting these responses, the utility can display intermediate hops toward the destination.

**What it is useful for:**
- Viewing the route toward a destination.
- Identifying where delays or routing problems may occur.
- Observing which intermediate routers respond.

A hop shown as a timeout does not automatically prove that router is broken; it may simply filter or deprioritize probe responses.

## 17.3 Netstat

**netstat** displays network connection information on the local host.

Example:

```cmd
netstat
```

It can show:
- Protocol (for example, TCP).
- Local address and port.
- Foreign (remote) address and port.
- Connection state, such as `ESTABLISHED`.

Useful option:

```cmd
netstat -n
```

The `-n` option displays addresses and port numbers numerically instead of resolving them to names.

Another commonly useful Windows form is:

```cmd
netstat -ano
```

This includes numeric endpoints and the owning process ID (PID), which can help correlate a connection with a local process.

## 17.4 IP Configuration and DNS Cache

### ipconfig

The Windows `ipconfig` command displays and manages TCP/IP configuration information for network adapters.

```cmd
ipconfig
ipconfig /all
```

- `ipconfig` displays basic IP configuration.
- `ipconfig /all` displays detailed configuration, including adapter information, MAC address, DHCP, DNS, and gateway details.

### DNS cache commands

```cmd
ipconfig /displaydns
ipconfig /flushdns
```

- `ipconfig /displaydns` displays the contents of the local DNS resolver cache.
- `ipconfig /flushdns` clears the local DNS resolver cache.

These commands are useful when investigating name-resolution problems or checking cached DNS records.

## Choosing the Right Utility

| Goal | Utility |
|---|---|
| Test whether an IP destination responds | `ping` |
| View routers / hops along the path | `tracert` |
| Inspect active network connections and ports | `netstat` |
| View local IP configuration | `ipconfig` |
| Display cached DNS records | `ipconfig /displaydns` |
| Clear the local DNS cache | `ipconfig /flushdns` |

## Pentesting Connection

- **Discovery:** Ping can help test reachability, although ICMP may be filtered.
- **Network mapping:** Traceroute can reveal responding hops and aspects of the path to a target.
- **Host enumeration:** Netstat can reveal listening services and active connections on a machine where you have authorized access.
- **Troubleshooting:** ipconfig and DNS cache commands help diagnose addressing and name-resolution issues.

Use these utilities only on systems and networks you own or are authorized to assess.

## Key Takeaways

- `ping` tests reachability using ICMP Echo messages.
- `tracert` displays the route and intermediate hops toward a destination.
- `netstat` displays network connections, endpoints, protocols, and states.
- `ipconfig` displays local TCP/IP configuration.
- `ipconfig /displaydns` displays the DNS cache; `ipconfig /flushdns` clears it.
- A timeout or missing response is not conclusive proof that a host or router is unavailable.

## Progress

Module 17 utilities were reviewed through the course questions, including ping options, tracert, netstat, and DNS cache commands.
