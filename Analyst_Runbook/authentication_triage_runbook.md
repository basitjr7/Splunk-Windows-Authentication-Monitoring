# Windows Authentication Alert Triage Runbook

## Purpose
A repeatable first-line workflow for reviewing Windows Security authentication alerts in this personal Splunk home lab.

## 1. Validate the alert
- Record the alert name, search time range, host, and triggering search result.
- Confirm that the event is a Windows Security event and that the event ID is 4625 (failed logon).
- Check that the alert search is using the intended index and sourcetype.
- Confirm the extracted target-account and source-address fields against the raw event.

## 2. Establish the pattern
Review:
- Number of failures and the time span.
- Whether failures target one account or many accounts.
- Whether one source address or multiple sources are involved.
- Hostname and logon type.
- Status and sub-status values.
- Whether a successful 4624 event follows the failures for the same account, host, and source context.

Do not assume every 4625 is malicious. A mistyped password, stale saved credential, service, scheduled task, or legitimate administrative activity can produce authentication failures.

## 3. Pivot in Splunk
Start with the failed-logon search in `../SPL_Queries/failed_logins.spl`. Narrow the time range to the alert window and inspect the raw event.

Then use:
- `successful_logins.spl` to review successful authentication.
- `failed_logins_by_user_and_source.spl` to identify concentration by account and source.
- `authentication_timeline.spl` to correlate activity over time.
- `brute_force_detection.spl` to identify repeated failures meeting the lab threshold.

Adjust field names if the local Windows input or add-on extracts them differently.

## 4. Initial assessment
Use a cautious disposition:
- **Expected / benign:** supported by known user activity or an approved test.
- **Needs validation:** insufficient context; request confirmation or collect more logs.
- **Suspicious:** repeated or unusual failures with corroborating indicators.
- **Confirmed incident:** only when supported by sufficient evidence and the relevant response process.

A threshold match is an investigation lead, not proof of compromise.

## 5. Document the case
Capture:
- Detection name and time window.
- Host, target account, source address, and logon type.
- Event IDs and relevant status/sub-status.
- Search used and number of matching events.
- Correlation with successful logons and other relevant telemetry.
- Analyst reasoning, confidence, and disposition.
- Recommended next action.

## 6. Escalation considerations
Escalate according to the organization's incident-response process when evidence suggests account compromise, repeated attempts against privileged accounts, suspicious successful authentication, or activity across multiple hosts. Preserve relevant logs and avoid making destructive changes during initial triage.

## Lab-specific caution
The repository's observed 4625 event was local (127.0.0.1), interactive (logon type 2), and consistent with an incorrect password. Nearby successful logons were present. That evidence does not establish an external brute-force attack. This runbook is educational guidance, not a production incident-response policy.
