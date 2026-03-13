# 🔧 Orchestrator — `main.py`

> **Full-featured command-line interface and scan orchestrator. Parses arguments, validates inputs, coordinates scanning, enrichment, and output.**

---

## 🎯 Overview

The `main.py` module is the central orchestrator of the port scanner. It handles argument parsing via `argparse`, validates all user inputs, resolves DNS, manages host discovery, launches threaded scans, enriches results with service/OS/firewall/vulnerability data, and delegates output to `output.py`.

**Usage:**

```bash
python main.py --target 192.168.1.1 --ports 1-1024 --output scan.html
python main.py --target 192.168.1.0/24 --discover --ports 22,80 --scan-type syn --vuln-scan
```

---

## 📋 Command-Line Arguments

| Flag | Type | Default | Description |
|------|------|---------|-------------|
| `--target` | `str` | **required** | Target host, IP address, or CIDR subnet |
| `--ports` | `str` | **required** | Port specification (e.g., `1-1024`, `22,80,443`) |
| `--scan-type` | `str` | `connect` | Scan method: `connect` or `syn` |
| `--output` | `str` | `scan_results.txt` | Output file (`.txt`, `.json`, `.csv`, `.html`, `.xml`) |
| `--timeout` | `float` | `1.0` | Per-port timeout in seconds |
| `--threads` | `int` | `100` | Number of parallel threads |
| `--delay` | `float` | `0.0` | Delay between ports in seconds |
| `--discover` | flag | `False` | Enable host discovery before scanning |
| `--banner` | flag | `False` | Enable banner grabbing on open ports |
| `--version-detect` | flag | `False` | Active protocol probing for service versions |
| `--os-detect` | flag | `False` | OS detection via TTL fingerprinting (requires sudo) |
| `--firewall-detect` | flag | `False` | Distinguish firewall filtering types (requires sudo) |
| `--vuln-scan` | flag | `False` | CVE lookup via NVD API (requires Internet) |
| `--randomize` | flag | `False` | Shuffle port order to reduce detection |
| `--max-rate` | `float` | `0.0` | Max packets/second (0 = unlimited) |
| `--jitter` | `float` | `0.0` | Random delay variation in seconds |
| `--log-level` | `str` | `INFO` | Logging verbosity: `DEBUG`, `INFO`, `WARNING` |

---

## 🛡️ Input Validation

Four validation functions protect against malformed or malicious inputs:

### `validate_target(target)`

| Format | Example | Validation Method |
|--------|---------|-------------------|
| **CIDR** | `192.168.1.0/24` | `ipaddress.ip_network()` with `strict=False` |
| **IPv4** | `192.168.1.1` | `ipaddress.ip_address()` |
| **IPv6** | `::1` | `ipaddress.ip_address()` |
| **Hostname** | `myserver.local` | Character allowlist + length check (max 253) |

### `validate_port(port)`

Checks that a port integer falls within the valid range **1–65535**.

### `validate_output_file(path_str)`

- **Extension check** — must be `.txt`, `.json`, `.csv`, `.html`, or `.xml`
- **Traversal protection** — blocks relative paths that attempt to escape the current directory

### `parse_ports(port_str)`

Converts a port specification string into a sorted, deduplicated list of integers:

```
"22"          -->  [22]
"20-25"       -->  [20, 21, 22, 23, 24, 25]
"22,80,443"   -->  [22, 80, 443]
"22,80-85"    -->  [22, 80, 81, 82, 83, 84, 85]
"85-80"       -->  [80, 81, 82, 83, 84, 85]   (reversed ranges auto-corrected)
```

---

## 🔄 Scan Flow

The complete execution pipeline:

```
1. Parse arguments (argparse)
         │
2. Validate inputs (target, ports, output path)
         │
3. Resolve DNS (single resolution, skip for CIDR)
         │
4. Discover hosts (if --discover + CIDR)
         │
5. For each target host:
    │
    a. scan_range_threaded() --> raw port statuses
    │
    b. Enrich results:
       - get_service_name(port)        --> IANA service name
       - grab_banner(ip, port)         --> if --banner + open
       - detect_service_version(...)   --> if --version-detect + open
       - analyze_vulnerabilities(...)  --> if --vuln-scan + open + version/banner
       - detect_firewall(ip, port)     --> if --firewall-detect + filtered
       - detect_os(ip)                 --> if --os-detect
    │
    c. Store in all_results[host]
         │
6. print_summary(all_results, elapsed) --> console statistics
         │
7. write_output() --> file export (one file per host if multi-host)
```

---

## 🖥️ OS Detection Handling

| Condition | Message | Level |
|-----------|---------|-------|
| OS detected successfully | `"OS detected: Linux/Unix"` | `print` |
| Scapy not installed | `"OS detection skipped — scapy is not installed."` | `WARNING` |
| Not running as root | `"OS detection skipped — requires sudo."` | `WARNING` |
| No response from target | `"OS detection: no response from target."` | `INFO` |

---

## 📊 Terminal Output

The orchestrator produces **statistics-only terminal output** — there is no per-port display during or after the scan.

- A **progress bar** (via `tqdm`, if installed) shows enrichment progress
- The **scan summary** is printed via `print_summary()` from `output.py`
- Per-port details are available only in the exported report file

---

## 📁 Multi-Host Output

When multiple hosts are scanned (via `--discover`), **one file per host** is generated:

```
Single host:   scan_results.html
Multi-host:    scan_results_192_168_1_1.html
               scan_results_192_168_1_2.html
               scan_results_192_168_1_5.html
```

---

## ⌨️ Ctrl+C Handling

The module catches `KeyboardInterrupt` at the top level to ensure **clean shutdown without traceback**.
