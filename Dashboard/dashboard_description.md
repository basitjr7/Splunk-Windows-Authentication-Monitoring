# Windows Authentication Security Monitoring Dashboard

## Purpose
Provide a quick view of successful and failed Windows authentication activity from the Security event log.

## Recommended panels
1. **Successful vs failed logons** — single-value or column chart grouped by Event ID 4624 / 4625.
2. **Failed logons over time** — timechart using Event ID 4625.
3. **Top targeted accounts** — failed attempts grouped by target account.
4. **Top source addresses** — failed attempts grouped by source network address.
5. **Recent authentication events** — table with timestamp, host, event ID, target account, source IP, logon type, and status/sub-status.

## SPL examples
Use the searches in `../SPL_Queries/`. Verify the field names in your own events before relying on the panels. In particular, distinguish the event's subject account from its target account.

## Alert recommendation
Use the threshold search in `../SPL_Queries/brute_force_detection.spl` as a starting point for a scheduled alert. Configure the alert to trigger when the search returns results, and set an appropriate throttle/suppression window. Validate the threshold with controlled test events first.

## Evidence
Place screenshots of the actual dashboard and panel results in `../Screenshots/`.
