# Sysmon Threat Hunting & EDR Simulation Lab

## Project Overview
This project demonstrates a practical implementation of an Endpoint Detection and Response (EDR) capability using **Sysmon** in a Windows environment. The objective was to simulate a **Lateral Movement** attack vector, detect it using custom XML configurations, and perform root cause analysis on the generated logs.

## Tools & Technologies
* **System Monitor (Sysmon) v15:** For granular system activity logging.
* **Windows Event Viewer:** For log parsing and analysis.
* **XML Configuration:** Custom filtering logic to reduce noise and target TTPs.
* **OpenSSH & PowerShell:** Used to simulate attacker behavior (Living off the Land).

## Simulation Scenario: "The SSH Lateral Move"
The goal was to detect an internal user attempting to pivot to a sensitive server using authorized system tools (Living off the Land binaries).

1.  **Baseline:** Configured Sysmon to filter common browser noise (Edge/Chrome) while strictly monitoring SSH activity.
2.  **Execution:** Simulated a compromised user executing `ssh.exe` via PowerShell to connect to an internal server.
3.  **Detection:** Captured the full kill chain: Process Creation (ID 1) -> Network Connection (ID 3) -> Correlated via ProcessGUID.

## Evidence & Analysis

### Phase 1: Execution (Event ID 1)
The attacker executed the SSH client with a specific target flag. Note the correlation between the command line arguments and the ProcessGUID.
![Execution Evidence](Evidence1.png)

### Phase 2: Network Connection (Event ID 3)
The network connection confirms the attempt. The **ProcessGUID** matches exactly with the execution event above, confirming the source.
![Network Evidence](Evidence2.png)

## Repository Contents
* `Incident-Report.md`: A professional SOC-style report detailing the findings and analysis.
* `sysmon-config-snippet.xml`: The custom XML rule logic used to detect the specific threat.

---
*Note: All sensitive data (IPs, Usernames) in the attached evidence has been sanitized for privacy and security best practices.*
