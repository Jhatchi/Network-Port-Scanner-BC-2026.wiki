# ✨ Features and Capabilities

A comprehensive overview of every feature available in **Network Port Scanner**.

---

## 🔌 Scanning Modes

The scanner supports two distinct scanning modes, each suited for different use cases and privilege levels.

- **TCP Connect Scan** — The default scanning mode. Performs a full TCP three-way handshake (`SYN → SYN-ACK → ACK`) to determine whether a port is open. No special privileges are required, making it accessible to any user. Because the connection is fully established, it is more likely to be logged by the target host.

- **SYN Scan (Half-Open)** — A stealthier approach that sends a `SYN` packet and waits for a `SYN-ACK` response without completing the handshake. After receiving a `SYN-ACK`, the scanner immediately sends a `RST` packet to tear down the half-open connection. This reduces the chance of being logged by the target. **Requires `scapy` and root/admin privileges** (`sudo` on Linux/macOS, Administrator on Windows).

- **Interactive Mode (Root Users)** — When running with root/admin privileges, the interactive CLI (`cli.py`) lets the user **choose between SYN scan and TCP connect scan**. Non-root users are automatically assigned TCP connect mode.

---

## 📋 Scan Profiles

Pre-configured port sets available through the interactive CLI (`cli.py`):

- **⚡ Quick Scan** — Targets **26 commonly exploited ports**, ideal for fast reconnaissance:
  `21, 22, 23, 25, 53, 80, 111, 139, 443, 445, 512–514, 1099, 1524, 2049, 2121, 3306, 3389, 5432, 5900, 6000, 6667, 8009, 8080, 8180`

- **🔎 Standard Scan** — Scans ports **1–1024**, covering all well-known/privileged ports. Suitable for general-purpose auditing.

- **🌐 Full Scan** — Scans the entire port range **1–65535**. Thorough but significantly slower; recommended for exhaustive analysis.

- **🛠️ Custom Scan** — User-defined port list or range. Accepts individual ports (`22,80,443`), ranges (`1-1024`), or a combination of both.

---

## ⏱️ Speed Profiles

Fine-tuned presets that balance speed against stealth and network load:

| Speed | Threads | Timeout | Delay | Max-rate | Randomize |
|:------|:-------:|:-------:|:-----:|:--------:|:---------:|
| **⚡ Fast (LAN)** | 400 | 0.3 s | 0 | — | No |
| **🔄 Normal** | 200 | 0.5 s | 0 | — | No |
| **🐢 Slow (Discreet)** | 20 | 2.0 s | 0.1 s | — | No |
| **👻 Stealth (Anti-detection)** | 5 | 3.0 s | 0 | 2 pkt/s | Yes |

- **Fast** is optimized for trusted LANs where speed is paramount.
- **Normal** offers a balanced default for most environments.
- **Slow** reduces thread count and adds inter-probe delays to stay under basic IDS thresholds.
- **Stealth** enforces a strict rate limit of 2 packets per second, randomizes port order, and uses minimal threads to evade detection by firewalls and intrusion detection systems.

---

## 🏷️ Service Detection

### Banner Grabbing

The scanner uses a two-phase banner grabbing strategy:

1. **Passive receive** — Connects to the port and listens for a spontaneous banner (many services like SSH, FTP, and SMTP send a greeting immediately). Uses a short timeout of `min(0.5s, configured timeout)`.
2. **Active probe** — If no banner is received passively, the scanner sends a `\r\n` probe to solicit a response.

### Version Detection

Protocol-specific probes are sent to extract detailed version information from running services:

- **HTTP** — `HEAD / HTTP/1.0` request, parses `Server` header
- **SMTP** — `EHLO` command
- **MySQL** — Parses the greeting packet (version at byte 5, null-terminated)
- **DNS** — `version.bind` TXT query with CHAOS class
- **VNC** — Reads the `RFB` protocol version string
- **Redis** — `INFO` command
- **IRC** — Regex-based version extraction
- **PostgreSQL** — Startup message exchange
- **FTP** — Banner parsing
- **POP3S / IMAPS / FTPS / SMTPS** — TLS-wrapped banner extraction
- **HTTP-alt** — Alternative HTTP ports
- **AJP** — Apache JServ Protocol probe

### Service Name Dictionary

A built-in dictionary maps **77+ port numbers** to their associated service names. If a port is not found in the dictionary, the scanner falls back to `socket.getservbyport()` for system-level lookups.

---

## 🌐 Network Analysis

### OS Detection

Identifies the remote operating system using **TTL (Time-To-Live) fingerprinting**. Requires `scapy` and root/admin privileges.

