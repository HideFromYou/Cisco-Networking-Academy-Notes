# Module 16 – Application Layer Services

## 16.0 Introduction

**Module focus:** Application-layer services that allow users and applications to access network resources.

The Application Layer is the layer closest to the end user. It provides protocols and services that applications use to exchange information across a network. Examples include web browsing, name resolution, file transfer, and email.

## Core Concepts

### Client and Server

- A **client** is an application or device that requests a service.
- A **server** provides the requested service.
- A single server can provide multiple application services, commonly distinguished by destination port numbers.
- The application protocol defines how the client and server format and exchange requests and responses.

### Domain Name System (DNS)

**DNS** translates human-readable domain names into IP addresses so clients can locate network hosts and services.

Example:
- A user enters a domain name in a browser.
- The client uses DNS to resolve the name to an IP address.
- The client can then communicate with the destination server.

DNS commonly uses UDP port **53** for queries, while TCP port **53** is also used in cases such as zone transfers and responses requiring TCP.

### Web Services: HTTP and HTTPS

- **HTTP (Hypertext Transfer Protocol)** is used to transfer web resources between a client and a web server.
- **HTTPS** is HTTP protected by TLS, providing encryption and server authentication (and integrity protection) for the connection.
- Common default ports: HTTP **80/TCP**, HTTPS **443/TCP**.

A web browser acts as the client and requests resources from a web server.

### URL Structure

A **URL (Uniform Resource Locator)** identifies the location of a resource and the protocol used to access it.

Example:

```text
https://www.example.com/author/book.html#page155
```

| Part | Example | Meaning |
|---|---|---|
| Scheme / protocol | `https` | Protocol used to access the resource |
| Host / domain name | `www.example.com` | Host being accessed |
| Path | `/author/book.html` | Location of the resource on the host |
| Fragment | `#page155` | Reference to a section within the resource |

A URL can also contain a port, query string, or user information, depending on the application and URL.

### File Transfer and Email Services

Common application-layer services include:

| Service / Protocol | Purpose | Common port |
|---|---|---:|
| FTP | File Transfer Protocol; transfers files between client and server | TCP 20/21 |
| SMTP | Sends email between clients and mail servers or between mail servers | TCP 25 (also 587 for submission) |
| POP3 | Retrieves email from a mail server | TCP 110 |
| IMAP | Accesses and manages email stored on a mail server | TCP 143 |
| DNS | Resolves domain names to IP addresses | UDP/TCP 53 |
| HTTP | Transfers web resources | TCP 80 |
| HTTPS | Secure web communication using TLS | TCP 443 |

**Security note:** Traditional FTP, Telnet, and basic HTTP do not provide the same transport encryption as secure alternatives. When credentials or sensitive data are involved, use secure protocols and properly configured TLS.

## Practical Understanding

When a user enters a website address:

1. The browser interprets the URL and identifies the scheme and hostname.
2. DNS resolves the hostname to an IP address when needed.
3. The client connects to the server using the appropriate transport protocol and destination port.
4. The browser sends an HTTP request (or HTTPS-protected HTTP request).
5. The server returns the requested resource or an error response.

## Pentesting Connection

- **DNS enumeration:** DNS behavior can reveal hostnames and service infrastructure.
- **HTTP/HTTPS testing:** Web applications can be assessed for authentication, authorization, input validation, and insecure configurations.
- **URL analysis:** Separating scheme, hostname, path, query parameters, and fragment helps understand browser navigation and HTTP requests.
- **Service identification:** Knowing common ports helps interpret Nmap results, but a port number alone does not prove which service is running.

## Key Takeaways

- The Application Layer provides network services used by end-user applications.
- DNS resolves domain names to IP addresses.
- HTTP transfers web resources; HTTPS protects HTTP communication with TLS.
- A URL identifies the protocol, host, and resource location; it may also include a fragment.
- FTP transfers files, SMTP sends email, and POP3/IMAP retrieve or manage email.
- Clients request services; servers provide them.

## Progress

Module 16 topics were reviewed through the course material and checkpoint questions, including URL components and identifying the application-layer service requested from a server.
