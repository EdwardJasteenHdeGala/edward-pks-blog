# 01 · The CIA Triad

> **Module:** `02-security-models-frameworks/01-cia-triad.md`
> **Series:** Security Models & Frameworks → CIA Triad

---

## Overview

The **CIA Triad** is the foundational model of information security. Every security control, policy, and mechanism can be mapped back to protecting one or more of its three pillars.

![CIA Triad Diagram](../assets/images/frameworks/cia-triad.png)

```
           ┌─────────────────────┐
           │                     │
           │   CONFIDENTIALITY   │
           │                     │
           └──────────┬──────────┘
                      │
          ┌───────────┴───────────┐
          │                       │
┌─────────┴──────┐       ┌────────┴───────┐
│                │       │                │
│   INTEGRITY    │       │  AVAILABILITY  │
│                │       │                │
└────────────────┘       └────────────────┘
```

---

## Confidentiality

**Goal:** Ensure that information is accessible only to those authorized to access it.

### Threats to Confidentiality
- Eavesdropping / Sniffing
- Insecure data storage (unencrypted)
- Overprivileged accounts
- Social engineering / Phishing

### Controls

| Control | Description |
|---------|-------------|
| **Encryption** | AES-256 (data at rest), TLS 1.3 (data in transit) |
| **Access Control** | Role-Based Access Control (RBAC), Attribute-Based (ABAC) |
| **Least Privilege** | Grant only the minimum permissions needed |
| **Multi-Factor Authentication (MFA)** | Require multiple identity proofs |
| **Data Classification** | Label data sensitivity (Public, Internal, Confidential, Secret) |

---

## Integrity

**Goal:** Safeguard the accuracy and completeness of information and processing methods.

### Threats to Integrity
- Man-in-the-Middle (MitM) attacks
- SQL Injection (data tampering)
- Insider threats / unauthorized modification
- Malware / ransomware corruption

### Controls

| Control | Description |
|---------|-------------|
| **Cryptographic Hashing** | SHA-256 produces a unique digest — any change alters the hash |
| **Digital Signatures** | RSA/ECDSA signatures prove data origin and integrity |
| **File Integrity Monitoring (FIM)** | Tools like Tripwire detect unauthorized file changes |
| **Version Control** | Git provides a tamper-evident history of changes |
| **Input Validation** | Prevent malicious data from entering systems |

---

## Availability

**Goal:** Ensure that authorized users have reliable, timely access to systems and data.

### Threats to Availability
- Distributed Denial of Service (DDoS)
- Hardware/software failures
- Natural disasters
- Misconfiguration

### Controls

| Control | Description |
|---------|-------------|
| **High Availability (HA)** | Redundant systems, load balancers, failover clusters |
| **Disaster Recovery (DR)** | Documented recovery procedures and tested backups |
| **DDoS Mitigation** | Rate limiting, traffic scrubbing, CDN-based protection |
| **RAID Storage** | Redundant Array of Independent Disks — survives disk failure |
| **UPS / Generator** | Power redundancy to prevent outage-induced downtime |
| **Patch Management** | Keep systems updated to prevent exploit-driven crashes |

---

## The DAD Triad — Opposites

The **DAD Triad** represents what attackers try to achieve:

| CIA Pillar | Attack Goal | Example |
|-----------|-------------|---------|
| Confidentiality | **Disclosure** | Data breach exposing PII |
| Integrity | **Alteration** | Tampering with financial records |
| Availability | **Denial** | DDoS taking down a website |

---

## Beyond CIA — Extended Principles

| Principle | Description |
|-----------|-------------|
| **Authentication** | Verifying identity before granting access |
| **Authorization** | Determining what an authenticated user is allowed to do |
| **Non-Repudiation** | Preventing denial of actions (digital signatures, audit logs) |
| **Accountability** | Tying actions to identities through logging |
| **Privacy** | Protecting personal data in line with regulations (GDPR, HIPAA) |

---

## 🔗 External References

1. [NIST SP 800-12 – Intro to Information Security](https://csrc.nist.gov/publications/detail/sp/800-12/rev-1/final)
2. [CISA – Understanding CIA Triad](https://www.cisa.gov/news-events/news/cia-triad)
3. [ISO/IEC 27001 Information Security Standard](https://www.iso.org/isoiec-27001-information-security.html)

---

*Next: [02 · Threat Frameworks →](./02-threat-frameworks.md)*
