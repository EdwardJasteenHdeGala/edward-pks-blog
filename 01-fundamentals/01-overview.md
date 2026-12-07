# 01 · Introduction to Cybersecurity

> **Module:** `01-fundamentals/01-overview.md`
> **Series:** Fundamentals → Overview

---

## What Is Cybersecurity?

**Cybersecurity** is the practice of protecting systems, networks, programs, and data from digital attacks, unauthorized access, damage, or theft. It encompasses a wide range of disciplines—from network defence and application security to cryptography, incident response, and policy.

The overarching goals of cybersecurity are defined by the **CIA Triad**:

| Pillar | Goal |
|--------|------|
| **Confidentiality** | Ensure information is accessible only to those authorized |
| **Integrity** | Safeguard accuracy and completeness of data |
| **Availability** | Ensure authorized users can reliably access resources |

> See [`02-security-models-frameworks/01-cia-triad.md`](../02-security-models-frameworks/01-cia-triad.md) for a full breakdown.

---

## Why Cybersecurity Matters

- **Data Breaches:** Expose PII, financial records, and intellectual property
- **Financial Loss:** Average cost of a breach exceeded **$4.88 million USD** (IBM, 2024)
- **National Security:** Critical infrastructure attacks (power grids, water systems, healthcare)
- **Reputation Damage:** Erodes public trust in organizations and institutions
- **Regulatory Penalties:** GDPR, HIPAA, PCI-DSS non-compliance fines

---

## Key Definitions

| Term | Definition |
|------|-----------|
| **Threat** | Any potential event or actor that could exploit a vulnerability |
| **Vulnerability** | A weakness in a system, software, or process |
| **Exploit** | Code or technique that takes advantage of a vulnerability |
| **Risk** | Threat × Vulnerability × Impact |
| **Attack Surface** | Total sum of entry points an attacker could exploit |
| **Defense-in-Depth** | Layered security controls to slow or stop attackers |
| **Least Privilege** | Grant only the minimum permissions needed to perform a task |
| **Zero Trust** | "Never trust, always verify" — no implicit trust, even inside the network |

---

## The Cybersecurity Ecosystem

```
┌──────────────────────────────────────────────────────────┐
│                    CYBERSECURITY DOMAINS                 │
│                                                          │
│  Network Security     Application Security   Endpoint   │
│  Cloud Security       Cryptography           IAM        │
│  Incident Response    Threat Intelligence    GRC        │
│  Red Teaming          Blue Teaming           DFIR       │
└──────────────────────────────────────────────────────────┘
```

---

## Foundational Learning Pillars

| Pillar | Why It Matters |
|--------|---------------|
| **Operating Systems** | Understanding Windows Internals, Linux commands, and OS hardening is foundational to both attack and defence |
| **Networking** | All attacks traverse a network; TCP/IP, DNS, HTTP, and packet analysis are core skills |
| **Programming** | Automating tasks, reading exploit code, and writing tools requires Python, Bash, and scripting literacy |
| **Security Frameworks** | NIST, CIS, MITRE ATT&CK provide structured, industry-accepted methodologies |

---

## Attack vs. Defence Mentality

| Red Team (Offensive) | Blue Team (Defensive) |
|---------------------|-----------------------|
| Find vulnerabilities before attackers do | Detect and respond to attacks |
| Simulate real-world adversary TTPs | Implement controls and monitoring |
| Penetration testing, exploit development | SOC analysis, threat hunting, DFIR |

> Full breakdown: [`07-career-and-industry/01-roles-and-specializations.md`](../07-career-and-industry/01-roles-and-specializations.md)

---

## 🔗 External References

1. [NIST Cybersecurity Framework (CSF)](https://www.nist.gov/cyberframework)
2. [CISA – What Is Cybersecurity?](https://www.cisa.gov/topics/cybersecurity-best-practices)
3. [IBM Cost of a Data Breach Report 2024](https://www.ibm.com/reports/data-breach)

---

*Next: [02 · Operating Systems →](./02-operating-systems.md)*
