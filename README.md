# Windows Authentication Monitoring & Investigation with Splunk

A Windows Security Event Log monitoring home lab built with Splunk Enterprise. The project demonstrates collection and analysis of Windows authentication events, investigation of successful and failed logons, dashboard planning, and alert tuning.

> **Project type:** Personal home lab / learning portfolio  
> **Environment:** Windows 10, Splunk Enterprise (local instance), Windows Security Event Log  
> **Scope:** Defensive monitoring and investigation only

## Objectives
- Ingest Windows Security events into Splunk.
- Identify successful logons (Event ID 4624) and failed logons (Event ID 4625).
- Summarize authentication activity by account, source address, and time.
- Investigate a failed logon and correlate it with nearby authentication activity.
- Develop a threshold-based detection for repeated failures.

## Lab environment
- Windows host: `LENOVO`
- Splunk Web: local instance (`localhost:8000`)
- Splunk index: `main`
- Source / sourcetype: `WinEventLog:Security`
- Relevant event IDs: 4624 and 4625

## Repository layout
- `SPL_Queries/` — reusable SPL searches for authentication monitoring, repeated-failure detection, and an illustrative password-spray analytic.
- `Incident_Report/` — a concise investigation report based on the observed lab event.
- `Dashboard/` — dashboard design notes and a static PDF export of the authentication monitoring dashboard.
- `Analyst_Runbook/` — a first-line authentication alert triage workflow.
- `Detection_Engineering/` — detection logic, threshold rationale, and tuning guidance.
- `Testing/` — a reproducible validation and portfolio-evidence checklist.
- `Screenshots/` — selected original Splunk evidence screenshots.

## Dashboard evidence
[View the Windows Authentication Security Monitoring dashboard PDF](Dashboard/Windows_Authentication_Security_Monitoring.pdf).

This is a static export/snapshot of the dashboard, not a live interactive Splunk dashboard. It shows the panels and results captured in the personal lab at the time of export. One panel returned no search results in that captured view; dashboard panels and SPL should be validated against the current time range and data before operational use.

## Screenshot evidence
The `Screenshots/` folder contains uploaded evidence from the lab, including the authentication event timeline, target/subject account field investigation, event-code counts, and saved alert configuration. These images document selected stages of the exercise; they do not imply that every recommended dashboard or detection has been fully implemented or production-validated.

## Key investigation finding
A reviewed Event ID 4625 occurred on the local host and targeted the account `Abdul Basit Momand`. The event recorded source address `127.0.0.1`, logon type 2 (interactive), status `0xC000006D`, and sub-status `0xC000006A` (incorrect password). Nearby events included successful logons. This is consistent with a local failed password entry followed by successful authentication; the available evidence does **not** establish an external brute-force attack.

When extracting Windows event fields, distinguish the subject account from the target account. In this lab, use `Target_Account_Name` to identify the account being authenticated, rather than assuming `Account_Name` always represents the target.

## Alert tuning note
The initial alert configuration used a condition equivalent to “number of results > 0”. That is not, by itself, a validated brute-force threshold. A threshold-based example is provided in `SPL_Queries/brute_force_detection.spl`; tune and test it against your own data before enabling production notifications.

## Analyst workflow
1. Validate the alert and confirm the event ID, host, time range, and data source.
2. Inspect raw event details and verify target-account and source-address extraction.
3. Review failed and successful logons together; correlate account, host, source, and time.
4. Use the triage runbook to document findings and assign a cautious disposition.
5. Treat threshold matches as investigation leads, not proof of compromise.

## How to use
1. Configure Splunk to ingest the Windows Security event log.
2. Confirm events are arriving in index `main`.
3. Open the SPL files and run the searches in Splunk Search.
4. Adjust index, sourcetype, field names, and time range to match your environment.
5. Add screenshots of your own lab results to `Screenshots/`.

## Limitations
- This is a small, local learning lab, not a production SOC deployment.
- The observed events are limited to the captured search window.
- A failed logon alone does not prove malicious activity.
- Field extraction can vary by Windows input configuration and Splunk add-ons; verify field names against your events.

## Author
Abdul Basit — aspiring SOC Analyst (L1)  
GitHub: [@basitjr7](https://github.com/basitjr7)  
LinkedIn: [Abdul Basit](https://linkedin.com/in/abdul-basit-68a03a170)

## Disclaimer
All analysis was performed in a personal lab environment for educational and defensive-security purposes. No real organization or third-party system was targeted.
