# 🛡️ Architecture & Sequence Diagram: Automated Vulnerability Scanner

This document illustrates the complete lifecycle of a scan request within the application. It details how the different modules interact, from the user's initial input to the generation of the final vulnerability report.

## 1. Sequence Diagram (UML)

The following diagram shows the data flow and the conditional branches (based on user choices) across the four main phases of the scan.

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant CLI as cli.py (Interface)
    participant Core as core.py (Scan Engine)
    participant Vuln as vuln_analyzer.py (Analyzer)
    participant API as NIST NVD (External API)
    participant Out as output.py (Report Generator)

    User->>CLI: Runs `python cli.py`
    activate CLI
    CLI-->>User: Prompts for Options (Target, Speed, Banners, Vulns, Format)
    User->>CLI: Validates choices
    
    %% --- NETWORK SCAN PHASE ---
    CLI->>Core: start_scan(ip, ports, speed)
    activate Core
    
    loop For each scanned port
        Core->>Core: SYN Scan (Scapy)
        alt Port Open
            opt If "Banners/Services" option = YES
                Core->>Core: Banner Grabbing (Socket)
            end
            Core-->>CLI: Returns {port: 21, state: open, banner: "vsftpd 2.3.4"}
        else Port Closed/Filtered
            Core-->>CLI: Returns {port: x, state: closed}
        end
    end
    deactivate Core

    %% --- VULNERABILITY ANALYSIS PHASE ---
    opt If "Search vulnerabilities" option = YES
        loop For each open port with a banner
            CLI->>Vuln: analyze_vulnerabilities(banner)
            activate Vuln
            
            Vuln->>Vuln: parse_banner() : Clean & Extract
            
            alt Parsing successful (Software + Version found)
                Note over Vuln, API: 1.5s Pause (NIST anti-ban protection / Rate Limiting)
                Vuln->>API: GET /rest/json/cves/2.0?keywordSearch=...
                activate API
                API-->>Vuln: JSON Response (Raw CVE data)
                deactivate API
                
                Vuln->>Vuln: Filter by severity (CVSS >= 7.0)
                Vuln-->>CLI: Returns List of critical vulnerabilities
            else Parsing failed (e.g., Telnet without version)
                Vuln-->>CLI: Returns empty list []
            end
            deactivate Vuln
        end
    end

    %% --- REPORT GENERATION PHASE ---
    CLI->>Out: generate_report(complete_data, format)
    activate Out
    
    alt If format chosen = HTML
        Out->>Out: Inject into HTML/CSS template
        Out-->>CLI: Saves 'scan_results.html' file
    else If format chosen = Terminal
        Out->>Out: Text formatting with ANSI color codes
        Out-->>CLI: Direct console output
    end
    deactivate Out

    CLI-->>User: Scan completed successfully!
    deactivate CLI
```

2. Step-by-Step Legend
This section breaks down the diagram's exact numbering (Steps 1 to 21) into four distinct operational phases, explaining exactly what happens under the hood.

🟢 Phase 1: Initialization & Configuration (Steps 1 to 3)
This is where cli.py acts as the orchestrator, gathering user requirements.

Step 1: The user executes the program via the terminal.

Step 2: The CLI prompts the user to define the rules of engagement (Target IP, Scan profile/speed, Vulnerability detection toggle, Output format).

Step 3: The user submits and validates their choices. The CLI locks in the configuration.

🔵 Phase 2: The Network Scan (Steps 4 to 8)
The application physically interacts with the target machine. Steps 5 through 8 loop for every port defined in the user's chosen profile.

Step 4: The CLI triggers the scanning engine (core.py) with the user's parameters.

Step 5: The script sends a stealthy TCP SYN packet using Scapy to check if the port is open.

Step 6 (Optional): If the port is open AND the user enabled banner grabbing, the script opens a full socket connection to capture the server's welcome message.

Step 7: If the port is open, core.py returns a success dictionary back to the CLI containing the port number, state, and captured banner.

Step 8: If the port is closed or filtered, it simply returns the closed state without a banner.

🟠 Phase 3: Vulnerability Analysis (Steps 9 to 15)
The core of the NIST integration. This loop only triggers if the user requested vulnerability scanning and a valid banner was captured.

Step 9: The CLI sends the raw banner text to the vuln_analyzer.py module.

Step 10: The analyzer cleans the string using Regular Expressions (Regex) to isolate the software name and version.

Step 11: If parsing succeeds, the script forces a 1.5-second delay (to avoid IP bans), then sends an HTTP GET request to the US Government's database (NIST NVD).

Step 12: The NIST API replies with a large JSON payload containing the history of all known flaws for that software.

Step 13: The analyzer filters the JSON data, extracting the CVSS severity scores and discarding anything below a 7.0/10 (High/Critical only).

Step 14: A clean, sorted list of critical vulnerabilities (CVEs) is returned to the CLI.

Step 15: If the banner parsing failed (e.g., Telnet service returning no version), the analyzer returns an empty list to the CLI to save time and API calls.

🟣 Phase 4: Report Generation (Steps 16 to 21)
The scan is complete; the data must now be presented clearly to the user.

Step 16: The CLI sends all gathered data (ports, states, banners, CVEs) to the output.py module.

Step 17 (HTML Route): If HTML was selected, the data is injected into a pre-designed HTML/CSS template.

Step 18: A physical scan_results.html file is created and saved to the hard drive, then control is returned to the CLI.

Step 19 (Terminal Route): If Terminal was selected, the data is formatted using ANSI color tags (green for open, red for vulnerable).

Step 20: The formatted text is printed directly into the console.

Step 21: The CLI announces the end of the program and returns terminal access to the user.