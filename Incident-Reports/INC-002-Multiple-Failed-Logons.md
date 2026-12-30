# GspTech SOC Investigation 002 – Multiple Failed Logon Attempts

## 1. Incident Overview

| Field | Details |
|---|---|
| Incident ID | INC-002 |
| Date | [23 December 2026|
| System | Windows endpoint |
| Wazuh Agent | Window-user-lab (011) |
| Windows Event ID | 4625 |
| Wazuh Rule ID | 60122 |
| Wazuh Severity | Level 5 |
| Status | Investigated – Controlled Test |

## 2. Objective

Test Windows authentication monitoring by generating multiple controlled failed logon attempts and observing how Wazuh detects and records the events.

The investigation also explored whether repeated failed authentication attempts would trigger the configured brute-force detection threshold.

## 3. Testing Methodology

Five controlled failed authentication attempts were generated against a local Windows test account using an intentionally incorrect password.

The activity was performed within the authorised GspTech homelab environment.

The Windows Security event logs were monitored, and the corresponding events were reviewed in the Wazuh dashboard.

## 4. Evidence Collected

| Field | Result |
|---|---|
| Test activity | Five controlled failed logon attempts |
| Windows Event ID | 4625 |
| Wazuh detection rule | 60122 |
| Wazuh severity | Level 5 |
| Detection source | Windows Security event logs |
| Monitoring platform | Wazuh SIEM |
| Threshold rule reviewed | 60204 |
| Threshold alert | Not confirmed as triggered |

## 5. Analysis

The Windows endpoint generated failed authentication events during the controlled test.

Wazuh successfully collected and displayed the failed logon activity through rule 60122.

The investigation also examined the configured threshold rule 60204, which was designed to identify repeated failed authentication attempts within a defined time window.

However, the threshold alert was not confirmed as triggered during this exercise.

This demonstrates the importance of distinguishing individual authentication failure alerts from threshold-based detection.

## 6. Security Relevance

Repeated failed authentication attempts can indicate:

- Incorrect passwords entered by legitimate users.
- Password guessing activity.
- Potential brute-force attacks.
- Attempts to access accounts without valid credentials.

The MITRE ATT&CK technique relevant to this detection scenario is:

- **T1110 – Brute Force**

This technique provides context for investigating repeated authentication failures. The controlled test itself does not establish that a malicious attack occurred.

## 7. Outcome

The investigation demonstrated that:

- Windows Security Event ID 4625 was generated.
- Wazuh collected the failed authentication events.
- Rule 60122 detected the failed logon activity.
- The configured threshold rule 60204 was reviewed.
- No confirmed threshold alert was observed.

## 8. Conclusion

This exercise demonstrated how Wazuh SIEM can monitor Windows authentication failures and support security investigations.

It also highlighted the difference between detecting individual failed logons and identifying repeated attempts through threshold-based detection rules.

Further testing will be required to validate the threshold detection behaviour.

## 9. Authorised Testing Disclaimer

All testing was conducted within the GspTech homelab environment for educational and professional development purposes.

No unauthorised systems or networks were targeted.

## 10. Evidence

The following screenshot shows the five failed logon events detected by Wazuh during the controlled investigation.

![Wazuh Multiple Failed Logons Evidence](Wazuh-Multiple-Failed-Logons-INC-002.png.png)
