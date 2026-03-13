# 📦 Dependencies

This page lists all dependencies required and used by the port scanner.

---

## 🐍 Python Version

**Python 3.10+** is required.

```bash
python3 --version  # Verify your version
```

---

## 📚 Standard Library Modules

No installation needed for these modules:

| Module | Purpose |
|--------|---------|
| `socket` | TCP connect scan, banner grabbing, DNS resolution |
| `concurrent.futures` | `ThreadPoolExecutor` for parallel port scanning |
| `threading` | Rate-limiting semaphore for `--max-rate` |
| `argparse` | Command-line argument parsing in `main.py` |
| `json` | JSON export format |
| `csv` | CSV export format |
| `html` | HTML entity escaping in HTML reports |
| `xml.etree.ElementTree` | XML export (Nmap-compatible format) |
| `subprocess` | ICMP ping for host discovery |
| `ipaddress` | CIDR subnet parsing, IP validation |
| `re` | Regular expressions for banner parsing and input sanitization |
| `errno` | Cross-platform error codes (`ECONNREFUSED`, `WSAECONNREFUSED`) |
| `time` | Delay, jitter, and rate-limiting timing |
| `logging` | Configurable log levels |
| `os` | Platform detection, `geteuid` for root check (Unix) |
| `pathlib` | File path handling for output files |

---

## 📥 Optional Packages

Install all optional packages at once:

```bash
pip install -r requirements.txt
```

### **scapy** — Raw Packet Crafting

| Feature | With scapy | Without scapy |
|---------|-----------|---------------|
| `--scan-type syn` | SYN half-open scan | Falls back to TCP connect |
| `--os-detect` | TTL fingerprinting | Returns `"unknown"` |
| `--firewall-detect` | Distinguishes DROP vs REJECT | Returns generic `"filtered"` |
| `--discover` (ARP) | ARP sweep | Falls back to ICMP ping |

**Requirements:**
- **sudo/root** privileges on macOS and Linux
- **Npcap** driver on Windows ([npcap.com](https://npcap.com))

```bash
pip install scapy
```

---

### **tqdm** — Progress Bar

| Feature | With tqdm | Without tqdm |
|---------|----------|--------------|
| Scan progress | Animated progress bar with ETA | No visual bar |

```bash
pip install tqdm
```

---

### **requests** — HTTP Client for CVE Lookup

| Feature | With requests | Without requests |
|---------|--------------|-----------------|
| `--vuln-scan` | Queries NVD API for known CVEs | Flag unavailable |

```bash
pip install requests
```

---

### **pytest** — Test Framework

| Feature | With pytest | Without pytest |
|---------|-----------|----------------|
| `python -m pytest tests/ -v` | Runs all **76 tests** | Tests cannot be executed |

```bash
pip install pytest
```

> Only needed for development. Not required for running the scanner.

---

## 📄 `requirements.txt`

```
# Optional dependencies
tqdm      # progress bar
scapy     # SYN scan + ARP discovery (requires sudo)
requests  # REST API calls (vulnerability analyzer)

# Dev
pytest
```

---

## 🔄 Graceful Degradation Summary

The scanner works with **zero optional dependencies**:

| Missing Package | Impact |
|----------------|--------|
| **scapy** | No SYN scan, no OS detection, no firewall classification, no ARP discovery |
| **tqdm** | No progress bar |
| **requests** | `--vuln-scan` unavailable |
| **pytest** | Tests cannot run |
