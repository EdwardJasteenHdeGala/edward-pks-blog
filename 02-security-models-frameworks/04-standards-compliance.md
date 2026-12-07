# 04 · Standards & Compliance

> **Module:** `02-security-models-frameworks/04-standards-compliance.md`
> **Series:** Security Models & Frameworks → Standards & Compliance

---

## Why Compliance Matters

Security standards and compliance frameworks provide:
- **Structured baselines** for implementing controls
- **Legal/regulatory obligation** to protect data (GDPR, HIPAA)
- **Audit evidence** demonstrating due diligence
- **Reduced liability** in the event of a breach

---

## NIST Cybersecurity Framework (CSF)

Developed by the **National Institute of Standards and Technology**, the NIST CSF is the most widely adopted cybersecurity framework, especially in US critical infrastructure and federal agencies.

### Core Functions (CSF 2.0)

```
┌────────┐  ┌──────────┐  ┌────────┐  ┌──────────┐  ┌─────────┐  ┌──────────┐
│ GOVERN │→ │ IDENTIFY │→ │PROTECT │→ │ DETECT   │→ │ RESPOND │→ │ RECOVER  │
└────────┘  └──────────┘  └────────┘  └──────────┘  └─────────┘  └──────────┘
```

| Function | Description |
|----------|-------------|
| **Govern** | Establish cybersecurity risk strategy, policy, and oversight |
| **Identify** | Asset management, risk assessment, supply chain risk |
| **Protect** | Access control, awareness, data security, protective tech |
| **Detect** | Anomaly detection, continuous monitoring |
| **Respond** | Incident response planning, analysis, communication |
| **Recover** | Recovery planning, improvements, communications |

---

## CIS Benchmarks

The **Center for Internet Security (CIS) Benchmarks** provide prescriptive, consensus-based hardening guides for operating systems, cloud platforms, network devices, and applications.

### CIS Controls v8 — Top Critical Controls

| Control | Description |
|---------|-------------|
| **01** | Inventory & Control of Enterprise Assets |
| **02** | Inventory & Control of Software Assets |
| **03** | Data Protection |
| **04** | Secure Configuration of Enterprise Assets |
| **05** | Account Management |
| **06** | Access Control Management |
| **07** | Continuous Vulnerability Management |
| **08** | Audit Log Management |
| **09** | Email & Web Browser Protections |
| **10** | Malware Defenses |

### Implementation Groups

| IG | Target |
|----|--------|
| **IG1** | Basic cyber hygiene for small organizations with limited IT resources |
| **IG2** | Organizations with moderate IT resources and some sensitive data |
| **IG3** | Large enterprises with mature security teams and high-value assets |

---

## ISO/IEC 27001 & 27002

**ISO/IEC 27001** is an international standard for establishing, implementing, maintaining, and improving an **Information Security Management System (ISMS)**.

| Component | Description |
|-----------|-------------|
| **ISMS** | Systematic approach to managing sensitive company information |
| **Risk Assessment** | Mandatory identification and treatment of risks |
| **Statement of Applicability (SoA)** | Documents which Annex A controls are applicable and implemented |
| **Annex A Controls** | 93 controls across 4 themes (Organizational, People, Physical, Technological) |
| **Certification** | Audited by accredited third-party certifying bodies |

---

## GDPR (General Data Protection Regulation)

Applies to any organization processing EU residents' personal data.

| Principle | Requirement |
|-----------|-------------|
| **Lawfulness** | Processing must have a legal basis |
| **Data Minimization** | Collect only what is necessary |
| **Accuracy** | Keep data accurate and up-to-date |
| **Storage Limitation** | Delete data when no longer needed |
| **Integrity & Confidentiality** | Protect with appropriate security |
| **Accountability** | Demonstrate compliance |

- **Breach Notification:** Must notify supervisory authority within **72 hours**
- **Right to Erasure:** Users can request deletion of their data
- **Fines:** Up to **€20 million** or **4% of global annual turnover**

---

## PCI-DSS (Payment Card Industry Data Security Standard)

Required for any organization that stores, processes, or transmits cardholder data.

### 12 Core Requirements

1. Install and maintain a firewall
2. Do not use vendor-supplied defaults for passwords
3. Protect stored cardholder data (encryption)
4. Encrypt transmission of cardholder data across open networks
5. Use and regularly update anti-virus software
6. Develop and maintain secure systems and applications
7. Restrict access to cardholder data by business need-to-know
8. Assign unique IDs to each person with computer access
9. Restrict physical access to cardholder data
10. Track and monitor all access to network resources
11. Regularly test security systems (pen testing, vulnerability scanning)
12. Maintain an information security policy

---

## HIPAA (Health Insurance Portability and Accountability Act)

Protects **Protected Health Information (PHI)** in the United States.

| Rule | Focus |
|------|-------|
| **Privacy Rule** | Standards for PHI use and disclosure |
| **Security Rule** | Administrative, physical, and technical safeguards for ePHI |
| **Breach Notification Rule** | Notifying affected individuals within 60 days |

---

## 🔗 External References

1. [NIST CSF 2.0 Official Documentation](https://www.nist.gov/cyberframework)
2. [CIS Controls & Benchmarks](https://www.cisecurity.org/controls)
3. [ISO/IEC 27001 Overview](https://www.iso.org/isoiec-27001-information-security.html)

---

*← [03 · Risk Management](./03-risk-management.md) | Next Module: [Web Application Security →](../03-web-application-security/01-introduction.md)*