- **TTL ≤ 64** → `Linux/Unix`
- **TTL ≤ 128** → `Windows`
- **TTL > 128** → `Network device` (routers, switches, firewalls)
- Otherwise → `unknown`

After fingerprinting, the scanner sends a `RST` packet to cleanly close the half-open connection.

### Firewall Detection

Determines the type of firewall filtering applied to a port. Requires `scapy` and root/admin privileges.

- **`open`** — Port responded normally
- **`closed`** — RST received (no firewall interference)
- **`filtered-silent`** — No response at all; indicates a **DROP** rule (the firewall silently discards the packet)
- **`filtered-active`** — ICMP unreachable received; indicates a **REJECT** rule (the firewall explicitly denies the connection)

### Host Discovery

Discovers live hosts on a network before scanning:

- **ARP Sweep** — Preferred method when `scapy` is available. Sends ARP requests on the local subnet for fast, reliable discovery.
- **ICMP Ping Fallback** — Used when scapy is not available. Cross-platform implementation adapts to OS-specific ping syntax:
  - **Linux**: `ping -W` with timeout in **seconds**
  - **macOS**: `ping -W` with timeout in **milliseconds**
  - **Windows**: `ping -n 1 -w <ms>`

---

## 🛡️ Vulnerability Scanning

Integrated vulnerability assessment powered by the **NIST National Vulnerability Database (NVD)**.

- **NVD API v2.0** — Queries the official NVD REST API to look up known CVEs for detected services.
- **Dynamic Banner Parsing** — Extracts `(software, version)` tuples from banners using regex patterns:
  - **SSH-specific pattern** for OpenSSH and similar implementations
  - **Generic pattern** for other services
- **CVSS Severity Filter** — Only reports vulnerabilities with a **CVSS score ≥ 7.0** (High and Critical severity).
- **Rate Limiting** — Respects NVD API guidelines with a **1.5-second delay** between consecutive API calls.
- **In-Memory Cache** — Caches API responses during a scan session to avoid redundant queries for the same software/version combination.

---

## 👻 Stealth Options

Fine-grained controls to minimize detection by intrusion detection/prevention systems:

- **`--randomize`** — Shuffles the port scanning order instead of scanning sequentially. Prevents pattern-based IDS detection.
- **`--max-rate N`** — Enforces a global rate limit of **N packets per second**. All sends are serialized through a single rate limiter to ensure compliance.
- **`--jitter N`** — Adds a **random delay variation** (0 to N seconds) between probes, making scan traffic appear less uniform.
- **`--delay N`** — Introduces a **fixed pause** of N seconds per thread between probes.
- **Single DNS Resolution** — The target hostname is resolved **once** at the start of the scan. Individual port probes use the cached IP address, preventing repeated DNS queries that could alert monitoring systems.

---

## 📄 Report Formats

Scan results can be exported in multiple formats, all of which include the detected OS when available.

- **HTML** — Styled report with a **colored table** (green for open, red for closed, orange for filtered), scan statistics, OS information in the header, and **CSS tooltips on CVE badges** for quick vulnerability review.

- **XML** — **Nmap/Metasploit-compatible** format using `xml.etree.ElementTree`. Includes an `<os>` element and full CVE descriptions. Ready for import into security tools and frameworks.

- **JSON** — Structured output with two main sections:
  - `meta` — Contains `target`, `scan_type`, `os`, and `date`
  - `ports` — Object mapping port numbers to their full result dictionaries

- **CSV** — Spreadsheet-compatible format with all fields included. Suitable for importing into Excel, Google Sheets, or data analysis tools.

- **TXT** — Plain text report with a target/OS header followed by a human-readable port listing.

---

## 🖧 Multi-host Scanning

- **CIDR Subnet Support** — Specify targets in CIDR notation (e.g., `192.168.1.0/24`) to scan an entire subnet.
- **Host Discovery** — Use `--discover` to perform an ARP/ICMP sweep before scanning, skipping hosts that are offline.
- **Per-host Reports** — When scanning multiple hosts, the scanner generates **one report file per host** (e.g., `scan_192_168_1_1.html`, `scan_192_168_1_2.html`).

---

## 💻 Cross-platform Compatibility

The scanner is designed to run on **Linux**, **macOS**, and **Windows** with platform-specific adaptations:

- **Windows** — Requires **Npcap** installed for SYN scan functionality. Handles `WSAECONNREFUSED` error codes alongside POSIX equivalents for reliable TCP connect scanning.
- **macOS** — Adapts ping timeout flag (`-W`) to use **milliseconds** as required by macOS's ping implementation.
- **Linux** — Full feature support with standard `sudo` for privileged operations.
- **Safe Unicode Display** — The `_print_safe` fallback function ensures that Unicode characters (progress bars, status symbols) display correctly even on terminals with limited encoding support.
