# 🛡️ Welcome to the Network Port Scanner Wiki

Welcome to the official documentation for the **Network Port Scanner**, a comprehensive Python-based network reconnaissance tool built for security professionals, penetration testers, and cybersecurity students. This wiki covers everything from quick installation to deep dives into each module's internals.

---

## 🎯 Project Overview

The Network Port Scanner is a full-featured TCP port scanning suite written in Python. It combines a powerful scanning engine with an intuitive interactive CLI, automated vulnerability analysis, and multi-format reporting: all in a cross-platform package that runs on **Linux**, **macOS**, and **Windows**.

The tool supports two scanning modes: a standard **TCP connect scan** that works without special privileges, and a raw-packet **SYN scan** (half-open scan) that requires `scapy` and root/administrator privileges for stealthier reconnaissance.

Built as a **4-day team project** at [BeCode Brussels](https://becode.org) by **Johan-Emmanuel Hatchi**, **Mike**, and **Gaëtan**. See the [README team section](https://github.com/Jhatchi/Network-Port-Scanner-BC-2026#team-and-contributions) for a detailed contribution breakdown.

### ✨ Key Features

* **Dual Scan Modes:** TCP connect scan (default, no privileges required) and SYN scan (raw packets via scapy, requires sudo/admin). The scan mode is automatically selected based on available privileges, or can be explicitly chosen in the interactive CLI.
* **Smart Scan Profiles:** Includes a 26-port quick scan profile targeting the most commonly exploited services (21, 22, 23, 25, 53, 80, 111, 139, 443, 445, 512-514, 1099, 1524, 2049, 2121, 3306, 3389, 5432, 5900, 6000, 6667, 8009, 8080, 8180), plus standard (1-1024), full (1-65535), and custom port selections.
* **Host Discovery:** ARP-based discovery (via scapy) and ICMP ping sweep for mapping live hosts on a network, with cross-platform ping adaptation (Linux, macOS, Windows).
* **Banner Grabbing & Service Version Detection:** Passive banner reception for services that announce themselves (SSH, FTP, SMTP), followed by protocol-specific probes for HTTP, SMTP, MySQL, DNS, VNC, Redis, IRC, PostgreSQL, and more.
* **OS Detection:** TTL-based fingerprinting of remote operating systems, classifying targets as Linux/Unix, Windows, or Network device.
* **Firewall Detection:** Distinguishes between silent DROP firewalls (`filtered-silent`) and active REJECT firewalls (`filtered-active`) using raw packet analysis.
* **Vulnerability Scanning:** Automated CVE lookup against the NIST National Vulnerability Database (NVD) API. Filters results by CVSS score (>= 7.0), extracts affected version ranges via dynamic regex, and integrates findings directly into scan reports.
* **Multi-Format Export:** Generate reports in **HTML** (with CSS-powered CVE tooltips), **XML** (Nmap-compatible schema), **JSON** (structured metadata + port details), **CSV**, and **TXT**. All formats include detected OS information. Multi-host scans produce one report file per host.
* **Interactive CLI:** A guided step-by-step interface (`cli.py`) designed for users of all skill levels, featuring predefined scan profiles, speed presets, and automatic root mode detection with the choice between SYN and connect scanning.
* **Stealth Options:** Evade intrusion detection systems with `--randomize` (randomized port order), `--max-rate` (packets per second throttling), and `--jitter` (random delay variation between probes).
* **Multi-Host Scanning:** Scan entire networks or multiple targets in a single run, with individual report files generated per host (e.g., `scan_192_168_1_1.html`).
* **76 Automated Tests:** Comprehensive test suite covering all modules, runnable via `pytest`.
* **Cross-Platform Compatibility:** Full support for Linux, macOS, and Windows, including Windows-specific connection refused codes (`WSAECONNREFUSED`) and Npcap integration for raw packet scanning.

---

## 🚀 Where should I start?

1. **[Quick Start Guide](Quick-Start-Guide):** Get the scanner installed and run your first scan in under five minutes. Covers virtual environment setup, dependency installation, and basic usage for both the interactive CLI and the command-line interface.
2. **[System Architecture](System-Architecture):** Understand how the six core modules (`cli.py`, `main.py`, `scanner.py`, `output.py`, `discovery.py`, `vuln_analyzer.py`) interact to form a complete scanning pipeline: from target validation through scanning, analysis, and report generation.
3. **[Features and Capabilities](Features-and-Capabilities):** A detailed breakdown of every feature, scan mode, detection technique, and export format available in the tool.
4. **[Configuration Options](Configuration-Options):** Learn about all available flags, profiles, speed presets, and stealth parameters to tailor scans to your exact requirements.

---

## ⚠️ Disclaimer

**Educational Purposes Only.** This tool was developed as a cybersecurity learning project at [BeCode](https://becode.org/) and is intended strictly for educational use, authorized security assessments, and controlled lab environments.

**Unauthorized port scanning is illegal.** Under the **Belgian law of November 28, 2000** on computer crime (*Loi relative à la criminalité informatique*), unauthorized access to or interference with computer systems (including unauthorized network scanning) constitutes a criminal offense punishable by imprisonment and fines. Articles 550bis and 550ter of the Belgian Penal Code specifically address unauthorized access to computer systems and data interference.

Furthermore, the **NIS2 Directive** (Directive (EU) 2022/2555), transposed into Belgian law, establishes strengthened cybersecurity obligations for organizations across the European Union. Unauthorized scanning of systems covered by NIS2 may result in additional regulatory consequences.

**You are solely responsible for ensuring that you have explicit, written authorization before scanning any network or system that you do not own.** Always obtain proper permission from the system owner and comply with all applicable local, national, and international laws. The authors of this tool accept no liability for misuse.
