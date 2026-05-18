# 🚀 Quick Start Guide

Get the scanner installed and run your first scan in under five minutes.

---

## 📥 Installation

### 1. Clone the Repository

```bash
git clone https://github.com/Jhatchi/Network-Port-Scanner-BC-2026.git
cd Network-Port-Scanner-BC-2026
```

### 2. Create a Virtual Environment

```bash
python3 -m venv .venv
source .venv/bin/activate        # macOS / Linux
.venv\Scripts\activate           # Windows
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

This installs the optional packages: `tqdm` (progress bar), `scapy` (SYN scan + ARP discovery), `requests` (CVE lookup), and `pytest` (testing).

---

## ▶️ Your First Scan

### Option 1: Interactive CLI (Recommended for Beginners)

The interactive mode walks you through every parameter step by step:

```bash
python cli.py
```

You'll be asked to choose:
1. **Target**: IP address, hostname, or CIDR subnet
2. **Scan profile**: Quick (26 ports), Standard (1-1024), Full (1-65535), or Custom
3. **Speed**: Fast, Normal, Slow, or Stealth
4. **Options**: Banner grabbing, version detection, CVE scan, firewall detection, OS detection
5. **Report format**: HTML, TXT, CSV, or JSON

### Option 2: Command-Line Interface (For Power Users)

```bash
# Simple scan: 3 ports on localhost
python main.py --target 127.0.0.1 --ports 22,80,443

# Full audit with HTML report
python main.py --target 192.168.1.1 --ports 1-1024 \
  --banner --version-detect --vuln-scan --output scan.html
```

---

## 🔒 Running with Root Privileges (SYN Scan)

SYN scanning, OS detection, and firewall detection require root/admin privileges and `scapy`:

```bash
# macOS / Linux: use the venv's Python with sudo
sudo $(pwd)/.venv/bin/python cli.py

# Or with main.py directly
sudo $(pwd)/.venv/bin/python main.py --target 192.168.1.1 \
  --ports 1-1024 --scan-type syn --os-detect
```

**Windows:** Open PowerShell as Administrator, then run `python cli.py`. Requires [Npcap](https://npcap.com) installed for raw packet features.

---

## 📊 Viewing Results

After a scan completes, results are saved to the specified output file:

- **HTML reports**: Open in any web browser. Features color-coded rows and hover tooltips for CVE details.
- **JSON/CSV/TXT/XML**: Open with any text editor, spreadsheet application, or security tool.

The terminal displays a summary like:

```
--- Scan Summary ---
  Ports scanned   : 26
  Ports open      : 23
  Ports closed    : 1
  Ports filtered  : 2
  Open rate       : 88.46%
  Execution time  : 5.12 seconds

Results saved to scan_results.html
```

---

## 🧪 Running Tests

Verify everything works correctly:

```bash
python -m pytest tests/ -v
```

**Expected:** 76 tests, all passing.

---

## 🔗 Next Steps

- **[Features and Capabilities](Features-and-Capabilities)**: Explore all available features in detail
- **[Configuration Options](Configuration-Options)**: Learn about every CLI flag and parameter
- **[System Architecture](System-Architecture)**: Understand how the modules interact
