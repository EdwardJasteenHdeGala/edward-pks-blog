# 03 · Cloud Deployment Models

> **Module:** `05-cloud-and-virtualization/03-deployment-models.md`
> **Series:** Cloud & Virtualization → Deployment Models

---

## Overview

Cloud deployment models define **who owns, manages, and accesses** the cloud infrastructure. Choosing the right model depends on data sensitivity, regulatory requirements, cost, and control requirements.

---

## The Four Cloud Deployment Models

### 1. Public Cloud

Cloud resources (compute, storage, networking) are **owned and operated by a third-party cloud provider** and made available to the general public over the internet.

```
Organization A ──┐
Organization B ──┼──► Cloud Provider Infrastructure (AWS / Azure / GCP)
Organization C ──┘       (Shared physical hardware — logically isolated)
```

| Attribute | Description |
|-----------|-------------|
| **Ownership** | Cloud provider (AWS, Azure, GCP) |
| **Cost** | Pay-as-you-go; low CapEx |
| **Scalability** | Nearly unlimited, on-demand |
| **Security Control** | Shared responsibility model |
| **Examples** | AWS EC2, Azure VMs, Google App Engine |

**Best For:** Startups, SaaS products, non-regulated workloads, development/testing environments.

**Security Concern:** Multi-tenancy — logical isolation between customers relies on hypervisor and software controls.

---

### 2. Private Cloud

A cloud environment **exclusively dedicated to a single organization**, either hosted on-premises or by a third-party provider but isolated from all other customers.

```
Organization ──► Dedicated Infrastructure
                (On-Premises OR Hosted privately)
```

| Attribute | Description |
|-----------|-------------|
| **Ownership** | Organization itself (or managed provider) |
| **Cost** | High CapEx; lower long-term for stable workloads |
| **Scalability** | Limited by owned hardware |
| **Security Control** | Full control |
| **Examples** | AWS GovCloud, Microsoft Azure Government, on-premise OpenStack |

**Best For:** Government agencies, financial institutions, healthcare (HIPAA), military, enterprises with strict data sovereignty requirements.

---

### 3. Hybrid Cloud

Combines **private and public cloud** infrastructure, with data and applications able to move between them based on governance rules.

```
                         Secure Private Link / VPN
Organization ◄──────────────────────────────────────► Public Cloud
(Private Cloud)                                       (AWS / Azure)

e.g. Sensitive Data → Private | Burst Traffic → Public
```

| Attribute | Description |
|-----------|-------------|
| **Ownership** | Split — organization owns private portion |
| **Flexibility** | High — use public for bursting/dev, private for sensitive data |
| **Complexity** | Higher operational complexity |
| **Examples** | Azure Arc, AWS Outposts, VMware Cloud on AWS |

**Governance Rule Example:** Customer PII always stays in the private cloud; analytics workloads use public cloud burst capacity.

---

### 4. Community Cloud

Infrastructure shared among **multiple organizations with common interests** (e.g., same industry, regulatory requirements, or mission).

| Attribute | Description |
|-----------|-------------|
| **Ownership** | Shared among community members or a third party |
| **Cost** | Shared costs among participants |
| **Access** | Restricted to community members |
| **Examples** | Government community clouds (FedRAMP), healthcare clouds (HIPAA-shared), university research networks |

**Best For:** Sector-specific compliance requirements where organizations share similar security/regulatory needs.

---

## Comparison Summary

| Feature | Public | Private | Hybrid | Community |
|---------|--------|---------|--------|-----------|
| **Cost** | Low (OPEX) | High (CAPEX) | Mixed | Shared |
| **Scalability** | High | Limited | High | Moderate |
| **Control** | Low | Full | Partial | Shared |
| **Security** | Provider-managed | Organization-managed | Mixed | Shared |
| **Compliance** | Challenging | Easier | Manageable | Purpose-built |
| **Multi-tenancy** | Yes | No | Partial | Yes (controlled) |

---

## Cloud Service Models

In addition to deployment models, cloud services are delivered across three service layers:

```
                    ┌──────────────────┐
                    │     SaaS         │  (Software as a Service)
                    │  Gmail, Salesforce│  User manages: Nothing (just uses app)
                    ├──────────────────┤
                    │     PaaS         │  (Platform as a Service)
                    │  Heroku, App Eng │  User manages: Code & Data
                    ├──────────────────┤
                    │     IaaS         │  (Infrastructure as a Service)
                    │  AWS EC2, Azure  │  User manages: OS, Apps, Data
                    ├──────────────────┤
                    │  Physical Infra  │  Provider manages: Hardware, DC
                    └──────────────────┘
```

---

## Shared Responsibility Model

A critical concept: security responsibilities are **split between the cloud provider and the customer**.

| Responsibility | IaaS | PaaS | SaaS |
|----------------|------|------|------|
| Physical security | Provider | Provider | Provider |
| Hypervisor | Provider | Provider | Provider |
| OS | **Customer** | Provider | Provider |
| Application | **Customer** | **Customer** | Provider |
| Data | **Customer** | **Customer** | **Customer** |
| IAM / Access | **Customer** | **Customer** | **Customer** |

> **"The cloud is secure, but your configuration might not be."**

Most cloud breaches are due to **customer-side misconfigurations**, not provider-side failures.

---

## 🔗 External References

1. [NIST SP 800-145 – Cloud Computing Definition](https://csrc.nist.gov/publications/detail/sp/800-145/final)
2. [AWS Shared Responsibility Model](https://aws.amazon.com/compliance/shared-responsibility-model/)
3. [CISA Cloud Security Best Practices](https://www.cisa.gov/cloud-security)

---

*← [02 · Cloud Storage](./02-cloud-storage.md) | Next: [04 · CASB →](./04-casb.md)*
