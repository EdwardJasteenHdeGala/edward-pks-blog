# 04 · Computer Networking

> **Module:** `01-fundamentals/04-computer-networking.md`
> **Series:** Fundamentals → Networking

---

## The OSI Model

The **Open Systems Interconnection (OSI)** model is a conceptual framework for understanding how data travels across a network in 7 layers.

![OSI Model – Layers, Protocols & Attacks](../assets/images/fundamentals/osi-model.png)

| Layer | Name | Protocol Examples | Attack Examples |
|-------|------|-------------------|-----------------|
| 7 | **Application** | HTTP, DNS, FTP, SMTP | SQLi, XSS, SSRF |
| 6 | **Presentation** | TLS/SSL, JPEG, MPEG | SSL stripping |
| 5 | **Session** | NetBIOS, RPC | Session hijacking |
| 4 | **Transport** | TCP, UDP | SYN floods, port scanning |
| 3 | **Network** | IP, ICMP, ARP | IP spoofing, routing attacks |
| 2 | **Data Link** | Ethernet, 802.11 (Wi-Fi) | ARP poisoning, MAC spoofing |
| 1 | **Physical** | Cables, Radio, Fiber | Wiretapping, jamming |

> **Mnemonic:** *Please Do Not Throw Sausage Pizza Away* (Physical → Application)

---

## TCP/IP Model

The practical 4-layer model used in real-world networking:

```
┌─────────────────────────────┐
│   Application Layer          │  HTTP, DNS, FTP, SMTP, SSH
├─────────────────────────────┤
│   Transport Layer            │  TCP, UDP
├─────────────────────────────┤
│   Internet Layer             │  IP, ICMP, ARP
├─────────────────────────────┤
│   Network Access Layer       │  Ethernet, Wi-Fi, MAC
└─────────────────────────────┘
```

---

## TCP Three-Way Handshake

![TCP Three-Way Handshake](../assets/images/fundamentals/tcp-handshake.png)

```
Client                        Server
  │                              │
  │──────── SYN ────────────────►│  "I want to connect"
  │                              │
  │◄────── SYN-ACK ─────────────│  "OK, I acknowledge"
  │                              │
  │──────── ACK ────────────────►│  "Connection established"
  │                              │
  │       [DATA TRANSFER]        │
```

- **SYN Flood Attack:** Attacker sends thousands of SYN packets but never completes the handshake, exhausting server resources (DoS)

---

## Common Protocols & Ports

| Port | Protocol | Notes |
|------|----------|-------|
| 20/21 | FTP | File transfer (unencrypted) |
| 22 | SSH | Secure shell remote access |
| 23 | Telnet | Unencrypted remote shell (legacy — avoid) |
| 25 | SMTP | Email sending |
| 53 | DNS | Domain Name System (UDP/TCP) |
| 80 | HTTP | Web traffic (unencrypted) |
| 443 | HTTPS | Web traffic (TLS encrypted) |
| 139/445 | SMB | Windows file sharing |
| 3306 | MySQL | Database |
| 3389 | RDP | Windows Remote Desktop |
| 8080 | HTTP-Alt | Often used for dev servers |

---

## DNS — Domain Name System

DNS resolves human-readable domain names to IP addresses.

```
Browser → Resolver → Root Server → TLD Server → Authoritative NS → IP
```

### DNS Record Types

| Record | Purpose |
|--------|---------|
| **A** | Maps domain → IPv4 address |
| **AAAA** | Maps domain → IPv6 address |
| **CNAME** | Canonical name / alias |
| **MX** | Mail exchange server |
| **TXT** | Arbitrary text (SPF, DKIM records) |
| **NS** | Nameserver for the domain |
| **PTR** | Reverse DNS (IP → domain) |

### DNS-Based Attacks

- **DNS Spoofing / Cache Poisoning:** Injecting malicious DNS records to redirect traffic
- **DNS Exfiltration:** Encoding data in DNS queries to bypass firewalls
- **Zone Transfer Abuse:** Misconfigured servers exposing all DNS records

---

## HTTP / HTTPS Protocol

### HTTP Request Structure

```http
GET /login.php?user=admin HTTP/1.1
Host: vulnerable.example.com
User-Agent: Mozilla/5.0
Accept: text/html
Cookie: session=abc123
```

### HTTP Response Structure

```http
HTTP/1.1 200 OK
Content-Type: text/html
Set-Cookie: session=newtoken; HttpOnly; Secure
X-Frame-Options: DENY

<html>...</html>
```

### HTTP Status Codes

| Code | Meaning |
|------|---------|
| 200 | OK — Success |
| 301/302 | Redirect |
| 400 | Bad Request |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Not Found |
| 500 | Internal Server Error |
| 502 | Bad Gateway |

---

## Packet Analysis with Wireshark

Wireshark captures and analyses network traffic in real time.

```
# Useful Wireshark Display Filters
http                          # HTTP traffic only
tcp.port == 443               # HTTPS traffic
ip.addr == 192.168.1.100      # Traffic to/from a specific IP
dns                           # DNS queries
tcp.flags.syn == 1            # SYN packets (port scan detection)
http.request.method == "POST" # POST requests (credential capture)
```

---

## Subnetting Quick Reference

| CIDR | Subnet Mask | Hosts |
|------|-------------|-------|
| /8 | 255.0.0.0 | 16,777,214 |
| /16 | 255.255.0.0 | 65,534 |
| /24 | 255.255.255.0 | 254 |
| /28 | 255.255.255.240 | 14 |
| /30 | 255.255.255.252 | 2 |
| /32 | 255.255.255.255 | 1 (host route) |

---

## 🔗 External References

1. [RFC 791 – Internet Protocol](https://www.rfc-editor.org/rfc/rfc791)
2. [Wireshark Official Documentation](https://www.wireshark.org/docs/)
3. [Cloudflare Learning – DNS](https://www.cloudflare.com/learning/dns/what-is-dns/)

---

*← [03 · Programming Basics](./03-programming-basics.md) | Next Module: [Security Models & Frameworks →](../02-security-models-frameworks/01-cia-triad.md)*
