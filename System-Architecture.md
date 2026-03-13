# 🛡️ Architecture & Sequence Diagram: Automated Vulnerability Scanner

This document illustrates the complete lifecycle of a scan request within the application. It details how the different modules interact, from the user's initial input to the generation of the final vulnerability report.

## 1. Sequence Diagram (UML)

The following diagram shows the data flow and the conditional branches (based on user choices) across the four main phases of the scan.

```mermaid
sequenceDiagram
    autonumber
    actor User as Utilisateur
    participant CLI as cli.py
    participant Main as main.py
    participant Disc as discovery.py
    participant Scan as scanner.py
    participant Vuln as vuln_analyzer.py
    participant NVD as API NVD (NIST)
    participant Out as output.py

    User->>CLI: Exécute `python cli.py`
    CLI->>User: Pose les questions (Cible, Profil, Vitesse...)
    User-->>CLI: Saisit ses choix
    CLI->>Main: run_scan(arguments compilés)
    
    Main->>Scan: resoudre_cible(target)
    Scan-->>Main: Retourne l'IP résolue

    opt Si la découverte réseau est activée (--discover)
        Main->>Disc: discover_hosts(target, timeout)
        Note over Disc: ARP Sweep ou ICMP Ping
        Disc-->>Main: Retourne la liste des hôtes actifs
    end

    loop Pour chaque hôte actif
        Main->>Scan: scan_range_threaded(target, ports, scan_fn...)
        Note over Scan: Scan TCP Connect ou SYN Scan
        Scan-->>Main: Dictionnaire brut (port: statut)

        opt Si détection de l'OS activée
            Main->>Scan: detect_os(target)
            Scan-->>Main: OS deviné (ex: Linux/Unix)
        end

        loop Pour chaque port scanné
            Main->>Scan: get_service_name(port)
            
            opt Si port "open"
                Main->>Scan: grab_banner() / detect_service_version()
                Scan-->>Main: Retourne la bannière et la version
                
                opt Si recherche de vulnérabilités activée
                    Main->>Vuln: analyze_vulnerabilities(banner/version)
                    Vuln->>NVD: Requête HTTP (Recherche CVE)
                    NVD-->>Vuln: Réponse JSON (Vulnerabilités)
                    Vuln-->>Main: Liste des failles critiques (CVSS >= 7.0)
                end
            end

            opt Si port "filtered" et détection pare-feu activée
                Main->>Scan: detect_firewall(target, port)
                Scan-->>Main: Type de filtrage (silent / active)
            end
        end
    end

    Main->>Out: print_summary(all_results, elapsed_time)
    Main->>Out: write_output(all_results, format_choisi)
    Note over Out: Création du fichier (HTML, JSON, CSV, TXT, XML)
    Out-->>Main: Fichier sauvegardé
    Main-->>CLI: Retourne le code de succès (0)
    CLI-->>User: Affiche "Résultats sauvegardés"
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