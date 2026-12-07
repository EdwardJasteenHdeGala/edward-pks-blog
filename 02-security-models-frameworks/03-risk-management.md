# 03 · Risk Management

> **Module:** `02-security-models-frameworks/03-risk-management.md`
> **Series:** Security Models & Frameworks → Risk Management

---

## The Risk Equation

$$\text{Risk} = \text{Threat} \times \text{Vulnerability} \times \text{Impact}$$

| Variable | Definition |
|----------|-----------|
| **Threat** | Any potential event or actor that could exploit a vulnerability (e.g., a ransomware group, phishing campaign, insider) |
| **Vulnerability** | A weakness in a system, process, or configuration (e.g., unpatched software, weak password) |
| **Impact** | The severity of harm if the vulnerability is exploited (financial, reputational, operational, legal) |

> **Key insight:** Risk can be reduced by lowering any one of the three variables — eliminating a vulnerability, mitigating a threat, or reducing impact through backup and recovery.

---

## Asset Identification & Classification

Before managing risk, you must know what you're protecting.

### Asset Types

| Category | Examples |
|----------|---------|
| **Data** | Customer PII, financial records, intellectual property |
| **Systems** | Servers, workstations, databases, cloud instances |
| **Applications** | Web apps, APIs, internal tools |
| **Physical** | Data centres, hardware, removable media |
| **People** | Employees, contractors (insider threat vector) |

### Data Classification Tiers

| Tier | Description | Example |
|------|-------------|---------|
| **Public** | No restrictions | Marketing materials |
| **Internal** | For employees only | Company policies |
| **Confidential** | Restricted access | Client contracts, source code |
| **Restricted / Secret** | Highest sensitivity | PII, financial data, health records |

---

## Risk Assessment Process

```
1. Identify Assets          ← What do we need to protect?
2. Identify Threats         ← Who/what might attack us?
3. Identify Vulnerabilities ← Where are we weak?
4. Calculate Risk           ← Threat × Vulnerability × Impact
5. Select Controls          ← How do we reduce risk?
6. Monitor & Review         ← Is it working? Are things changing?
```

---

## Risk Treatment Options

| Option | Description | When to Use |
|--------|-------------|-------------|
| **Mitigate** | Implement controls to reduce risk | Risk is high and controls are cost-effective |
| **Accept** | Acknowledge and tolerate the risk | Risk is low and cost of mitigation exceeds benefit |
| **Transfer** | Shift risk to a third party (e.g., insurance) | Residual risk remains after mitigation |
| **Avoid** | Eliminate the activity causing the risk | Risk cannot be adequately reduced |

---

## Qualitative vs. Quantitative Risk Assessment

### Qualitative

Uses descriptive ratings (High / Medium / Low):

| Likelihood ↓ \ Impact → | Low | Medium | High |
|-------------------------|-----|--------|------|
| **High** | Medium | High | Critical |
| **Medium** | Low | Medium | High |
| **Low** | Low | Low | Medium |

### Quantitative

Uses financial figures for precise calculation:

| Term | Formula |
|------|---------|
| **Asset Value (AV)** | Dollar value of the asset |
| **Exposure Factor (EF)** | % of asset lost if threat occurs (0.0–1.0) |
| **Single Loss Expectancy (SLE)** | AV × EF |
| **Annual Rate of Occurrence (ARO)** | How many times per year the threat is expected |
| **Annual Loss Expectancy (ALE)** | SLE × ARO |

**Example:**
- Web server value: $500,000
- SQL injection compromise probability destroys 30% of data (EF = 0.30)
- SLE = $500,000 × 0.30 = **$150,000**
- Expected frequency: 0.5 times/year (ARO = 0.5)
- ALE = $150,000 × 0.5 = **$75,000/year**

---

## Common Vulnerability Scoring — CVSS

**CVSS (Common Vulnerability Scoring System)** provides a standardized 0–10 score for vulnerabilities.

| Score | Severity |
|-------|---------|
| 0.0 | None |
| 0.1 – 3.9 | Low |
| 4.0 – 6.9 | Medium |
| 7.0 – 8.9 | High |
| 9.0 – 10.0 | Critical |

CVSS considers: **Attack Vector, Complexity, Privileges Required, User Interaction, Scope, Confidentiality/Integrity/Availability Impact**

---

## 🔗 External References

1. [NIST SP 800-30 – Risk Assessment Guide](https://csrc.nist.gov/publications/detail/sp/800-30/rev-1/final)
2. [CVSS Calculator (NVD)](https://nvd.nist.gov/vuln-metrics/cvss)
3. [FAIR Risk Model](https://www.fairinstitute.org/)

---

*← [02 · Threat Frameworks](./02-threat-frameworks.md) | Next: [04 · Standards & Compliance →](./04-standards-compliance.md)*
