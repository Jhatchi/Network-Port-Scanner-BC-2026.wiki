# 📑 Report Generator — `output.py`

> **Module responsible for exporting scan results to multiple file formats and printing console statistics.**

---

## 🎯 Overview

The `output.py` module converts raw scan data into professional reports. It supports **five output formats** (TXT, JSON, CSV, HTML, XML), handles **multi-host scans** by generating one file per host, and provides a **console summary** with analytical statistics.

---

## 📤 Core Functions

### `write_output(results, path, target, scan_type)`

The main entry point for all report generation. Routes to the appropriate format-specific writer based on the file extension.

| Parameter | Type | Description |
|-----------|------|-------------|
| `results` | `Dict[int, dict]` | Port-keyed dictionary with status, service, banner, OS, version, firewall, vulns |
| `output_path` | `Path` | Destination file path (extension determines format) |
| `target` | `str` | Target IP or hostname |
| `scan_type` | `str` | Scan method used (`"connect"` or `"syn"`) |

**Routing logic:**

```
.json  →  _write_json()
.csv   →  _write_csv()
.xml   →  _write_xml()
.html  →  _write_html()
.txt   →  _write_txt()   (default for unknown extensions)
```

---

### `_extract_os(results)`

Extracts the OS fingerprint from the first port result that contains a non-empty, non-`"unknown"` value. Called internally so that **all output formats display the detected OS**.

---

## 📄 Output Formats

### Plain Text (`.txt`)

```
Target: 192.168.1.1  |  OS: Linux/Unix

   22: open  ssh  OpenSSH_8.9p1  [OpenSSH 8.9p1]  [!] 2 CVE(s)
       -> CVE-2023-38408 (CVSS: 9.8): Remote code execution via ssh-agent
   80: open  http  Apache/2.4.54
  443: filtered  https
```

- **Header** displays `Target` and `OS` (if detected)
- **Each port line** includes: port number, status, firewall type, service name, banner, version, CVE count
- **CVE details** are indented below with ID, CVSS score, and description

---

### JSON (`.json`)

```json
{
  "meta": {
    "target": "192.168.1.1",
    "scan_type": "connect",
    "os": "Linux/Unix",
    "date": "2026-03-13 14:30:00"
  },
  "ports": {
    "22": {
      "status": "open",
      "service": "ssh",
      "banner": "OpenSSH_8.9p1",
      "os": "Linux/Unix",
      "version": "OpenSSH 8.9p1",
      "firewall": "",
      "vulns": [...]
    }
  }
}
```

- `"meta"` section: **target**, **scan_type**, **os**, **date**
- `"ports"` section: port numbers (as strings) mapped to full result dictionaries
- Pretty-printed with 2-space indentation

---

### CSV (`.csv`)

| Column | Description |
|--------|-------------|
| `port` | Port number |
| `status` | `open`, `closed`, or `filtered` |
| `service` | Service name |
| `banner` | Raw banner string |
| `os` | Detected operating system |
| `version` | Detected service version |
| `firewall` | Firewall type or empty |
| `vulns` | Comma-separated CVE IDs |

---

### HTML (`.html`)

Produces a **dark-themed**, self-contained HTML report with embedded CSS:

- **Dark background** (`#1a1a2e`) with monospace font
- **Meta header** displaying target, OS, scan type, and timestamp
- **Statistics bar** with color-coded counters (green/red/gray)
- **Colored table rows** with semi-transparent status tint
- **CVE badges** — red badges with CVSS score and **CSS hover tooltips** showing the full description

**CSS Tooltip Features:**
- Instant display on hover (no delay)
- Dark background with red border
- Arrow pointing to the badge
- Max width 450px with word wrapping
- Smooth 0.15s opacity transition
- All strings escaped via `html.escape()` to prevent XSS

---

### XML (`.xml`)

**Nmap/Metasploit-compatible** format:

```xml
<?xml version='1.0' encoding='utf-8'?>
<nmaprun scanner="port-scanner" target="192.168.1.1" type="connect">
  <host>
    <address addr="192.168.1.1" addrtype="ipv4" />
    <os name="Linux/Unix" />
    <ports>
      <port protocol="tcp" portid="22">
        <state state="open" />
        <service name="ssh" version="OpenSSH 8.9p1" banner="..." />
        <vulnerabilities>
          <cve id="CVE-2023-38408" cvss="9.8" description="..." />
        </vulnerabilities>
      </port>
    </ports>
  </host>
</nmaprun>
```

Human-readable indentation via `ET.indent()` (Python 3.9+).

---

## 📊 Console Statistics

### `print_summary(all_results, elapsed)`

Prints an analytical summary to the terminal after all scans complete.

```
--- Scan Summary ---
  Ports scanned   : 1024
  Ports open      : 3
  Ports closed    : 985
  Ports filtered  : 36  (silent: 30, active: 6)
  Open rate       : 0.29%
  Execution time  : 12.47 seconds
```

- Flattens all `(host, port)` pairs for correct counting across multi-host scans
- **Firewall detail** (silent/active) shown only when `--firewall-detect` data is available
- Zero-division guard on open rate calculation

---

## 📁 Multi-Host Output

```
Single host:   scan_results.html
Multi-host:    scan_results_192_168_1_1.html
               scan_results_192_168_1_2.html
```

IP address separators (`.` and `:`) are replaced with underscores for filesystem compatibility.
