# SOC Case Study: Successful Remote NTLM Authentication

**Project:** GspTech SOC Lab  
**Date:** 1 January 2027  
**SIEM:** Wazuh  
**Source:** Proxmox node pve1  
**Destination:** Windows endpoint THE-MOTHERSHIP

## 1. Incident Overview

Wazuh generated an alert reporting successful remote NTLM authentication involving the account `pve-storage`, with a possible Pass-the-Hash technique.

The objective was to investigate the authentication and determine whether it represented legitimate administrative activity or suspicious access.

## 2. Initial Alert Details

| Field | Value |
|---|---|
| Alert | Successful Remote Logon Detected |
| Account | pve-storage |
| Source IP | 192.168.*.**|
| Source hostname | pve1 |
| Destination IP | 192.168.*.**|
| Destination | THE-MOTHERSHIP |
| Authentication | NTLM |

## 3. Investigation

### Step 1 – Identify the source device

Used ARP to identify the source IP address.

```powershell
arp -a 192.168.*.**
```

The source was identified as a Proxmox node.

### Step 2 – Investigate Windows Event ID 4624

Retrieved the successful logon event from Windows Security logs.

**Findings:**

- Event ID: 4624
- Account: pve-storage
- Workstation: pve1
- Source IP: 192.168.*.**
- Logon Type: 3
- Logon Process: NtLmSsp
- Authentication Package: NTLM
- NTLM version: NTLMv2

Logon Type 3 indicates network authentication rather than an interactive RDP login.

### Step 3 – SMB session correlation

Executed:

```powershell
Get-SmbSession | Format-Table ClientComputerName, ClientUserName, NumOpens, SecondsIdle -AutoSize
```

Observed:

| Field | Result |
|---|---|
| Client IP | 192.168.*.** |
| Client account | THE-MOTHERSHIP\pve-storage |
| Open files | 0 |
| Idle seconds | 112 |

The SMB session matched the source IP and account identified in the Windows Security event.

## 4. Analysis

The evidence strongly supports legitimate Proxmox-to-Windows SMB authentication associated with storage administration.

The Logon Type 3 indicates network authentication, consistent with SMB access.

The available evidence does not establish that a Pass-the-Hash attack occurred.

## 5. Root Cause Assessment

**Most likely explanation:** Legitimate Proxmox storage administration involving SMB/CIFS network authentication.

The exact storage operation was not independently established.

## 6. Incident Classification

**Provisional classification:** Benign administrative activity.

**Assessment:** Possible false-positive detection.

**Recommended actions:**

- Retain the Wazuh detection rule.
- Monitor unexpected authentication sources.
- Review NTLM authentication activity.
- Avoid blanket exclusions for SMB or NTLM.
- Document expected storage account behaviour.

## 7. Skills Demonstrated

- Wazuh SIEM monitoring.
- Windows Event Log analysis.
- Event ID 4624 investigation.
- NTLMv2 authentication analysis.
- SMB session investigation.
- Network source identification.
- Event correlation.
- Incident classification.
- Security documentation.

## 8. Conclusion

This investigation demonstrates the importance of validating SIEM alerts against endpoint evidence.

By correlating Wazuh alerts, Windows Security logs and SMB session information, I established a strong explanation for the remote authentication event.

A security alert is an indicator requiring investigation, not automatic proof of an attack.

**GspTech SOC Lab – Practical Security Monitoring and Incident Investigation.**

## 9. Investigation Evidence

### Evidence 1 – Wazuh Security Alert

![Wazuh alert](evidence/screenshots/01-wazuh-alert.png)

### Evidence 2 – Windows Security Event ID 4624

![Windows Event 4624](evidence/screenshots/02-windows-event-4624.png)

### Evidence 3 – Windows SMB Session

![SMB session](evidence/screenshots/03-smb-session.png)
