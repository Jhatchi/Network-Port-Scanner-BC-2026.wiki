# 🛠️ Troubleshooting & FAQ

Common issues and their solutions when using the Network Port Scanner.

---

## 🔧 Installation Issues

### `ModuleNotFoundError: No module named 'scapy'`

**Solution:** Install scapy in your virtual environment:

```bash
source .venv/bin/activate
pip install scapy
```

> Scapy is optional. Without it, the scanner falls back to TCP connect scan (no SYN scan, OS detection, or firewall detection).

### `ModuleNotFoundError: No module named 'requests'`

**Solution:** Install requests:

```bash
pip install requests
```

> Without `requests`, the `--vuln-scan` flag is unavailable.

### `WARNING: No broadcast address found for iface bridge100`

This is a **harmless scapy warning** caused by virtual machine network interfaces (e.g., VMware, VirtualBox). It does not affect scan results. You can safely ignore it.

---

## 🔐 Permission Issues

### `PermissionError` or `Operation not permitted` with SYN scan

**Cause:** SYN scanning requires root/admin privileges to send raw packets.

**Solution:**

```bash
# macOS / Linux
sudo $(pwd)/.venv/bin/python main.py --target 192.168.1.1 --ports 80 --scan-type syn

# Windows — open PowerShell as Administrator
python main.py --target 192.168.1.1 --ports 80 --scan-type syn
```

### OS detection returns `"unknown"` despite having scapy

**Cause:** OS detection requires both scapy AND root privileges.

**Solution:** Run with `sudo`:

```bash
sudo $(pwd)/.venv/bin/python main.py --target 192.168.1.1 --ports 80 --os-detect
```

---

## 🌐 Network Issues

### All ports show as `filtered`

**Possible causes:**

1. **Firewall blocking** — The target has a firewall dropping all packets
2. **Wrong target** — The IP address doesn't belong to any active host
3. **Network unreachable** — Routing issue between your machine and the target

**Solutions:**

- Verify the target is reachable: `ping <target_ip>`
- Try `--discover` with a CIDR range to find active hosts
- Use `--firewall-detect` (with sudo) to distinguish DROP vs REJECT rules

### Scan is very slow

**Possible causes:**

1. **Too many filtered ports** — Each filtered port waits for the full timeout
2. **Low thread count** — Increase parallelism
3. **Rate limiting active** — `--max-rate` is set

**Solutions:**

```bash
# Increase threads and reduce timeout
python main.py --target 192.168.1.1 --ports 1-1024 --threads 400 --timeout 0.3

# Or use the Fast speed profile in cli.py
python cli.py  # → select "Fast (local network)"
```

---

## 🔍 Vulnerability Scanning Issues

### No CVEs found for open ports

**Possible causes:**

1. **No version detected** — The scanner couldn't extract a software version from the banner
2. **Banner not grabbed** — `--banner` flag was not enabled
3. **Service not in NVD** — The software may not have any CVEs with CVSS >= 7.0

**Solution:** Enable both banner and version detection:

```bash
python main.py --target 192.168.1.1 --ports 22,80 --banner --version-detect --vuln-scan
```

### `WARNING` messages about NVD API

**Cause:** The NVD API is temporarily unavailable or rate limiting your requests.

**Solution:** Wait a few minutes and try again. The scanner handles API errors gracefully — it logs warnings but continues scanning.

---

## 📄 Report Issues

### HTML report looks broken

**Cause:** The file might not have been saved with the `.html` extension.

**Solution:** Specify the correct extension:

```bash
python main.py --target 192.168.1.1 --ports 80 --output report.html
```

### CVE tooltips don't appear in HTML report

**Possible causes:**

1. **Browser issue** — Try opening in Chrome or Firefox
2. **Old report** — Reports generated before the CSS tooltip update use the old `title` attribute method

**Solution:** Re-run the scan to generate a fresh report with CSS-based tooltips.

---

## 🖥️ Platform-Specific Issues

### Windows: SYN scan not working

**Solution:** Install [Npcap](https://npcap.com) (the packet capture driver). During installation, check "Install Npcap in WinPcap API-compatible Mode."

### macOS: `ping -W` behaves differently

**Already handled:** The scanner automatically detects macOS and passes the timeout in **milliseconds** (macOS) instead of **seconds** (Linux) to the `-W` flag.

### Windows: Unicode characters display as `?` or boxes

**Already handled:** The `_print_safe()` function in `cli.py` automatically replaces Unicode box-drawing characters with ASCII equivalents when the terminal doesn't support UTF-8.

---

## 🧪 Test Failures

### Tests fail with `ImportError`

**Solution:** Make sure you're running tests from the project root with the virtual environment activated:

```bash
source .venv/bin/activate
python -m pytest tests/ -v
```

### Tests pass locally but fail in CI

**Possible cause:** Missing dependencies in the CI environment.

**Solution:** Ensure `requirements.txt` is installed in the CI pipeline:

```bash
pip install -r requirements.txt
```

---

## ❓ Still Need Help?

If your issue isn't covered here:

1. Check the [Dependencies](Dependencies) page to ensure all packages are installed
2. Run with `--log-level DEBUG` for detailed logging output
3. Open an issue on [GitHub](https://github.com/Joedom971/Ports-Scanners/issues)
