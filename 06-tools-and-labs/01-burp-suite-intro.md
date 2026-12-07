# 01 · Burp Suite Introduction

> **Module:** `06-tools-and-labs/01-burp-suite-intro.md`
> **Series:** Tools & Labs → Burp Suite

---

## What Is Burp Suite?

**Burp Suite** is an integrated platform developed by **PortSwigger** for performing web application security testing. It is the industry-standard tool used by security professionals, bug bounty hunters, and penetration testers for intercepting, analysing, and manipulating HTTP(S) traffic.

| Edition | Cost | Key Features |
|---------|------|-------------|
| **Community** | Free | Proxy, Repeater, Decoder, Sequencer (rate-limited Intruder) |
| **Professional** | ~$449/year | Full Intruder, automated Scanner, Collaborator, advanced features |
| **Enterprise** | Custom | CI/CD pipeline integration, scheduled scanning |

---

## Core Architecture

Burp Suite operates as a **local proxy** — your browser sends traffic to Burp, which inspects, modifies, and forwards it to the target:

```
Browser (configured to use proxy)
    │  HTTP/HTTPS
    ▼
┌─────────────────────┐
│   BURP SUITE PROXY  │ ← Intercept, view, modify
│   127.0.0.1:8080    │
└─────────────────────┘
    │
    ▼
Target Web Application
```

---

## Initial Setup

### 1. Configure Browser Proxy

```
Firefox: Settings → Network Settings → Manual Proxy
  HTTP Proxy: 127.0.0.1   Port: 8080

# Or use FoxyProxy extension for easy toggle
```

### 2. Install Burp's CA Certificate

To intercept HTTPS traffic, install Burp's CA certificate in your browser:

```
1. With Burp running, visit: http://burpsuite
2. Click "CA Certificate" to download
3. Browser → Settings → Certificates → Import → Select downloaded cert
4. Trust it for "Identifying websites"
```

---

## Core Tools

### 🔵 Proxy

The **heart of Burp Suite**. Acts as a man-in-the-middle between your browser and the target.

```
[Browser] ─► [Proxy: Intercept ON] ─► [Forward/Drop/Modify] ─► [Target]
```

**Key Features:**
- **Intercept tab:** Pause, view, and modify requests before they are sent
- **HTTP history tab:** Full log of all requests/responses
- **WebSockets history:** Inspect WebSocket frames
- Toggle intercept **On/Off** with `Ctrl+T`

**Common Use Cases:**
- Identify all parameters sent to the server
- Modify hidden form fields, cookies, tokens
- Test authorization (change user ID in request)
- Capture and replay authentication flows

---

### 🟠 Repeater

**Manually resend and modify individual requests** to test specific parameters, states, and vulnerabilities iteratively.

```
Proxy History → Right-click → "Send to Repeater" → Modify → Send → Analyse Response
```

**Workflow Example — Testing SQLi:**
1. Capture login request in Proxy
2. Send to Repeater
3. Modify the `username` parameter: `' OR '1'='1`
4. Click Send
5. Analyse response (login success? error message? timing?)
6. Iterate with different payloads

**Keyboard Shortcut:** `Ctrl+R` (send selected request to Repeater)

---

### 🔴 Intruder

**Automates customized attacks** by defining injection points and sending multiple payloads automatically.

#### Attack Types

| Type | Description | Use Case |
|------|-------------|---------|
| **Sniper** | One payload set, one parameter at a time | Brute-force a single field |
| **Battering Ram** | One payload set, same value in all positions | Username=password (credential stuffing) |
| **Pitchfork** | Multiple payload sets, synchronized | Username list + Password list (1:1 pairing) |
| **Cluster Bomb** | Multiple payload sets, all combinations | Full credential brute-force (every combo) |

#### Example: Password Brute Force

```
1. Capture POST /login request
2. Send to Intruder
3. Clear § markers → Select password value → Add §
4. Payloads → Load a wordlist (rockyou.txt)
5. Start Attack → Filter by response length/status
```

> ⚠️ **Community Edition:** Intruder is rate-limited (1 request/sec). Use **ffuf** or **Hydra** for speed.

---

### 🟢 Sequencer

**Analyses the randomness and entropy of session tokens** to determine if they are cryptographically secure.

**Workflow:**
1. Capture a response containing a session token
2. Right-click → "Send to Sequencer"
3. Select the token location
4. Collect 10,000+ token samples
5. Analyse entropy — if predictable, **session hijacking is feasible**

**What to look for:** Low entropy scores, sequential/timestamp-based tokens, predictable patterns.

---

### 🟣 Decoder

**Encode and decode data** in common formats:

| Format | Example |
|--------|---------|
| URL Encode | `hello world` → `hello+world` |
| Base64 | `admin` → `YWRtaW4=` |
| HTML Entities | `<script>` → `&lt;script&gt;` |
| Hex | `A` → `41` |
| Gzip | Decompress compressed responses |

---

### 🟡 Scanner (Pro Only)

Automatically discovers common vulnerabilities:
- SQL Injection, XSS, SSRF, Command Injection
- Path traversal, insecure deserialization
- Generates a prioritized vulnerability report with severity ratings

---

## Burp Collaborator (Pro)

A hosted service that detects **out-of-band (OOB) interactions** — used to detect blind SQLi, blind SSRF, blind command injection, and DNS exfiltration.

```bash
# Attacker's payload (causes DNS lookup to Collaborator)
; nslookup burp-collaborator-unique-id.burpcollaborator.net
```

---

## Useful Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| `Ctrl+T` | Toggle Intercept On/Off |
| `Ctrl+R` | Send to Repeater |
| `Ctrl+I` | Send to Intruder |
| `Ctrl+Shift+B` | Send to Burp Scanner |
| `Ctrl+F` | Forward intercepted request |

---

## 🔗 External References

1. [PortSwigger – Burp Suite Documentation](https://portswigger.net/burp/documentation/desktop)
2. [PortSwigger Web Security Academy (Free Labs)](https://portswigger.net/web-security)
3. [TryHackMe – Burp Suite Room](https://tryhackme.com/room/burpsuitebasics)

---

*Next: [02 · DVWA Setup →](./02-dvwa-setup.md)*

## Related Notes & Lab Applications
* [Computer Networking](../01-fundamentals/04-computer-networking.md)
* [SQL Injection](../03-web-application-security/03-sql-injection.md)
* [Command Injection](../03-web-application-security/04-command-injection.md)
* [Start Here](../START%20HERE.md)
