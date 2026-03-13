# 💻 CLI Controller — `cli.py`

> **Interactive step-by-step wizard designed for non-expert users who want to run port scans without memorizing command-line flags.**

---

## 🎯 Overview

The `cli.py` module provides a guided terminal interface that walks users through every scan parameter — target, ports, speed, options, and report format — then delegates execution to `main.py`. It auto-detects root privileges, enforces SYN mode constraints, and handles Windows Unicode compatibility.

**Launch:**

```bash
python cli.py                              # standard user (TCP connect)
sudo $(pwd)/.venv/bin/python cli.py        # root user (SYN + connect)
```

---

## 🔐 Root Privilege Detection

The CLI detects root status at startup using:

```python
is_root = getattr(os, "geteuid", lambda: 1)() == 0
```

The `getattr` fallback ensures Windows compatibility where `os.geteuid` does not exist.

**Root users** see both scan modes and get a choice:

```
╔══════════════════════════════════════════════╗
║           Network Port Scanner               ║
║  Root detected — SYN and connect available   ║
╚══════════════════════════════════════════════╝
```

**Non-root users** are locked to TCP connect with no mode selection shown:

```
╔══════════════════════════════════════════════╗
║           Network Port Scanner               ║
║  Mode: TCP connect (standard)                ║
╚══════════════════════════════════════════════╝
```

---

## 🔌 Scan Mode Selection (Root Only)

When running as root, users choose between two scan modes:

| Option | Mode | Description |
|:------:|------|-------------|
| **1** | **SYN scan** (recommended) | Stealthy half-open scan — no full TCP connection established |
| **2** | **TCP connect** | Full connection — enables all enrichment options (banner, CVE, etc.) |

Non-root users skip this step entirely; TCP connect is used automatically.

---

## 📋 Scan Profiles

Users select a port scope from four predefined profiles:

| Profile | Ports | Count | Use Case |
|---------|-------|:-----:|----------|
| **Quick scan** | 21,22,23,25,53,80,111,139,443,445,512–514,1099,1524,2049,2121,3306,3389,5432,5900,6000,6667,8009,8080,8180 | 26 | Common services |
| **Standard scan** | 1–1024 | 1024 | All IANA reserved ports |
| **Full scan** | 1–65535 | 65535 | Exhaustive analysis (slow) |
| **Custom** | User-defined | Variable | Specific ports (e.g., `22,80-85,8080`) |

---

## ⏱️ Speed Profiles

Each speed maps to a set of technical parameters that control scan behavior:

| Speed | Threads | Timeout | Delay | Max Rate | Randomize |
|-------|:-------:|:-------:|:-----:|:--------:|:---------:|
| **Fast** (local network) | 400 | 0.3s | 0s | unlimited | no |
| **Normal** (recommended) | 200 | 0.5s | 0s | unlimited | no |
| **Slow** (discreet) | 20 | 2.0s | 0.1s | unlimited | no |
| **Stealth** (anti-detection) | 5 | 3.0s | 0s | 2 pkt/s | yes |

**SYN mode override:** When SYN scan is selected, the CLI forces `randomize = True` and `jitter >= 0.05s` to break regular scanning patterns.

---

## ⚙️ Additional Options

### TCP Connect Mode

In TCP connect mode, all enrichment options are available:

| Option | Question | Default |
|--------|----------|:-------:|
| **Discovery** | Search for active devices on the network first? | No |
| **Banner** | Display service info (version, banner)? | No |
| **Version detect** | Detect service versions (e.g. Apache/2.4)? | No |
| **Vuln scan** | Search for vulnerabilities (CVE)? | No |
| **Firewall detect** | Detect firewall type (silent DROP vs active REJECT)? | No |
| **OS detect** | Attempt to detect the target OS? | No |

### SYN Mode

In SYN mode, **four options are automatically disabled** to preserve stealth:

```
SYN mode active — options incompatible with stealth disabled:

[x] Network discovery  — ARP sweep / ICMP ping generate detectable noise
[x] Banner grabbing    — opens a full TCP connection (SYN+ACK+ACK)
[x] Version detection  — same reason as banner grabbing
[x] Firewall detection — sends additional SYN probes on each filtered port
```

Only **OS detection** remains available in SYN mode (it uses a single SYN probe with TTL analysis).

---

## 📊 Summary Box

Before launching the scan, a **Unicode-bordered summary** displays all selected parameters:

```
╔══════════════════════════════════════════════╗
║                  Summary                     ║
╠══════════════════════════════════════════════╣
║  Target      : 192.168.1.1                  ║
║  Ports       : 1-1024                       ║
║  Speed       : Normal                       ║
║  Mode        : connect                      ║
║  Discovery   : no                           ║
║  Svc info    : yes                          ║
║  Svc version : yes                          ║
║  CVE scan    : yes                          ║
║  Firewall    : no                           ║
║  OS detect   : no                           ║
║  Report      : scan_results.html            ║
╚══════════════════════════════════════════════╝
```

---

## 🖥️ Windows Unicode Compatibility

### `_print_safe(text)`

Wraps `print()` to handle `UnicodeEncodeError` on Windows terminals that do not support Unicode box-drawing characters.

| Unicode | ASCII Replacement |
|---------|-------------------|
| `╔ ╗ ╚ ╝` | `+` |
| `║` | `\|` |
| `═` | `=` |
| `─` | `-` |

---

## 🔄 Execution Flow

1. Detect root privileges
2. Display header with mode information
3. Collect target, scan mode, profile, speed, options, and report format
4. Display summary box and ask for confirmation
5. Build an argument list matching `main.py`'s argparse interface
6. Call `main.main(scan_args)` to execute the scan
7. Handle `KeyboardInterrupt` for clean cancellation

**Terminal output:** The CLI itself produces **no per-port display**. All scan output (progress bar, statistics summary) comes from `main.py` and `output.py`.

---

## 🛠️ Helper Functions

| Function | Returns | Purpose |
|----------|---------|---------|
| `choose(question, options, default_idx)` | `str` | Numbered menu, returns selected option string |
| `ask(question, default)` | `str` | Free-text input with default value |
| `yes_no(question, default)` | `bool` | Yes/no prompt, accepts `y/yes/o/oui` |
| `separator(title)` | `None` | Visual divider with optional title |
