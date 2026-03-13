# 🔎 Host Discovery — `discovery.py`

> **Network reconnaissance module** for identifying active hosts on a local or remote network before port scanning begins.

---

## 🎯 Overview

The `discovery.py` module provides **host discovery** capabilities, allowing users to identify which hosts are alive on a network before running a full port scan. This is especially useful when targeting CIDR ranges (e.g., `192.168.1.0/24`) where scanning all 254 hosts blindly would be slow and noisy.

Two discovery strategies are available:

| Strategy | Method | Requirements | Best For |
|----------|--------|--------------|----------|
| **ARP Sweep** | Layer 2 ARP broadcast | scapy + root/sudo | Local LAN segments |
| **ICMP Sweep** | ICMP Echo (ping) | None | Remote networks, cross-platform |

---

## 📡 Public API

### `discover_hosts(network, timeout)`

Main entry point for host discovery. Automatically selects the best strategy based on available capabilities.

| Parameter | Type | Description |
|-----------|------|-------------|
| `network` | `str` | CIDR notation network (e.g., `"192.168.1.0/24"`) |
| `timeout` | `float` | Timeout for each probe in seconds |

**Returns:** `list[str]` — a list of IP addresses that responded (active hosts).

**Strategy selection logic:**

```
if scapy is available AND user has root privileges:
    → _arp_sweep()    # Fast, reliable on LAN
else:
    → _icmp_sweep()   # Universal fallback
```

```python
from discovery import discover_hosts

active = discover_hosts("192.168.1.0/24", timeout=2.0)
# active → ["192.168.1.1", "192.168.1.10", "192.168.1.42"]
```

---

## ⚙️ Internal Functions

### `_arp_sweep(network, timeout)`

Performs an **ARP broadcast** on the local network segment using scapy.

| Detail | Value |
|--------|-------|
| **Layer** | Layer 2 (Data Link) |
| **Packet** | ARP "who-has" broadcast |
| **Scope** | Local LAN only |
| **Requirements** | scapy + root/sudo |
| **Reliability** | High — ARP cannot be blocked without breaking networking |

**How it works:**

1. Constructs an `Ether(dst="ff:ff:ff:ff:ff:ff") / ARP(pdst=network)` packet
2. Sends the broadcast and collects responses
3. Extracts source IP from each ARP reply

> ARP discovery is the **most reliable** method for LAN environments because ARP responses are required for basic network operation and cannot be filtered by host-level firewalls.

---

### `_icmp_sweep(network, timeout)`

Performs a **parallel ICMP ping sweep** using the system `ping` command via `ThreadPoolExecutor`.

| Detail | Value |
|--------|-------|
| **Layer** | Layer 3 (Network) |
| **Method** | System `ping` command |
| **Scope** | Local and remote networks |
| **Requirements** | None |
| **Concurrency** | Parallel via `ThreadPoolExecutor` |

**How it works:**

1. Enumerates all host addresses in the CIDR range
2. Spawns a thread per host using `ThreadPoolExecutor`
3. Each thread runs the system `ping` command with platform-appropriate flags
4. Collects IPs where `ping` returns exit code `0`

---

## 🖥️ Cross-Platform Ping

The ICMP sweep adapts the `ping` command flags based on the detected operating system:

| Platform | Command | Timeout Unit |
|----------|---------|:------------:|
| **Linux** | `ping -c 1 -W <seconds>` | Seconds |
| **macOS** | `ping -c 1 -W <milliseconds>` | Milliseconds |
| **Windows** | `ping -n 1 -w <milliseconds>` | Milliseconds |

> **Note:** On macOS, the `-W` flag accepts **milliseconds**, not seconds like on Linux. The module handles this conversion automatically.

---

## 🔗 Integration with `main.py`

Host discovery is triggered by the `--discover` flag in the CLI.

### When `--discover` is active

```bash
python main.py --target 192.168.1.0/24 --discover --ports 22,80,443
```

**Workflow:**

1. `main.py` detects that `--discover` is enabled and the target is a CIDR range
2. Calls `discover_hosts()` to find active hosts
3. Runs port scans **only** against the discovered hosts
4. Generates one output file per host (e.g., `scan_192_168_1_1.html`)

### When `--discover` is ignored

The `--discover` flag is **silently ignored** when the target is a single IP address or hostname, since discovery is only meaningful for network ranges.

---

## 💡 Usage Examples

### Basic LAN discovery

```bash
python main.py --target 192.168.1.0/24 --discover --ports 22,80
```

### Discovery with SYN scan (requires sudo)

```bash
sudo $(pwd)/.venv/bin/python main.py \
    --target 10.0.0.0/24 \
    --discover \
    --ports 1-1024 \
    --scan-type syn
```

### Quick reference

| Scenario | Discovery Method | Scan Type |
|----------|-----------------|-----------|
| LAN + root | ARP sweep | SYN scan |
| LAN + no root | ICMP ping | TCP connect |
| Remote network | ICMP ping | TCP connect |
| Single host | Skipped | TCP connect / SYN |
