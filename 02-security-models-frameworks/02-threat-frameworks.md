# 02 · Threat Frameworks

> **Module:** `02-security-models-frameworks/02-threat-frameworks.md`
> **Series:** Security Models & Frameworks → Threat Frameworks

---

## Overview

Threat frameworks provide structured models for understanding adversary behaviour, organizing intelligence, and planning both offensive operations and defensive responses.

---

## MITRE ATT&CK Framework

**MITRE ATT&CK** (Adversarial Tactics, Techniques & Common Knowledge) is a globally accessible, living knowledge base of real-world adversary tactics and techniques based on actual threat intelligence.

> Website: [https://attack.mitre.org](https://attack.mitre.org)

### Structure

| Concept | Description |
|---------|-------------|
| **Tactics** | The *why* — adversary's goal at each stage (e.g., Persistence, Lateral Movement) |
| **Techniques** | The *how* — specific method used to achieve the tactic (e.g., T1059 – Command-Line Interface) |
| **Sub-techniques** | More granular variants of techniques |
| **Procedures** | Specific real-world implementation by a threat actor |
| **Mitigations** | Recommended controls to counter each technique |
| **Detections** | How to detect the technique through logging/monitoring |

### Enterprise ATT&CK Tactics (14 Stages)

```
Reconnaissance → Resource Development → Initial Access → Execution →
Persistence → Privilege Escalation → Defense Evasion → Credential Access →
Discovery → Lateral Movement → Collection → Command & Control →
Exfiltration → Impact
```

### Example Technique Mapping

| Tactic | Technique ID | Technique |
|--------|-------------|-----------|
| Initial Access | T1190 | Exploit Public-Facing Application |
| Execution | T1059.001 | PowerShell |
| Persistence | T1547.001 | Registry Run Keys |
| Credential Access | T1003.001 | LSASS Memory Dump (mimikatz) |
| Lateral Movement | T1021.001 | Remote Desktop Protocol (RDP) |
| Exfiltration | T1041 | Exfiltration Over C2 Channel |

---

## Cyber Kill Chain

Developed by **Lockheed Martin**, the Cyber Kill Chain models an attack as a sequence of 7 phases. Defenders can break the chain at any point to disrupt an attack.

![Lockheed Martin Cyber Kill Chain](../assets/images/frameworks/cyber-kill-chain.png)

```
┌─────────────────────────────────────────────────────────────────────┐
│                     CYBER KILL CHAIN                                │
│                                                                     │
│  1. RECONNAISSANCE    →  Target research (OSINT, shodan, DNS)       │
│  2. WEAPONIZATION     →  Exploit + payload creation (RAT, backdoor) │
│  3. DELIVERY          →  Phishing, drive-by download, USB drop      │
│  4. EXPLOITATION      →  Trigger vulnerability, gain code exec      │
│  5. INSTALLATION      →  Malware persistence (registry, cron)       │
│  6. COMMAND & CONTROL →  C2 channel established (HTTP, DNS, etc.)   │
│  7. ACTIONS ON OBJECT →  Data theft, encryption, destruction        │
└─────────────────────────────────────────────────────────────────────┘
```

### Defensive Mapping

| Kill Chain Phase | Defence |
|-----------------|---------|
| Reconnaissance | Minimize public attack surface, honeypots |
| Weaponization | Patch vulnerabilities, threat intelligence |
| Delivery | Email filtering, web proxy, user awareness training |
| Exploitation | ASLR, DEP, sandboxing, WAF |
| Installation | EDR, application whitelisting, FIM |
| C2 | DNS sinkholing, egress filtering, IDS/IPS |
| Actions | Data Loss Prevention (DLP), network segmentation |

---

## Penetration Testing Execution Standard (PTES)

The **PTES** defines the full lifecycle of an authorized penetration test.

```
┌──────────────────────────────────────────────────────────────┐
│                    PTES LIFECYCLE                            │
│                                                              │
│  1. Pre-Engagement        → Scope, rules of engagement, NDA  │
│  2. Intelligence Gathering → Passive recon (OSINT, WHOIS)    │
│  3. Threat Modelling      → Identify high-value targets       │
│  4. Vulnerability Analysis → Scanning, enumeration           │
│  5. Exploitation          → Gaining access / foothold         │
│  6. Post-Exploitation     → Persistence, pivoting, loot      │
│  7. Reporting             → Written findings + remediation   │
└──────────────────────────────────────────────────────────────┘
```

### Reconnaissance Techniques

| Type | Method | Tool |
|------|--------|------|
| **Passive** | WHOIS lookup | `whois domain.com` |
| **Passive** | DNS enumeration | `sublist3r`, `amass` |
| **Passive** | Google Dorking | `site:target.com filetype:pdf` |
| **Passive** | Shodan search | `shodan.io` |
| **Active** | Port scanning | `nmap -sV -sC -p- target` |
| **Active** | Service enumeration | `nikto`, `dirbuster`, `gobuster` |

---

## Diamond Model of Intrusion Analysis

A complementary framework for analysing intrusions by mapping relationships between four core features:

```
         Adversary
        /          \
  Capability   Infrastructure
        \          /
          Victim
```

| Feature | Description |
|---------|-------------|
| **Adversary** | Threat actor or group behind the intrusion |
| **Capability** | Tools, malware, and TTPs used |
| **Infrastructure** | IPs, domains, C2 servers leveraged |
| **Victim** | Target system, person, or organization |

---

## 🔗 External References

1. [MITRE ATT&CK Enterprise Matrix](https://attack.mitre.org/matrices/enterprise/)
2. [Lockheed Martin – Cyber Kill Chain](https://www.lockheedmartin.com/en-us/capabilities/cyber/cyber-kill-chain.html)
3. [PTES Technical Guidelines](http://www.pentest-standard.org/index.php/Main_Page)

---

*← [01 · CIA Triad](./01-cia-triad.md) | Next: [03 · Risk Management →](./03-risk-management.md)*
