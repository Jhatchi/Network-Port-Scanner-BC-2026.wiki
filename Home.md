# 🛡️ Welcome to the Automated Vulnerability Scanner Wiki

Welcome to the official documentation for the **Automated Vulnerability Scanner** project. This tool is a Python-based command-line utility designed for educational security auditing, specifically optimized to identify critical vulnerabilities on targets like **Metasploitable 2**.

---

## 🎯 Project Overview

This scanner bridges the gap between network reconnaissance and threat intelligence. It does not just blindly map open ports; it intelligently extracts service banners and cross-references them in real-time with the **National Vulnerability Database (NIST NVD)** to provide actionable security insights.

### ✨ Key Features
* **Stealth Network Scanning:** Utilizes `scapy` for rapid TCP SYN scanning.
* **Intelligent Banner Grabbing:** Extracts and normalizes software versions from raw socket connections.
* **Real-time Threat Intelligence:** Queries the NIST NVD API v2.0 to fetch documented Common Vulnerabilities and Exposures (CVEs).
* **Smart Throttling:** Built-in rate limiting to prevent API bans and ensure reliable scanning.
* **Severity Filtering:** Automatically filters out "noise" to focus strictly on High and Critical vulnerabilities (CVSS >= 7.0).
* **Exportable Reporting:** Generates visually distinct HTML reports or color-coded terminal outputs.

---

## 🚀 Where should I start?

If you are new to the project, we recommend following this path:

1. **[Quick Start Guide](Quick-Start-Guide):** Get the project cloned, set up your virtual environment, and run your first scan.
2. **[System Architecture](System-Architecture):** Understand how the data flows from the CLI to the external APIs.
---

## ⚠️ Disclaimer

**Educational Purposes Only.** This tool was developed for academic study and authorized penetration testing within closed, legally owned environments (e.g., local virtual machines). Do not use this software against systems, networks, or applications without explicit written permission from the owner.