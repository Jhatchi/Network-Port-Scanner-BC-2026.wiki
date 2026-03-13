# 🛡️ Architecture & Sequence Diagram: Automated Vulnerability Scanner

This document illustrates the complete lifecycle of a scan request within the application. It details how the different modules interact, from the user's initial input to the generation of the final vulnerability report.

## 1. Sequence Diagram (UML)

The following diagram shows the data flow and the conditional branches (based on user choices) across the four main phases of the scan.

```mermaid
sequenceDiagram
    autonumber
    actor User as User
    participant CLI as cli.py
    participant Main as main.py
    participant Disc as discovery.py
    participant Scan as scanner.py
    participant Vuln as vuln_analyzer.py
    participant NVD as NVD API (NIST)
    participant Out as output.py

    User->>CLI: Executes `python cli.py`
    CLI->>User: Asks questions (Target, Profile, Speed...)
    User-->>CLI: Enters choices
    CLI->>Main: run_scan(compiled arguments)

    Main->>Scan: resolve_target(target)
    Scan-->>Main: Returns resolved IP

    opt If network discovery is enabled (--discover)
        Main->>Disc: discover_hosts(target, timeout)
        Note over Disc: ARP Sweep or ICMP Ping
        Disc-->>Main: Returns list of active hosts
    end

    loop For each active host
        Main->>Scan: scan_range_threaded(target, ports, scan_fn...)
        Note over Scan: TCP Connect or SYN Scan
        Scan-->>Main: Raw dictionary (port: status)

        opt If OS detection is enabled
            Main->>Scan: detect_os(target)
            Scan-->>Main: Guessed OS (e.g., Linux/Unix)
        end

        loop For each scanned port
            Main->>Scan: get_service_name(port)

            opt If port is "open"
                Main->>Scan: grab_banner() / detect_service_version()
                Scan-->>Main: Returns banner and version

                opt If vulnerability search is enabled
                    Main->>Vuln: analyze_vulnerabilities(banner/version)
                    Vuln->>NVD: HTTP Request (CVE Search)
                    NVD-->>Vuln: JSON Response (Vulnerabilities)
                    Vuln-->>Main: List of critical flaws (CVSS >= 7.0)
                end
            end

            opt If port is "filtered" and firewall detection is enabled
                Main->>Scan: detect_firewall(target, port)
                Scan-->>Main: Filtering type (silent / active)
            end
        end
    end

    Main->>Out: print_summary(all_results, elapsed_time)
    Main->>Out: write_output(all_results, chosen_format)
    Note over Out: File creation (HTML, JSON, CSV, TXT, XML)
    Out-->>Main: File saved
    Main-->>CLI: Returns success code (0)
    CLI-->>User: Displays "Results saved"
```

## 2. Step-by-Step Legend

This section breaks down the diagram's exact numbering into four distinct operational phases, explaining exactly what happens under the hood.

### 🟢 Phase 1: Initialization & Configuration (Steps 1 to 3)

This is where `cli.py` acts as the orchestrator, gathering user requirements.

**Step 1:** The user executes the program via the terminal.

**Step 2:** The CLI prompts the user to define the rules of engagement (Target IP, Scan profile/speed, Vulnerability detection toggle, Output format).

**Step 3:** The user submits and validates their choices. The CLI locks in the configuration.

### 🔵 Phase 2: The Network Scan (Steps 4 to 8)

The application physically interacts with the target machine. Steps 5 through 8 loop for every port defined in the user's chosen profile.

**Step 4:** The CLI triggers the scanning engine (`scanner.py`) with the user's parameters.

**Step 5:** The script sends a TCP SYN packet (stealth mode) or a full TCP connection (connect mode) to check if the port is open.

**Step 6 (Optional):** If the port is open AND the user enabled banner grabbing, the script opens a full socket connection to capture the server's welcome message.

**Step 7:** If the port is open, `scanner.py` returns a success dictionary back to `main.py` containing the port number, state, and captured banner.

**Step 8:** If the port is closed or filtered, it simply returns the closed state without a banner.

### 🟠 Phase 3: Vulnerability Analysis (Steps 9 to 15)

The core of the NIST integration. This loop only triggers if the user requested vulnerability scanning and a valid banner was captured.

**Step 9:** `main.py` sends the raw banner text to the `vuln_analyzer.py` module.

**Step 10:** The analyzer cleans the string using Regular Expressions (Regex) to isolate the software name and version.

**Step 11:** If parsing succeeds, the script forces a 1.5-second delay (to avoid IP bans), then sends an HTTP GET request to the US Government's database (NIST NVD).

**Step 12:** The NIST API replies with a large JSON payload containing the history of all known flaws for that software.

**Step 13:** The analyzer filters the JSON data, extracting the CVSS severity scores and discarding anything below a 7.0/10 (High/Critical only).

**Step 14:** A clean, sorted list of critical vulnerabilities (CVEs) is returned to `main.py`.

**Step 15:** If the banner parsing failed (e.g., Telnet service returning no version), the analyzer returns an empty list to save time and API calls.

### 🟣 Phase 4: Report Generation (Steps 16 to 21)

The scan is complete; the data must now be presented clearly to the user.

**Step 16:** `main.py` sends all gathered data (ports, states, banners, CVEs) to the `output.py` module.

**Step 17 (HTML Route):** If HTML was selected, the data is injected into a pre-designed HTML/CSS template with color-coded rows and CVE tooltip badges.

**Step 18:** A physical `scan_results.html` file is created and saved to the hard drive, then control is returned to `main.py`.

**Step 19 (Terminal Route):** The scan summary statistics are displayed in the terminal via `print_summary()`.

**Step 20:** The formatted text is printed directly into the console.

**Step 21:** `main.py` announces the end of the program and returns terminal access to the user.

---

## 3. Module Dependency Map

```
cli.py ──────────> main.py ──────────> scanner.py
                     │                     │
                     │                     ├── scan_port_connect()
                     │                     ├── scan_port_syn()
                     │                     ├── scan_range_threaded()
                     │                     ├── get_service_name()
                     │                     ├── grab_banner()
                     │                     ├── detect_service_version()
                     │                     ├── detect_os()
                     │                     ├── detect_firewall()
                     │                     └── resolve_target()
                     │
                     ├──────────> discovery.py
                     │                 ├── discover_hosts()
                     │                 ├── _arp_sweep()
                     │                 └── _icmp_sweep()
                     │
                     ├──────────> vuln_analyzer.py
                     │                 ├── parse_banner()
                     │                 └── analyze_vulnerabilities()
                     │
                     └──────────> output.py
                                      ├── write_output()
                                      ├── print_summary()
                                      ├── _write_txt()
                                      ├── _write_json()
                                      ├── _write_csv()
                                      ├── _write_html()
                                      └── _write_xml()
```
