# 01 · Introduction to Web Application Security

> **Module:** `03-web-application-security/01-introduction.md`
> **Series:** Web Application Security → Introduction

---

## Brief History & Evolution of the Web

### ARPANET (1969)
- Established by the **U.S. Department of Defense (Pentagon)**
- Prioritized: **connectivity**, **decentralization**, and **resource sharing** among distant research institutions
- Used **packet switching** — breaking data into small packets for resilient routing
- Security was an afterthought; trust was assumed among academic/government users

### Web 1.0 — The Static Web (1989/1991)
- **Tim Berners-Lee** invented the World Wide Web at **CERN** in 1989; first web page went live in 1991
- Focused on user-friendly **information sharing** via **static HTML pages**
- Examples: Yahoo!, early Geocities, Yahooligans
- Read-only content — users consumed, did not participate

### Web 2.0 — The Interactive Web (Early 2000s–Present)
- Shifted to **high user interactivity**, dynamic content, and real-time updates
- Powered by: **HTML5, CSS3, JavaScript** frameworks (React, Angular, Vue)
- Accessible across diverse devices — desktops, mobile, IoT
- Server-side: PHP, Node.js, Python (Django/Flask), Ruby on Rails
- New attack surface: **user-generated content, APIs, dynamic queries**

### Web 3.0 — Decentralised Web (Emerging)
- Blockchain-based, decentralised applications (dApps)
- New attack vectors: **smart contract vulnerabilities**, crypto wallet theft, rug pulls

---

## Why Web Application Security Matters

Web applications are the most targeted attack vector in modern breaches because they are:
- **Publicly accessible** — anyone with internet can probe them
- **Complex** — thousands of lines of code with many dependencies
- **Connected to sensitive data** — databases, PII, payment systems
- **Constantly evolving** — new features introduce new vulnerabilities

---

## Anatomy of a URL

Every web request begins with parsing a URL. Understanding each component is critical for recognizing injection points and security controls.

![URL Anatomy Diagram](../assets/images/websec/url-anatomy.png)

```
https://admin:secret@api.example.com:8443/v2/users?id=1&role=admin#profile
│       │     │      │               │    │         │               │
│       │     │      │               │    │         └─── Query String
│       │     │      │               │    └──────────── Path
│       │     │      │               └───────────────── Port
│       │     │      └───────────────────────────────── Hostname
│       │     └──────────────────────────────────────── Password (avoid!)
│       └────────────────────────────────────────────── Username
└────────────────────────────────────────────────────── Scheme / Protocol
```

### URL Components Reference

| Component | Syntax | Description | Security Note |
|-----------|--------|-------------|---------------|
| **Scheme** | `https://` | Communication protocol | Prefer HTTPS over HTTP |
| **Credentials** | `user:pass@` | Embedded login (legacy) | Never use — credentials in URLs are logged |
| **Hostname** | `api.example.com` | Domain/subdomain/IP | Subdomain takeover risk |
| **Port** | `:8443` | Virtual service door | Non-standard ports may bypass WAF rules |
| **Path** | `/v2/users` | Resource location on server | Path traversal (`../../etc/passwd`) |
| **Query String** | `?id=1&role=admin` | Additional parameters | Primary SQLi/XSS injection point |
| **Fragment** | `#profile` | Client-side anchor | Processed by browser, not server |

---

## HTTP Methods & Their Security Implications

| Method | Purpose | Risk |
|--------|---------|------|
| **GET** | Retrieve resource | Query params in URL — logged, cached |
| **POST** | Submit data (body) | CSRF, form injection |
| **PUT** | Replace resource | Unauthorized modification |
| **PATCH** | Partial update | Privilege escalation |
| **DELETE** | Remove resource | Destructive — requires authorization |
| **OPTIONS** | Discover allowed methods | Information disclosure |
| **HEAD** | GET without body | Reconnaissance |

---

## HTTP Security Headers

Essential headers that defend against common web attacks:

| Header | Purpose |
|--------|---------|
| `Content-Security-Policy` | Restricts sources for scripts, styles, images (XSS mitigation) |
| `X-Frame-Options: DENY` | Prevents clickjacking (embedding in iframes) |
| `Strict-Transport-Security` | Forces HTTPS for a defined period (HSTS) |
| `X-Content-Type-Options: nosniff` | Prevents MIME type sniffing |
| `Referrer-Policy` | Controls what referrer info is sent |
| `Permissions-Policy` | Restricts browser feature access (camera, mic) |

---

## CIA Triad in Web Security Context

| Pillar | Web Application Threat | Control |
|--------|----------------------|---------|
| **Confidentiality** | Data exposure, session theft | HTTPS/TLS, encryption, access controls |
| **Integrity** | SQL injection, XSS, CSRF | Input validation, parameterized queries, CSRF tokens |
| **Availability** | DDoS, resource exhaustion | Rate limiting, WAF, CDN, scaling |

---

## 🔗 External References

1. [PortSwigger Web Security Academy](https://portswigger.net/web-security)
2. [OWASP Web Security Testing Guide (WSTG)](https://owasp.org/www-project-web-security-testing-guide/)
3. [MDN Web Docs – HTTP Overview](https://developer.mozilla.org/en-US/docs/Web/HTTP/Overview)

---

*Next: [02 · OWASP Top 10 →](./02-owasp-top-10.md)*
