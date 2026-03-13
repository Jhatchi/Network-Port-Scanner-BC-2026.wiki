# 🛡️ Understanding CVSS Scores

This page explains the **Common Vulnerability Scoring System (CVSS)** used by the scanner to filter and prioritize discovered vulnerabilities.

---

## 🎯 What is CVSS?

The **Common Vulnerability Scoring System (CVSS)** is an open industry standard for assessing the severity of computer security vulnerabilities. It provides a numerical score from **0.0 to 10.0**, where higher scores indicate more severe vulnerabilities.

CVSS scores are maintained by the **National Institute of Standards and Technology (NIST)** through the **National Vulnerability Database (NVD)**.

---

## 📊 Severity Levels

| CVSS Score | Severity | Color in Reports |
|:----------:|----------|:----------------:|
| **9.0 – 10.0** | 🔴 **Critical** | Red |
| **7.0 – 8.9** | 🟠 **High** | Orange |
| **4.0 – 6.9** | 🟡 **Medium** | Yellow |
| **0.1 – 3.9** | 🟢 **Low** | Green |
| **0.0** | ⚪ **None** | — |

---

## 🔍 How the Scanner Uses CVSS

The vulnerability analyzer (`vuln_analyzer.py`) applies a **CVSS threshold of 7.0** to filter results:

- **CVSS >= 7.0** → Reported as **High** or **Critical** — these appear in scan reports
- **CVSS < 7.0** → Discarded — too many low-severity results would overwhelm the report

This threshold ensures that scan reports focus on **actionable vulnerabilities** that represent real security risks.

### Example Output

In an HTML report, CVE badges display the CVSS score:

```
CVE-2011-2523 (9.8)    ← Critical: vsftpd 2.3.4 backdoor
CVE-2007-4752 (7.5)    ← High: OpenSSH trust bypass
```

Hovering over a badge reveals the full vulnerability description in a tooltip.

---

## 📐 CVSS v3.1 Metrics

The CVSS v3.1 score is calculated from several metric groups:

### Base Metrics

| Metric | Description | Values |
|--------|-------------|--------|
| **Attack Vector (AV)** | How the vulnerability is exploited | Network, Adjacent, Local, Physical |
| **Attack Complexity (AC)** | Conditions beyond the attacker's control | Low, High |
| **Privileges Required (PR)** | Level of privileges needed | None, Low, High |
| **User Interaction (UI)** | Whether a user must participate | None, Required |
| **Scope (S)** | Whether the impact extends beyond the vulnerable component | Unchanged, Changed |

### Impact Metrics

| Metric | Description | Values |
|--------|-------------|--------|
| **Confidentiality (C)** | Impact on data confidentiality | None, Low, High |
| **Integrity (I)** | Impact on data integrity | None, Low, High |
| **Availability (A)** | Impact on system availability | None, Low, High |

### Why These Matter

A vulnerability with **AV:Network / AC:Low / PR:None / UI:None** (remotely exploitable, easy to exploit, no authentication needed, no user interaction) will score much higher than one requiring physical access and high complexity.

---

## 🔗 Common CVE Examples from Metasploitable 2

| CVE | CVSS | Service | Description |
|-----|:----:|---------|-------------|
| CVE-2011-2523 | 9.8 | vsFTPd 2.3.4 | Backdoor allowing remote shell access |
| CVE-2008-0122 | 10.0 | BIND 9.4.2 | Off-by-one error in inet_network |
| CVE-2009-0542 | 7.5 | ProFTPD 1.3.1 | SQL injection vulnerability |
| CVE-2007-4752 | 7.5 | OpenSSH 4.7 | Trust bypass via untrusted cookie |

---

## 📚 Resources

- **NIST NVD**: [nvd.nist.gov](https://nvd.nist.gov/)
- **CVSS v3.1 Calculator**: [nvd.nist.gov/vuln-metrics/cvss/v3-calculator](https://nvd.nist.gov/vuln-metrics/cvss/v3-calculator)
- **FIRST CVSS Specification**: [first.org/cvss/specification-document](https://www.first.org/cvss/specification-document)
