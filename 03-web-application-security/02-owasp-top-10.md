# 02 · OWASP Top 10

> **Module:** `03-web-application-security/02-owasp-top-10.md`
> **Series:** Web Application Security → OWASP Top 10

---

## What Is OWASP?

The **Open Web Application Security Project (OWASP)** is a non-profit foundation dedicated to improving software security. Their **Top 10** list benchmarks the most critical web application security risks, updated every 3–5 years using data from hundreds of organisations.

> Website: [https://owasp.org/www-project-top-ten/](https://owasp.org/www-project-top-ten/)

---

## OWASP Top 10 — 2021 Edition

![OWASP Top 10 2021](../assets/images/websec/owasp-top10.png)

| Rank | Category | CWEs Mapped | Key Risk |
|------|----------|-------------|---------|
| A01 | **Broken Access Control** | 34 CWEs | Unauthorised access to resources/functions |
| A02 | **Cryptographic Failures** | 29 CWEs | Sensitive data exposed due to weak/absent crypto |
| A03 | **Injection** | 33 CWEs | SQL, OS, LDAP, XSS injection attacks |
| A04 | **Insecure Design** | 40 CWEs | Missing security controls at the design stage |
| A05 | **Security Misconfiguration** | 20 CWEs | Default configs, open cloud storage, verbose errors |
| A06 | **Vulnerable & Outdated Components** | 3 CWEs | Libraries/frameworks with known CVEs |
| A07 | **Identification & Authentication Failures** | 22 CWEs | Weak passwords, no MFA, session fixation |
| A08 | **Software & Data Integrity Failures** | 10 CWEs | Unsigned updates, insecure deserialization |
| A09 | **Security Logging & Monitoring Failures** | 4 CWEs | Insufficient logging, no alerting |
| A10 | **Server-Side Request Forgery (SSRF)** | 1 CWE | Server fetches attacker-controlled URLs |

---

## A01 · Broken Access Control *(Most Critical)*

**What:** Users can act outside their intended permissions — accessing other users' data, performing admin functions, or bypassing authorization checks.

**Examples:**
- Changing `?user_id=123` to `?user_id=456` to view another user's account (IDOR)
- Accessing `/admin` panel without authentication
- Elevation from regular user to administrator role

**Mitigation:**
- Enforce access control server-side (never trust client)
- Deny by default — require explicit grants
- Audit and log access control failures
- CORS policy enforcement

---

## A02 · Cryptographic Failures

**What:** Sensitive data (passwords, credit cards, health records) exposed due to weak, absent, or misconfigured cryptography.

**Examples:**
- Transmitting credentials over HTTP instead of HTTPS
- Storing passwords in plaintext or with MD5/SHA-1
- Using weak/deprecated TLS versions (TLS 1.0, SSL 3.0)
- Hard-coded encryption keys in source code

**Mitigation:**
- Encrypt all sensitive data at rest (AES-256) and in transit (TLS 1.3)
- Hash passwords with bcrypt, scrypt, or Argon2 (not MD5/SHA-1)
- Disable caching for sensitive responses
- Never hard-code keys; use environment variables or vaults

---

## A03 · Injection

**What:** Untrusted data sent to an interpreter as part of a command or query, causing unintended execution.

**Types:**
- SQL Injection (CWE-89) — see [`03-sql-injection.md`](./03-sql-injection.md)
- OS Command Injection (CWE-78) — see [`04-command-injection.md`](./04-command-injection.md)
- Cross-Site Scripting (XSS) — injecting JavaScript into web pages
- LDAP Injection, XML Injection, NoSQL Injection

**Mitigation:**
- Use parameterized queries / prepared statements
- Server-side input validation and whitelisting
- Escape output appropriately for the context

---

## A04 · Insecure Design

**What:** Architectural flaws and missing security controls — vulnerabilities that exist because security was not considered during the design phase. Cannot be fixed by patching alone.

**Examples:**
- No rate limiting on password reset endpoints (brute-force possible)
- Business logic flaws (e.g., negative quantity in shopping cart = refund)
- Lack of separation between admin and user functions

**Mitigation:**
- Threat modelling during design phase
- Security requirements as part of the SDLC
- Use proven design patterns and reference architectures

---

## A05 · Security Misconfiguration

**What:** Insecure default configurations, open cloud storage, verbose error messages, and unnecessary features enabled.

**Examples:**
- Default credentials not changed (admin/admin)
- AWS S3 bucket publicly readable
- Stack traces exposed in HTTP error responses
- Directory listing enabled on web server
- Unnecessary HTTP methods enabled (DELETE, TRACE)

**Mitigation:**
- Minimal platform — disable/remove unused features
- Automated configuration review (CIS Benchmarks)
- Separate development and production environments

---

## A06 · Vulnerable & Outdated Components

**What:** Using libraries, frameworks, or other software components with known vulnerabilities (CVEs).

**Famous Examples:**
- **Log4Shell (CVE-2021-44228)** — Log4j RCE, CVSS 10.0
- **Heartbleed (CVE-2014-0160)** — OpenSSL memory disclosure
- **Struts (CVE-2017-5638)** — Used in the Equifax breach

**Mitigation:**
- Maintain a Software Bill of Materials (SBOM)
- Continuously monitor for CVEs (Dependabot, Snyk)
- Remove unused dependencies
- Patch promptly — automate where possible

---

## A07 · Identification & Authentication Failures

**What:** Weak authentication mechanisms allowing attackers to compromise accounts.

**Examples:**
- No MFA on admin accounts
- Weak/common passwords allowed
- Credential stuffing due to no account lockout
- Session tokens exposed in URLs
- Session not invalidated after logout

**Mitigation:**
- Enforce MFA for all accounts
- Implement account lockout and CAPTCHA
- Use secure, random session tokens (HttpOnly, Secure flags)
- Password strength enforcement + Have I Been Pwned integration

---

## A08 · Software & Data Integrity Failures

**What:** Code and infrastructure that doesn't protect against integrity violations — including insecure deserialization and tampered CI/CD pipelines.

**Examples:**
- Application deserializing untrusted Java/PHP objects (RCE)
- SolarWinds supply chain attack — malicious update package
- Auto-update mechanism without signature verification

**Mitigation:**
- Use digital signatures to verify software and updates
- Secure CI/CD pipeline with code signing
- Review serialized objects from untrusted sources

---

## A09 · Security Logging & Monitoring Failures

**What:** Insufficient logging, monitoring, and alerting — meaning attacks go undetected until significant damage is done.

**Examples:**
- No logs for login failures or access control violations
- Logs stored only locally (deleted by attacker)
- No alerts for suspicious patterns (off-hours access, bulk downloads)

**Mitigation:**
- Log all authentication events, access control failures, and admin actions
- Centralize logs (SIEM: Splunk, Elastic/ELK, Microsoft Sentinel)
- Set up automated alerts and thresholds
- Test incident response procedures

---

## A10 · Server-Side Request Forgery (SSRF)

**What:** Server fetches a user-supplied URL, allowing attackers to make requests from the server's context — bypassing firewalls to reach internal services.

**Example Attack:**
```
# Attacker input to a "URL fetch" feature:
http://169.254.169.254/latest/meta-data/  # AWS EC2 metadata
http://internal-db.company.com:5432/       # Internal database
```

**Mitigation:**
- Validate and sanitize all user-supplied URLs
- Allowlist approved destinations/IP ranges
- Disable HTTP redirections from fetched URLs
- Use metadata API security (AWS IMDSv2)

---

## OWASP Top 10 — Historical Trends

| Category | 2013 | 2017 | 2021 |
|----------|------|------|------|
| Injection | A01 | A01 | A03 |
| Broken Auth | A02 | A02 | A07 |
| Broken Access Control | A04+A07 | A05 | **A01** |
| SSRF | — | — | A10 |
| Insecure Design | — | — | A04 (NEW) |

---

## 🔗 External References

1. [OWASP Top 10 Official (2021)](https://owasp.org/Top10/)
2. [PortSwigger – OWASP Top 10 Labs](https://portswigger.net/web-security/all-labs)
3. [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/)

---

*← [01 · Introduction](./01-introduction.md) | Next: [03 · SQL Injection →](./03-sql-injection.md)*
