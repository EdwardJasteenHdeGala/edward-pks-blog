# 04 · Cloud Access Security Broker (CASB)

> **Module:** `05-cloud-and-virtualization/04-casb.md`
> **Series:** Cloud & Virtualization → CASB

---

## What Is a CASB?

A **Cloud Access Security Broker (CASB)** is a security policy enforcement point — deployed between cloud service consumers and cloud service providers — that **enforces enterprise security policies** as cloud-based resources are accessed.

```
Users / Devices
      │
      ▼
┌─────────────┐      ┌─────────────────────────────────────┐
│    CASB     │ ◄──► │  Policy Engine                       │
│  (Enforcer) │      │  (Visibility · Compliance · DLP · TS)│
└─────────────┘      └─────────────────────────────────────┘
      │
      ▼
Cloud Services (M365, Salesforce, AWS, Dropbox, etc.)
```

---

## The Four Pillars of CASB

Gartner defined four core capabilities for CASB solutions:

### 1. Visibility

- **Discover Shadow IT** — identify all cloud services employees are using, even unapproved ones
- Map data flows: who is accessing what, from where, and when
- Application risk scoring (approved vs. risky apps)

### 2. Data Security (DLP)

- **Data Loss Prevention (DLP)** — detect and prevent sensitive data (PII, PHI, financial data) from being uploaded to unauthorized cloud services
- Apply data classification policies in real-time
- Block, encrypt, or quarantine policy-violating content

### 3. Threat Protection

- Detect compromised accounts (impossible travel, anomalous behaviour)
- Identify malware uploaded to cloud storage
- Integration with SIEM/SOAR for automated response
- User and Entity Behaviour Analytics (UEBA)

### 4. Compliance

- Enforce regulatory requirements (GDPR, HIPAA, PCI-DSS) across cloud usage
- Generate audit reports demonstrating compliance
- Encrypt cloud data to maintain data sovereignty

---

## CASB Deployment Modes

### 1. API Mode (Out-of-Band)

- Connects directly to cloud services via **API integration**
- Inspects data at rest in cloud apps
- No traffic redirection required
- **Limitation:** Cannot inspect real-time traffic (reactive, not preventive for live sessions)

### 2. Proxy Mode (Inline / Forward Proxy)

- All traffic is routed **through the CASB proxy**
- Real-time traffic inspection and policy enforcement
- Can be: **Forward Proxy** (client-side) or **Reverse Proxy** (cloud-side)
- **Limitation:** Requires device configuration or PAC files

### 3. Log-Based Mode

- Analyses cloud provider logs (e.g., Office 365 audit logs, AWS CloudTrail)
- Passive — no traffic interception
- Useful for visibility and compliance auditing

---

## CASB Benefits

| Benefit | Description |
|---------|-------------|
| **Single Sign-On (SSO)** | Centralised identity verification across cloud services |
| **Access Control** | Enforce who can use which cloud apps, from what devices/locations |
| **Malware Scanning** | Scan files uploaded to/downloaded from cloud storage |
| **User Activity Monitoring** | Track behaviour across all sanctioned cloud services |
| **Data Theft Reduction** | Prevent exfiltration of sensitive corporate data |
| **Policy Consistency** | Apply uniform security policies across all cloud services |
| **Shadow IT Discovery** | Identify and risk-score unauthorized cloud app usage |

---

## Leading CASB Vendors

| Vendor | Solution |
|--------|---------|
| **Skyhigh Security** (McAfee spin-off) | Skyhigh Cloud Security Platform |
| **Forcepoint** | Forcepoint ONE CASB |
| **Microsoft** | Microsoft Defender for Cloud Apps (formerly MCAS) |
| **Palo Alto** | Prisma Access (CASB integrated) |
| **Netskope** | Netskope Security Cloud |
| **Zscaler** | Zscaler Internet Access (ZIA) with CASB |
| **Cisco** | Cisco Umbrella with CASB capabilities |

---

## CASB in Zero Trust Architecture

CASB is a critical component of **Zero Trust Network Access (ZTNA)**:

```
Zero Trust Principles
       │
       ├── Identity Verification (IAM/MFA)
       ├── Device Trust (EDR/MDM)
       ├── Least Privilege Access
       ├── Microsegmentation
       └── CASB ← Cloud service access control + visibility
```

---

## CASB vs. SASE

| Feature | CASB | SASE |
|---------|------|------|
| **Scope** | Cloud app security specifically | Network + cloud (WAN + security) |
| **Components** | DLP, UEBA, shadow IT | SD-WAN + CASB + SWG + ZTNA + FWaaS |
| **Use Case** | Cloud data governance | Complete network-as-a-service with security |
| **Vendors** | Netskope, Skyhigh | Zscaler, Palo Alto Prisma, Cato Networks |

---

## 🔗 External References

1. [Gartner – CASB Market Definition](https://www.gartner.com/en/information-technology/glossary/cloud-access-security-brokers-casbs)
2. [CISA – CASB Deployment Guide](https://www.cisa.gov/resources-tools/resources/cloud-security-technical-reference-architecture)
3. [Netskope CASB Overview](https://www.netskope.com/products/casb)

---

*← [03 · Deployment Models](./03-deployment-models.md) | Next Module: [Tools & Labs →](../06-tools-and-labs/01-burp-suite-intro.md)*
