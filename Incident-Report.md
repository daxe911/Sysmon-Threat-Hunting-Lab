# Security Incident Report

**Incident ID:** IR-SIM-2025-001
**Date:** November 22, 2025
**Severity:** Medium (Suspicious Lateral Movement)
**Status:** Closed / Simulation

---

## 1. Executive Summary
A suspicious network connection was detected originating from a user workstation towards an internal server via port 22 (SSH). The activity was initiated via command line using the native OpenSSH client. This behavior is anomalous for the user's standard role and indicates potential lateral movement or unauthorized access attempts using "Living off the Land" binaries.

## 2. Scope & Entities

| Entity | Details |
| :--- | :--- |
| **Source Host** | Workstation-01 (IP: `[SOURCE_IP]`) |
| **Compromised Account** | `CORP\[USER_ACCOUNT]` |
| **Target Destination** | Internal-Server (IP: `[TARGET_IP]`) |
| **Protocol** | TCP / 22 (SSH) |

## 3. Technical Analysis & Timeline

The investigation relied on Sysmon operational logs. The following sequence of events was reconstructed based on timestamp and ProcessGUID correlation:

### Phase 1: Execution (T1059.001)
* **Time:** 22:31:30
* **Event:** Process Create (ID 1)
* **Details:** User initiated a PowerShell session.
* **ProcessGUID:** `{ed588bf4-e842-6920-d807-000000004400}`

### Phase 2: Suspicious Command (T1570)
* **Time:** 22:31:50
* **Event:** Process Create (ID 1)
* **Image:** `C:\Windows\System32\OpenSSH\ssh.exe`
* **Command Line:** `"C:\Windows\System32\OpenSSH\ssh.exe" -l [USER] [TARGET_IP]`
* **Analysis:** The attacker explicitly used the `-l` flag to specify the target username, attempting to authenticate to the remote server. This command was executed directly from the PowerShell session identified in Phase 1.

### Phase 3: Network Connection (T1021.004)
* **Time:** 22:31:50
* **Event:** Network Connection (ID 3)
* **Destination:** `[TARGET_IP]` port 22
* **Correlation:** The **ProcessGUID** `{ed588bf4-e856-6920-d907-000000004400}` matches exactly with the `ssh.exe` process spawned in Phase 2. This creates a definitive link between the execution of the binary and the outbound network traffic, ruling out background noise.

## 4. Recommendations

1.  **Containment:** Isolate the source workstation `[SOURCE_IP]` from the network immediately to prevent further lateral movement.
2.  **Investigation:** Review authentication logs on the Target Server `[TARGET_IP]` to determine if the login attempt was successful.
3.  **Hardening:** Restrict SSH access to authorized administrator workstations only via Firewall rules.
4.  **Monitoring:** Implement a SIEM alert for `ssh.exe` execution from non-IT subnets to detect future attempts.

---
*Note: Sensitive data (IP addresses and Usernames) has been redacted in this report for security and privacy.*