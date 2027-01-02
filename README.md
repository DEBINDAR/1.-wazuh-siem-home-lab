# Wazuh 5.0 SIEM & XDR Home Lab

## Overview
Deployed and configured a multi-endpoint **Wazuh 5.0.0** Security Information and Event Management (SIEM) and Extended Detection and Response (XDR) home lab on **Ubuntu 24.04 LTS** inside VMware to practice L1 SOC monitoring, log analysis, vulnerability management, and alert triage.

## Lab Architecture
* **SIEM Server & Linux Endpoint:** Ubuntu 24.04 LTS (`davidserver`, `10.0.0.130`) running Wazuh Manager, Wazuh Indexer, Wazuh Dashboard, and Wazuh Agent v5.0.0.
* **Windows Monitored Endpoint:** Windows 11 (`windows-11-host`, Agent ID `002`) running Wazuh Agent v5.0.0.
* **Attack Simulation Node:** Kali Linux VM on the same virtual network.

## Phase 1: Ubuntu Server Deployment & Baseline Monitoring
* **Endpoint Enrollment & Telemetry:** Enrolled `davidserver` using token-based authentication and verified active heartbeat and package inventory tracking (1,640 packages inventoried).
* **File Integrity Monitoring (FIM):** Monitored 7,021 critical system files and detected real-time modifications in `/etc/group`, `/etc/gshadow`, and `systemd` service units during agent deployment.
* **Vulnerability Detection:** Identified 232 Critical and 866 High package vulnerabilities across the Linux host for patch prioritization.
* **Security Configuration Assessment (SCA):** Audited the endpoint against the **CIS Ubuntu Linux 24.04 LTS Benchmark** (109 passed checks, 117 failed checks, 48.23% baseline compliance score).

### Ubuntu Dashboard Screenshots
![Wazuh Overview Dashboard](Dashboard_1.png)
![Endpoint Security and FIM](Dashboard_2.png)
![Agent Telemetry and Vulnerabilities](Dashboard_3.png)

## Phase 2: Windows 11 Endpoint & Live Alert Triage
* **Windows Agent Enrollment:** Deployed Wazuh Agent v5.0.0 on Windows 11 (`windows-11-host`), verified TLS certificate bootstrapping over HTTPS (`10.0.0.130:1517`), and audited installed software (2 Critical, 30 High CVEs) against the **CIS Microsoft Windows 11 Enterprise Benchmark v3.0.0** (125 passed, 348 failed, 26.427% baseline score).
* **Authentication Failure Simulation & Triage:** Simulated a local logon failure via `runas` (`Event ID 4625`, `SubStatus 0xc0000064`) and investigated the parsed JSON telemetry in Wazuh Threat Hunting, confirming automated MITRE ATT&CK mapping to **Brute Force (`T1110`)** and **Valid Accounts (`T1078`)** alongside PCI DSS `10.2.1.4` and HIPAA compliance tags.

### Windows 11 Telemetry & MITRE ATT&CK Detection
![Windows 11 Agent Dashboard](End_points_1.png)
![Failed Logon MITRE Detection](End_points_2.png)
