# GspTech SOC Investigation 001 – Windows Failed Logon

## 1. Incident Overview

| Field | Details |
|---|---|
| Incident ID | INC-001 |
| Date | 23 December 2026 |
| System | Windows endpoint |
| Hostname | DESKTOP-TCS0DP3 |
| Wazuh Agent | Window-user-lab (011) |
| Event ID | 4625 |
| Wazuh Rule ID | 60122 |
| Wazuh Severity | Level 5 |
| Status | Investigated – Controlled Test |

## 2. Objective

Test Windows authentication monitoring and verify that Wazuh can collect, detect and display failed logon events.

## 3. Detection

A failed authentication event was deliberately generated using an incorrect password for the local test account `SOC-Test`.

Windows Security Auditing recorded Event ID 4625, which was successfully forwarded by the Wazuh agent and detected by Wazuh rule 60122.

## 4. Evidence Collected

| Field | Value |
|---|---|
| Windows Event ID | 4625 |
| Target Account | SOC-Test |
| Logon Type | 3 – Network |
| Source IP | ::1 |
| Source Port | 56118 |
| Authentication Package | NTLM |
| Logon Process | NtLmSsp |
| Failure Status | 0xc000006d |
| Failure Sub-status | 0xc000006a |
| Workstation | DESKTOP-TCS0DP3 |
| Event Provider | Microsoft-Windows-Security-Auditing |

## 5. Analysis

The event indicates that a network logon attempt failed because the supplied credentials were incorrect.

The source address `::1` is the IPv6 loopback address, indicating that the connection originated locally on the Windows machine.

The test was intentionally performed as part of the GspTech SOC monitoring exercise.

No evidence of external compromise was identified from this event.

## 6. Investigation Outcome

- Windows generated the failed logon event.
- Wazuh agent 011 collected the event.
- Wazuh detected the event using rule 60122.
- The event appeared in the Threat Hunting Events interface.
- The analyst inspected the authentication and source details.

**Result:** Successful controlled detection and investigation test.

## 7. Recommendations

1. Monitor repeated Event ID 4625 failures.
2. Investigate failed logons originating from unexpected external addresses.
3. Correlate failed logons with successful Event ID 4624 logons.
4. Monitor account lockout events.
5. Review unusual authentication activity across Windows endpoints.

## 8. Skills Demonstrated

- Windows Security Event Log analysis.
- Wazuh SIEM monitoring.
- Authentication failure investigation.
- Event ID 4625 analysis.
- NTLM authentication investigation.
- Source IP interpretation.
- Security incident documentation.

## 9. Project Status

**Completed:** Controlled Windows failed logon detection and investigation using the GspTech SOC homelab.

## 10 Evidence

The screenshot below shows the Wazuh SIEM detection
of a controlled Windows failed logon event.

![Wazuh Single Failed Logon Evidence](Wazuh-Single-Failed-Logon-INC-001.webp)
