# GspTech Network Architecture

## Overview

The GspTech homelab is a multi-device environment designed for cybersecurity training, infrastructure management and security monitoring.

## Network Infrastructure

The physical network follows this topology:

```text
Internet
   |
ISP Router
   |
Eero Mesh
   |
WatchGuard Firebox T40
   |
Netgear GS108Ev4 Managed Switch
   |
   +-- Four-node Proxmox VE cluster
   +-- Raspberry Pi Zero 2 W – Pi-hole DNS
   +-- Raspberry Pi Zero 2 W – Network Discovery
   +-- Windows and Linux endpoints
   +-- Wireless and IoT devices
```

## Security and Monitoring Components

| Component | Function |
|---|---|
| WatchGuard T40 | Firewall and network security |
| Wazuh SIEM | Centralised security monitoring |
| Raspberry Pi Zero 2 W | Network discovery and Wazuh agent |
| Raspberry Pi Zero 2 W | Pi-hole DNS and ad blocking |
| Proxmox VE | Virtualisation platform |
| Netgear GS108Ev4 | Managed network switching |
| Eero | Home wireless networking |

## Pi-hole DNS Protection

A dedicated Raspberry Pi Zero 2 W runs Pi-hole, providing:

- DNS-based advertisement blocking.
- Tracker blocking.
- Domain filtering.
- Network-wide DNS protection.

## Wazuh Monitoring

The Wazuh manager collects security events from integrated endpoints and the network discovery sensor.

## Project Goals

- Improve network visibility.
- Maintain an accurate asset inventory.
- Monitor endpoint security events.
- Develop and test custom detection rules.
- Practise security investigation and incident response.

**Project:** GspTech SOC Lab  
**Status:** Active development
