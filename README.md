# GspTech SOC Lab

**Hands-on Cybersecurity | Security Operations | SIEM | Threat Detection**

## Overview

GspTech SOC Lab is a practical cybersecurity homelab project designed to develop hands-on skills in security monitoring, endpoint monitoring, log analysis and incident investigation.

The lab uses Wazuh SIEM to collect and analyse security events from Windows and Linux systems, helping identify suspicious activity and investigate security alerts.

This project documents practical exercises, technical configurations and security investigations carried out in an authorised home lab environment.

## Lab Architecture

The infrastructure is built using a Proxmox VE virtualisation environment, Windows Server 2025, Windows and Linux endpoints, and network monitoring devices.

**Main components:**
- Proxmox VE virtualisation cluster
- Wazuh SIEM manager
- Windows Server 2025
- Windows endpoints
- Linux endpoints
- Raspberry Pi network sensor
- WatchGuard Firebox T40 firewall
- Netgear managed switch

## Technology Stack

| Technology | Purpose |
|---|---|
| Wazuh SIEM | Security monitoring and alert analysis |
| Proxmox VE | Virtualisation and lab infrastructure |
| Windows Server 2025 | Server administration and security event monitoring |
| Windows | Endpoint monitoring and event logging |
| Linux | Server administration and monitoring |
| Raspberry Pi | Lightweight network sensor |
| WatchGuard | Firewall and network security |
| ARP Scan | Network discovery and asset identification |

## Security Investigations

### INC-001 – Windows Failed Logon

**Objective:** Investigate unsuccessful Windows authentication attempts.

- Generated controlled failed logon events.
- Analysed Windows Security Event ID 4625.
- Identified relevant authentication details.
- Reviewed the corresponding Wazuh alert.
- Documented the investigation and findings.

### INC-002 – Multiple Failed Logon Attempts

**Objective:** Explore how repeated authentication failures can be monitored.

- Generated controlled failed logon attempts.
- Monitored Windows security events through Wazuh.
- Reviewed alert activity and detection rules.
- Explored brute-force detection thresholds.

*Note: The configured threshold alert was not confirmed as triggered during this exercise.*

## Skills Demonstrated

- Wazuh SIEM installation and configuration
- Windows Server 2025 administration fundamentals
- Security event monitoring
- Windows event log analysis
- Linux administration fundamentals
- Endpoint security monitoring
- Security alert investigation
- Network discovery
- Proxmox virtualisation
- Technical documentation
- Cybersecurity lab testing

## Project Roadmap

- [x] Set up Proxmox VE lab infrastructure.
- [x] Deploy and configure Wazuh SIEM.
- [x] Connect Windows and Linux monitoring agents.
- [x] Investigate Windows failed logon events.
- [x] Perform multiple failed logon testing.
- [ ] Expand security detection and investigation scenarios.
- [ ] Improve monitoring dashboards and documentation.

## Future Projects

### Project 2 – Active Directory Security Monitoring

A separate project will focus on Windows Server 2025 and Active Directory, including:

- Active Directory domain services.
- User and group management.
- Security event monitoring.
- Privileged account monitoring.
- Wazuh integration and incident investigation.

## Authorised Testing Disclaimer

All security testing documented in this repository was performed within my own authorised homelab environment for educational and professional development purposes.

No unauthorised systems or networks were targeted.

## Portfolio

GitHub: https://github.com/GspTech-Labs/GspTech-SOC-Lab

**GspTech – Building practical IT infrastructure and cybersecurity skills.**
