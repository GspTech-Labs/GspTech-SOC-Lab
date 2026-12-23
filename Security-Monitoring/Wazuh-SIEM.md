# GspTech SOC – Wazuh SIEM

## 1. Project Overview

Wazuh is the central Security Information and Event Management (SIEM) platform used in the GspTech Security Operations Centre homelab.

The objective is to collect, analyse and investigate security events from Windows and Linux endpoints, helping develop practical skills relevant to a Junior SOC Analyst role.

## 2. Technology Stack

| Component | Purpose |
|---|---|
| Wazuh SIEM | Centralised security monitoring and log analysis |
| Proxmox VE | Virtualisation infrastructure |
| Windows 10 | Endpoint security monitoring |
| Windows Server 2025 | Server security monitoring |
| Ubuntu Linux | Linux endpoint monitoring |
| Raspberry Pi Zero 2 W | Network discovery and monitoring |
| Pi-hole | DNS filtering and ad blocking |

## 3. Wazuh Agent Deployment

The lab uses Wazuh agents to forward endpoint security information to the central Wazuh manager.

Connected agents include:

- Windows user workstation
- Windows Server
- Ubuntu Linux
- CasaOS server
- Raspberry Pi network sensor
- Pi-hole device

The agents collect security events and system information for centralised analysis.

## 4. Windows Security Monitoring

Windows endpoints are configured to collect events from:

- Application logs
- Security logs
- System logs

Windows auditing is configured to monitor successful and failed logon activity.

The lab includes testing with a dedicated local account named `SOC-Test`.

## 5. Network Discovery and Detection

A Raspberry Pi Zero 2 W runs an automated network discovery script using ARP scanning.

The monitoring system:

- Discovers devices on the local network.
- Records IP and MAC addresses.
- Maintains a device inventory.
- Identifies newly discovered devices.
- Sends discovery events to Wazuh.

A custom Wazuh decoder and detection rule were created for GspTech network discovery events.

**Custom detection rule:** `100200`

**Alert description:** GspTech SOC – New network device detected.

## 6. Custom Detection Engineering

The project includes practical experience with:

- Custom Wazuh decoders.
- Regular-expression log parsing.
- Custom detection rules.
- Event field extraction.
- Alert severity configuration.
- Rule testing using Wazuh Logtest.

The custom decoder extracts device IP, MAC address, device name, device type and Proxmox node information.

## 7. Security Monitoring Dashboard

The Wazuh dashboard is used to review:

- Total security events.
- Authentication successes and failures.
- Endpoint activity.
- Security alert severity.
- Network discovery events.
- Agent status.

The GspTech SOC dashboard provides a central view of network security monitoring.

## 8. Skills Demonstrated

- SIEM deployment and administration.
- Windows and Linux log monitoring.
- Endpoint security monitoring.
- Network discovery and asset inventory.
- Security event analysis.
- Custom detection engineering.
- Log parsing and troubleshooting.
- Basic security investigation.
- Technical documentation.

## 9. Project Status

**Status: Active Development**

GspTech is an ongoing cybersecurity homelab project.

Further work will include authentication investigation exercises, improved detection rules, firewall log analysis and security incident documentation.

---

**GspTech Labs | Practical Cybersecurity | Security Operations | Continuous Learning**
