# ⚙️ Configuration Options

All options are passed via the command line to `main.py`. This page documents every available flag, its default value, and usage examples.

---

## 📋 Full Options Reference

| Option | Description | Default | Example |
|--------|-------------|---------|---------|
| `--target` | Target IP address, hostname, or CIDR subnet | *(required)* | `--target 192.168.1.1` |
| `--ports` | Ports to scan (single, range, or comma-separated) | *(required)* | `--ports 22,80,443` |
| `--scan-type` | Scan method: `connect` (TCP) or `syn` (half-open) | `connect` | `--scan-type syn` |
| `--output` | Output file path (`.txt`, `.json`, `.csv`, `.html`, `.xml`) | `scan_results.txt` | `--output scan.html` |
| `--timeout` | Per-port timeout in seconds | `1.0` | `--timeout 0.5` |
| `--threads` | Number of parallel connections | `100` | `--threads 200` |
| `--delay` | Fixed pause in seconds between each port probe | `0` | `--delay 0.1` |
| `--discover` | Run host discovery (ARP/ICMP) before scanning | off | `--discover` |
| `--banner` | Read service banners from open ports | off | `--banner` |
| `--version-detect` | Detect service versions (HTTP Server header, SSH banner, etc.) | off | `--version-detect` |
| `--os-detect` | Detect target OS via TTL fingerprinting **(sudo)** | off | `--os-detect` |
| `--firewall-detect` | Detect firewall filtering type **(sudo)** | off | `--firewall-detect` |
| `--vuln-scan` | Search CVEs via NVD API for detected services | off | `--vuln-scan` |
| `--randomize` | Shuffle port scan order | off | `--randomize` |
| `--max-rate` | Maximum packets per second (0 = unlimited) | `0` | `--max-rate 2` |
| `--jitter` | Random delay variation in seconds | `0` | `--jitter 0.3` |
| `--log-level` | Logging verbosity: `DEBUG`, `INFO`, or `WARNING` | `INFO` | `--log-level DEBUG` |

---

## 🔐 Options Requiring Sudo

The following options require **root/administrator privileges** and the **scapy** library:

| Option | Why Sudo is Needed |
|--------|--------------------|
| `--scan-type syn` | Crafts raw SYN packets at the network layer |
| `--os-detect` | Sends raw ICMP/TCP probes for TTL fingerprinting |
| `--firewall-detect` | Analyzes raw packet responses (RST vs ICMP unreachable) |

**Usage with sudo (macOS/Linux):**

```bash
sudo $(pwd)/.venv/bin/python main.py --target 192.168.1.1 --ports 1-1024 \
  --scan-type syn --os-detect --firewall-detect
```

> **Without sudo**, these features degrade gracefully:
> - `--scan-type syn` falls back to TCP connect
> - `--os-detect` returns `"unknown"`
> - `--firewall-detect` returns standard `"filtered"`

---

## ⏱️ Understanding `--delay` vs `--max-rate`

### `--delay`

- Adds a **fixed pause** (in seconds) after each port probe.
- Works **per thread** — each thread waits independently.
- Best for: simple speed reduction without strict rate control.

```bash
python main.py --target 10.0.0.1 --ports 1-1024 --threads 200 --delay 0.1
```

### `--max-rate`

- Enforces a **global packets-per-second** limit using a shared semaphore.
- **Serializes all sends** — regardless of `--threads`, only one packet is sent per interval.
- Best for: strict rate control to avoid IDS/firewall detection.

```bash
python main.py --target 10.0.0.1 --ports 1-1024 --max-rate 2
```

> **Important:** When `--max-rate` is set, `--threads` has **no practical effect** on send speed.

---

## 🎯 Usage Examples

**Quick local scan:**

```bash
python main.py --target 127.0.0.1 --ports 22,80,443
```

**Full audit with all detections:**

```bash
sudo $(pwd)/.venv/bin/python main.py --target 192.168.1.1 \
  --ports 1-1024 --scan-type syn --os-detect --version-detect \
  --firewall-detect --banner --output scan.xml --threads 200
```

**Stealthy scan (anti-detection):**

```bash
sudo $(pwd)/.venv/bin/python main.py --target 10.0.0.1 \
  --ports 22,80,443,3389,8080 --scan-type syn \
  --randomize --max-rate 2 --jitter 0.3 --threads 5
```

**Network discovery + scan:**

```bash
python main.py --target 192.168.1.0/24 --discover --ports 22,80 \
  --banner --version-detect --output results.json
```

**Vulnerability analysis:**

```bash
python main.py --target 192.168.1.1 --ports 22,80,443 \
  --version-detect --vuln-scan --output report.html
```
