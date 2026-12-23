# GspTech SOC Lab
### Hands-on Cybersecurity | Security Operations | Threat Detection

Welcome to the **GspTech SOC Lab**, a practical cybersecurity homelab built to develop hands-on experience in Security Information and Event Management (SIEM), network monitoring, endpoint security and threat detection.

This project documents the design, implementation, testing and continuous improvement of a home-based Security Operations Centre.

My objective is to develop practical skills relevant to **Junior SOC Analyst and IT Support roles** through real-world-style lab exercises.

---

## 1. Project Objectives

- Centralise security event monitoring using Wazuh SIEM.
- Monitor Windows and Linux endpoints.
- Discover and identify network-connected devices.
- Develop custom security detection rules and decoders.
- Investigate authentication events and suspicious activity.
- Practise alert analysis, troubleshooting and incident documentation.

## 2. Infrastructure & Architecture

The lab uses a Proxmox virtualisation environment, dedicated network equipment and a Raspberry Pi monitoring sensor.

**Network topology:**

```text
Internet
   |
ISP Router
   |
Eero
   |
WatchGuard Firebox T40
   |
Netgear GS108Ev4 Managed Switch
   |
   +-- Proxmox VE Cluster
   |     +-- Windows VMs
   |     +-- Linux VMs
   |     +-- Wazuh Server
   |
   +-- Raspberry Pi Zero 2 W
   |     +-- Network Discovery
   |     +-- Asset Inventory
   |     +-- Wazuh Agent
   |
   +-- Other Home Network Devices
```

## 3. Technology Stack

| Technology | Purpose |
|---|---|
| Wazuh SIEM | Centralised security monitoring |
| Proxmox VE | Virtualisation infrastructure |
| Raspberry Pi Zero 2 W | Network discovery sensor |
| Windows 10 / Windows Server | Endpoint security monitoring |
| Linux | Server administration |
| WatchGuard Firebox T40 | Network firewall |
| ARP Scan | Network device discovery |
| Netgear GS108Ev4 | Managed network switching |

## 4. Implemented Security Projects

### Wazuh SIEM Deployment
- Deployed Wazuh SIEM.
- Integrated Windows and Linux agents.
- Configured centralised security event collection.
- Developed security monitoring dashboards.

### Network Discovery & Asset Inventory
- Configured Raspberry Pi Zero 2 W as a network sensor.
- Implemented automated ARP scanning.
- Created a device inventory using IP and MAC addresses.
- Developed scripts for device identification and inventory updates.
- Scheduled recurring discovery and inventory scans.

### Custom Detection Engineering
- Created custom Wazuh decoders.
- Developed a custom rule for network discovery events.
- Tested alert generation and log ingestion.
- Added device identity information to security events.

## 5. Current Learning & Development

Current areas of practical development:

- Windows authentication monitoring.
- Failed logon investigation (Windows Event ID 4625).
- Security event analysis.
- Alert triage and investigation.
- Incident documentation and response procedures.

## 6. Project Roadmap

- [x] Deploy Wazuh SIEM.
- [x] Integrate Windows and Linux agents.
- [x] Configure Raspberry Pi network discovery.
- [x] Implement automated device inventory.
- [x] Develop custom Wazuh decoder and detection rule.
- [x] Build SOC monitoring dashboards.
- [ ] Complete Windows failed-login detection testing.
- [ ] Document practical security investigations.
- [ ] Integrate network intrusion detection.
- [ ] Explore security automation.

## 7. Skills Demonstrated

- SIEM deployment and administration
- Security event monitoring
- Network discovery and asset management

---

## Network Architecture

![GspTech SOC Lab Architecture](Architecture/cyber12.png)
- Windows and Linux administration
- Log analysis and troubleshooting
- Custom detection rules
- Virtualisation and infrastructure management
- Technical documentation

## 8. Project Status

**Status: Active Development**

GspTech is an ongoing personal learning project. New security monitoring capabilities, detection techniques and investigation exercises will be documented as they are implemented and tested.

---

**GspTech Labs | Building practical cybersecurity skills through hands-on learning.**
