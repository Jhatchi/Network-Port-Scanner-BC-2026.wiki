# 🧪 Running Tests

The project includes a comprehensive automated test suite covering all core modules.

---

## ▶️ Quick Start

```bash
# Activate the virtual environment
source .venv/bin/activate       # macOS / Linux
.venv\Scripts\activate          # Windows

# Run the full suite with verbose output
python -m pytest tests/ -v
```

**Current status:** **76 tests**, all passing.

---

## 📂 Test Files Overview

| File | Tests | Focus |
|------|:-----:|-------|
| `test_scanner.py` | 29 | Core scan engine |
| `test_sanitisation.py` | 16 | Input validation |
| `test_output.py` | 10 | Export formats |
| `test_main.py` | 4 | CLI integration |
| `test_discovery.py` | 3 | Host discovery |
| **Total** | **76** | |

---

## 🔍 Test Details

### `test_scanner.py` — 29 tests

The largest test file, covering the entire scan engine:

- **Scan functions** — `scan_port_connect`, `scan_port_syn`, `scan_range_threaded`
- **Banner grabbing** — successful capture, timeout handling
- **Service names** — known ports (`HTTP`, `SSH`, `HTTPS`) and unknown ports
- **Randomize** — all ports still scanned, order differs from sorted, original list not mutated
- **Rate limiting** — `max_rate=10` enforces ~0.1s interval between sends
- **Jitter** — variable delay applied between ports
- **DNS resolution** — IP passthrough, `localhost` resolution, unknown host raises `OSError`, CIDR detection
- **OS detection** — valid return strings, fallback to `"unknown"` without scapy, `"unknown"` on no response
- **Version detection** — HTTP `Server` header extraction, SSH banner fallback, empty string on connection failure
- **Firewall detection** — valid status values, fallback without scapy, `"filtered-silent"` on no response, `"closed"` on RST, `"filtered-active"` on ICMP

### `test_output.py` — 10 tests

Validates all five export formats:

- **TXT** — port and status present in output lines
- **JSON** — structured data with `data["ports"]["22"]`, correct status and service fields
- **CSV** — port column parsed, `os` field present in headers, OS value preserved
- **HTML** — `<table>` element, target IP, status text, banner content, color styling, scan statistics
- **XML** — valid Nmap-compatible structure, port attributes, `<state>` element, `version` attribute, `<firewall>` element, special character escaping

### `test_discovery.py` — 3 tests

- **ICMP sweep** — mocked `subprocess.run` finds active host in `/30` subnet
- **`discover_hosts`** — returns a list, falls back to ICMP when scapy unavailable
- **Single IP** — non-CIDR address handled correctly

### `test_main.py` — 4 tests

- **Basic CLI** — `--target` and `--ports` produce output file, exit code 0
- **JSON output** — `data["ports"]` contains scanned port with correct status
- **SYN without scapy** — graceful fallback, no crash
- **Threads option** — `--threads 50` passed to `scan_range_threaded` as `max_workers=50`

### `test_sanitisation.py` — 16 tests

Input validation for all user-facing parameters:

- **Port validation** — valid range (1, 80, 65535), rejects 0, 65536, negative
- **Target validation** — accepts IPv4, CIDR, hostname, `localhost`; rejects empty, command injection (`;`), strings over 253 chars
- **Output file validation** — accepts `.txt`, `.json`, `.csv`, `.html`; rejects `.exe`, empty string, path traversal (`../../`)
- **`parse_ports`** — single port, range, comma list, combination, deduplication, reversed range auto-correction; rejects port 0, port 65536, empty string, non-numeric input
- **Threads validation** — `--threads 0` and `--threads -1` return exit code 1

---

## 🛡️ Edge Cases Covered

| Edge Case | Where Tested |
|-----------|--------------|
| Invalid port numbers (0, 65536, negative) | `test_sanitisation.py` |
| Host not found (DNS failure) | `test_scanner.py` |
| SYN scan without sudo/scapy | `test_scanner.py`, `test_main.py` |
| OS detection without sudo/scapy | `test_scanner.py` |
| Firewall detection without sudo/scapy | `test_scanner.py` |
| Banner with XSS characters in XML | `test_output.py` |
| CIDR target handling | `test_discovery.py` |

---

## 💡 Tips

- **No sudo required** — all tests use mocks, no network access or root privileges needed.
- **Fast execution** — the full suite completes in under 2 seconds.
- **Isolated** — each test uses `tmp_path` fixtures for file output.
