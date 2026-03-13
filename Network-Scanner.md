# 🌐 Network Scanner — `scanner.py`

> **Core scanning engine** for TCP port scanning, service detection, OS fingerprinting, and firewall analysis.

---

## 📋 Table of Contents

- [Port Scanning](#-port-scanning)
- [Threaded Scanning](#-threaded-scanning)
- [Service Identification](#-service-identification)
- [OS Detection](#-os-detection)
- [Firewall Detection](#-firewall-detection)
- [DNS Resolution](#-dns-resolution)
- [Platform Compatibility](#-platform-compatibility)

---

## 🔌 Port Scanning

### `scan_port_connect(ip, port, timeout)`

Performs a **full TCP three-way handshake** (connect scan). This is the default scan mode when the user does not have root/admin privileges.

| Parameter | Type | Description |
|-----------|------|-------------|
| `ip` | `str` | Target IP address |
| `port` | `int` | Target port number |
| `timeout` | `float` | Connection timeout in seconds |

**Return values:**

| Result | Meaning |
|--------|---------|
| `"open"` | TCP handshake completed successfully |
| `"closed"` | Connection refused — RST received |
| `"filtered"` | Timeout expired or host unreachable |

> **Windows compatibility:** The function handles `WSAECONNREFUSED` error codes via the internal `_ECONNREFUSED_CODES` set, ensuring correct `"closed"` detection on Windows systems.

```python
result = scan_port_connect("192.168.1.1", 80, timeout=1.0)
# result → "open" | "closed" | "filtered"
```

---

### `scan_port_syn(ip, port, timeout)`

Performs a **SYN (stealth) scan** using raw packets. The connection is never fully established — a RST packet is sent immediately after receiving a SYN-ACK, closing the half-open connection.

| Parameter | Type | Description |
|-----------|------|-------------|
| `ip` | `str` | Target IP address |
| `port` | `int` | Target port number |
| `timeout` | `float` | Packet response timeout in seconds |

**Requirements:**
- **scapy** library must be installed
- **Root/sudo** privileges (Linux/macOS) or **Administrator** (Windows + Npcap)

```python
# SYN scan sends: SYN → receives SYN-ACK → sends RST
result = scan_port_syn("192.168.1.1", 443, timeout=1.0)
```

> The RST is sent via `send()` after every SYN-ACK to prevent the target from keeping half-open connections.

---

## ⚡ Threaded Scanning

### `scan_range_threaded(ip, ports, scan_fn, timeout, delay, max_workers, randomize, max_rate, jitter)`

Scans a range of ports concurrently using **`ThreadPoolExecutor`** with optional rate limiting.

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `ip` | `str` | — | Target IP address |
| `ports` | `list[int]` | — | List of ports to scan |
| `scan_fn` | `callable` | — | Scan function (`scan_port_connect` or `scan_port_syn`) |
| `timeout` | `float` | — | Per-port timeout |
| `delay` | `float` | `0` | Delay between port scans (seconds) |
| `max_workers` | `int` | `200` | Maximum concurrent threads |
| `randomize` | `bool` | `False` | Shuffle port order before scanning |
| `max_rate` | `float` | `None` | Maximum packets per second |
| `jitter` | `float` | `0` | Random delay variance (seconds) |

**Returns:** `dict[int, str]` — mapping of port numbers to their status.

**Rate limiting** is implemented via a **shared `Lock`**, ensuring the `max_rate` limit is respected across all threads.

```python
results = scan_range_threaded(
    ip="10.0.0.1",
    ports=list(range(1, 1025)),
    scan_fn=scan_port_connect,
    timeout=0.5,
    max_workers=200,
    randomize=True,
    max_rate=100
)
# results → {22: "open", 23: "closed", 80: "open", ...}
```

---

## 🏷️ Service Identification

### `get_service_name(port)`

Returns the service name associated with a given port number.

- Uses a **built-in dictionary of 77+ services** for fast lookup
- Falls back to `socket.getservbyport()` if the port is not in the dictionary

```python
get_service_name(443)   # → "https"
get_service_name(8080)  # → "http-proxy"
```

---

### `grab_banner(ip, port, timeout)`

Attempts to retrieve a service banner from an open port using a **two-phase strategy**:

| Phase | Action | Rationale |
|-------|--------|-----------|
| **1 — Passive recv** | Wait for `min(0.5, timeout)` seconds | Many services (SSH, FTP, SMTP) send banners spontaneously |
| **2 — Active probe** | Send `\r\n` and wait for response | Triggers response from services that wait for client input |

```python
banner = grab_banner("192.168.1.1", 22, timeout=2.0)
# banner → "SSH-2.0-OpenSSH_8.9p1 Ubuntu-3"
```

---

### `detect_service_version(ip, port, service_name, timeout)`

Extracts the **version string** from a running service using protocol-specific probes defined in the `_SERVICE_PROBES` dictionary.

**Supported protocol probes (~20):**

| Protocol | Probe Method |
|----------|-------------|
| **HTTP** | `HEAD / HTTP/1.0` request, parse `Server` header |
| **SMTP** | `EHLO` command |
| **FTP** | Banner parsing |
| **SSH** | Banner parsing |
| **MySQL** | Greeting packet — version extracted at **byte 5**, null-terminated |
| **DNS** | `version.bind` TXT query with **CHAOS** class |
| **VNC** | `RFB` protocol version string |
| **Redis** | `INFO` command |
| **IRC** | Regex-based version extraction |
| **PostgreSQL** | Startup message parsing |
| **POP3S** | Banner parsing (TLS) |
| **IMAPS** | Banner parsing (TLS) |
| **FTPS** | Banner parsing (TLS) |
| **SMTPS** | Banner parsing (TLS) |
| **HTTP-alt** | Same as HTTP on alternate ports |
| **AJP** | Apache JServ Protocol probe |

```python
version = detect_service_version("10.0.0.5", 80, "http", timeout=2.0)
# version → "Apache/2.4.52"
```

---

## 🖥️ OS Detection

### `detect_os(ip, timeout)`

Identifies the remote operating system using **TTL (Time To Live) fingerprinting** via scapy.

| TTL Range | Detected OS |
|-----------|-------------|
| **≤ 64** | `"Linux/Unix"` |
| **≤ 128** | `"Windows"` |
| **> 128** | `"Network device"` |
| No response | `"unknown"` |

**Requirements:** scapy + root/sudo privileges.

> A RST packet is sent after receiving a SYN-ACK to clean up the half-open connection.

---

## 🛡️ Firewall Detection

### `detect_firewall(ip, port, timeout)`

Determines firewall behavior by analyzing the response to a SYN packet.

| Response Received | Result | Interpretation |
|-------------------|--------|----------------|
| **SYN-ACK** | `"open"` | Port is open, no firewall blocking |
| **RST** | `"closed"` | Port is closed, no firewall |
| **ICMP unreachable** | `"filtered-active"` | Firewall is **rejecting** packets (REJECT rule) |
| **Timeout** | `"filtered-silent"` | Firewall is **dropping** packets (DROP rule) |

**Requirements:** scapy + root/sudo privileges.

---

## 🌐 DNS Resolution

### `resolve_target(target)`

Performs a **single DNS resolution** before the scan begins. Converts hostnames to IP addresses so that all subsequent operations work with a resolved IP.

```python
ip = resolve_target("example.com")
# ip → "93.184.216.34"
```

---

## 💻 Platform Compatibility

### `SCAPY_AVAILABLE`

A **boolean flag** indicating whether the scapy library was successfully imported. Used throughout the module to gate features that require raw packet capabilities.

### Windows `geteuid` Compatibility

The module uses a **safe fallback** for `os.geteuid()`, which does not exist on Windows:

```python
getattr(os, "geteuid", lambda: 1)()
```

- On **Linux/macOS**: returns the effective user ID (`0` = root)
- On **Windows**: returns `1` (non-root), forcing the use of connect scan unless running as Administrator

---

## 📊 Quick Reference Table

| Function | Requires scapy | Requires root | Returns |
|----------|:--------------:|:-------------:|---------|
| `scan_port_connect` | No | No | `"open"` / `"closed"` / `"filtered"` |
| `scan_port_syn` | **Yes** | **Yes** | `"open"` / `"closed"` / `"filtered"` |
| `scan_range_threaded` | No | No | `dict[int, str]` |
| `get_service_name` | No | No | `str` |
| `grab_banner` | No | No | `str` or `None` |
| `detect_service_version` | No | No | `str` or `None` |
| `detect_os` | **Yes** | **Yes** | `str` |
| `detect_firewall` | **Yes** | **Yes** | `str` |
| `resolve_target` | No | No | `str` |
