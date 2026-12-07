# 01 · Roles & Specializations

> **Module:** `07-career-and-industry/01-roles-and-specializations.md`
> **Series:** Career & Industry → Roles & Specializations

---

## The Cybersecurity Team Structure

Cybersecurity teams are broadly categorized into **Red** (offensive), **Blue** (defensive), and **Purple** (collaborative) functions.

```
┌─────────────────────────────────────────────────────────┐
│                  CYBERSECURITY OPERATIONS               │
│                                                         │
│   🔴 RED TEAM          🟣 PURPLE         🔵 BLUE TEAM   │
│   (Offensive)          (Collaboration)   (Defensive)    │
│                                                         │
│   Pentesters           Threat Sharing    SOC Analysts   │
│   Red Operators        Joint Exercises   Threat Hunters │
│   Exploit Dev          TTP Validation    DFIR           │
└─────────────────────────────────────────────────────────┘
```

---

## 🔴 Red Team (Offensive Security)

**Mission:** Simulate real-world adversary attacks to identify vulnerabilities, test detective controls, and improve the organization's security posture **before** malicious actors do.

| Role | Responsibilities |
|------|----------------|
| **Penetration Tester** | Conducts authorized security assessments against networks, apps, and systems |
| **Red Team Operator** | Simulates advanced persistent threats (APTs) with full attack chains |
| **Exploit Developer** | Creates novel exploits for known and zero-day vulnerabilities |
| **Social Engineering Specialist** | Phishing campaigns, vishing, pretexting to test human controls |
| **Physical Penetration Tester** | Tests physical security controls (tailgating, badge cloning) |
| **Web Application Pentester** | Focuses specifically on web/API attack surface |
| **Vulnerability Assessor** | Identifies and quantifies vulnerabilities without full exploitation |

### Red Team Tools

| Category | Tools |
|----------|-------|
| **Reconnaissance** | Nmap, Shodan, Maltego, theHarvester, sublist3r |
| **Exploitation Frameworks** | Metasploit, Cobalt Strike, Sliver |
| **Web Testing** | Burp Suite Pro, sqlmap, ffuf, Nikto |
| **Password Attacks** | Hashcat, John the Ripper, Hydra |
| **Post-Exploitation** | Mimikatz, Impacket, BloodHound |
| **Phishing** | GoPhish, Evilginx2 |

---

## 🔵 Blue Team (Defensive Security)

**Mission:** Monitor, detect, respond to, and prevent cyber threats. Protect the organization's assets and reduce the dwell time of attackers.

| Role | Responsibilities |
|------|----------------|
| **SOC Analyst (Tier 1)** | First responder; triage alerts, perform initial analysis |
| **SOC Analyst (Tier 2)** | Deep investigation, threat correlation, escalation |
| **SOC Analyst (Tier 3)** | Advanced threat hunting, root cause analysis, custom detection rules |
| **Threat Hunter** | Proactively searches for hidden threats not caught by automated tools |
| **Incident Responder (IR)** | Leads response to active security incidents (containment, eradication, recovery) |
| **Malware Analyst** | Reverse-engineers malicious software to understand TTPs and build detections |
| **DFIR Analyst** | Digital Forensics & Incident Response — preserves evidence, reconstructs timelines |
| **CTI Analyst** | Cyber Threat Intelligence — researches threat actors, produces intelligence reports |
| **Security Engineer** | Builds and maintains security tooling, SIEM rules, detection engineering |
| **Vulnerability Manager** | Tracks, prioritizes, and coordinates patching of known vulnerabilities |

### Blue Team Tools

| Category | Tools |
|----------|-------|
| **SIEM** | Splunk, Microsoft Sentinel, Elastic/ELK Stack, IBM QRadar |
| **EDR/XDR** | CrowdStrike Falcon, SentinelOne, Microsoft Defender for Endpoint |
| **IDS/IPS** | Snort, Suricata, Zeek (Bro) |
| **Threat Intelligence** | MISP, OpenCTI, VirusTotal, Shodan |
| **Forensics** | Autopsy, Volatility (memory), Wireshark, FTK |
| **SOAR** | Splunk SOAR (Phantom), Palo Alto XSOAR |

---

## SOC Structure

```
                     CISO / Security Director
                             │
                    Security Operations Center
                             │
              ┌──────────────┼──────────────┐
              │              │              │
           Tier 1          Tier 2         Tier 3
         (Alert Triage)  (Investigation) (Threat Hunt)
              │              │              │
         Escalate ──────►   DFIR    ───► Research
```

### SOC Triage Process

1. **Alert fires** in SIEM (e.g., multiple failed logins)
2. **Tier 1** triages: False positive? True positive? Priority?
3. If significant → **escalate to Tier 2** for deep investigation
4. Confirmed incident → **Incident Response** engaged
5. Post-incident → **Lessons Learned** report, detection rule improvement

---

## Penetration Testing Lifecycle (PTES)

| Phase | Activities | Tools |
|-------|-----------|-------|
| **1. Pre-Engagement** | Scope, Rules of Engagement, NDA, legal auth | Contracts, scoping questionnaire |
| **2. Reconnaissance** | OSINT, WHOIS, DNS, social media, Shodan | theHarvester, Maltego, Shodan |
| **3. Scanning / Enumeration** | Port scan, service detection, web crawling | Nmap, Nikto, Gobuster, Nuclei |
| **4. Exploitation** | Gain foothold via vulnerability | Metasploit, Burp Suite, sqlmap |
| **5. Post-Exploitation** | Privilege escalation, lateral movement, data access | Mimikatz, BloodHound, Impacket |
| **6. Maintaining Access** | Persistence, backdoors, C2 setup | Metasploit Meterpreter, Cobalt Strike |
| **7. Covering Tracks** | Log deletion/modification, artefact cleanup | Timestomping, log wiping |
| **8. Reporting** | Executive + Technical report, remediation roadmap | Written report, screenshots, PoC |

---

## Types of Penetration Tests

| Type | Tester Knowledge | Simulates |
|------|----------------|-----------|
| **Black Box** | Zero knowledge (like an external attacker) | External threat actor |
| **Grey Box** | Partial knowledge (e.g., non-admin user account) | Insider threat or compromised user |
| **White Box** | Full access (code, architecture, credentials) | Thorough security audit |

---

## Key Certifications by Role

| Certification | Role | Level |
|--------------|------|-------|
| **CompTIA Security+** | All security roles | Entry |
| **CompTIA Network+** | SOC, Security Ops | Entry |
| **CEH (EC-Council)** | Ethical Hacking | Intermediate |
| **PJPT (TCM Security)** | Practical Pentest | Beginner-Intermediate |
| **eJPT (eLearnSecurity)** | Pentest | Beginner |
| **OSCP (Offensive Security)** | Penetration Tester | Advanced |
| **CRTO (Zero-Point)** | Red Team Operator | Advanced |
| **CISSP (ISC²)** | Security Management | Expert |
| **CISM (ISACA)** | Security Management | Expert |
| **GREM (SANS)** | Malware Analysis | Advanced |

---

## 🔗 External References

1. [NIST NICE Cybersecurity Workforce Framework](https://www.nist.gov/system/files/documents/2021/09/27/NICE_Framework_-_September_2021.pdf)
2. [Paul Jerimy – Security Certification Roadmap](https://pauljerimy.com/security-certification-roadmap/)
3. [TryHackMe – Learning Paths](https://tryhackme.com/paths)

---

*Next: [02 · Salary & Demand →](./02-salary-and-demand.md)*
