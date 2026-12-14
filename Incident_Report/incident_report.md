# Authentication Event Investigation Report

## Case summary
**Case type:** Windows authentication failure review  
**Environment:** Personal Windows 10 + Splunk Enterprise home lab  
**Host:** LENOVO  
**Data source:** Windows Security Event Log  
**Splunk index:** main

## Event reviewed
One reviewed Event ID 4625 was recorded at **2026-12-14 22:09:17.747 (+05:00)**.

| Field | Observed value |
|---|---|
| Event ID | 4625 — failed logon |
| Target account | Abdul Basit Momand |
| Subject account | LENOVO$ |
| Source network address | 127.0.0.1 |
| Workstation | LENOVO |
| Logon type | 2 — interactive |
| Failure reason | Unknown user name or bad password |
| Status | 0xC000006D |
| Sub-status | 0xC000006A — incorrect password |
| Authentication package | Negotiate |
| Logon process | User32 |
| Caller process | C:\Windows\System32\svchost.exe |

## Analysis
The event identifies a failed interactive logon on the local workstation. The source address is the loopback address (127.0.0.1), and the sub-status indicates an incorrect password. Nearby events in the captured timeline included successful logons.

The observed pattern is compatible with a user entering an incorrect password and subsequently authenticating successfully. The available evidence does not show a remote source, distributed activity, or enough repeated attempts to conclude that a brute-force attack occurred.

## Severity and disposition
**Assessment:** Informational / low confidence of malicious activity  
**Disposition:** No confirmed incident based on the available lab evidence. Retain the event as an example for monitoring and correlation practice.

## Detection improvement
The initial Splunk alert was configured to trigger when the number of search results was greater than zero. This is too broad to represent a brute-force detection. A more meaningful starting rule is five or more failed logons for the same target account and source address within a five-minute bucket. See `../SPL_Queries/brute_force_detection.spl`.

Before treating an alert as actionable, validate the search against controlled test events, confirm field extraction, and investigate context such as source address, account, logon type, and subsequent successful authentication.

## Limitations
- This report covers only the captured local lab data and its search window.
- The event does not independently identify the person who entered the password.
- Process and account fields should be validated against the original event XML/details.
- The findings must not be presented as professional SOC employment or as proof of a real-world attack.

## Learning outcomes
- Identified Windows Event IDs 4624 and 4625.
- Practiced filtering and summarizing authentication events in Splunk.
- Distinguished subject-account fields from target-account fields.
- Interpreted status and sub-status values for a failed logon.
- Recognized the need for threshold-based alert tuning and cautious incident conclusions.
