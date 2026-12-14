# Authentication Detection Logic and Tuning

## Detection objective
Identify clusters of Windows failed logons (Event ID 4625) that may warrant investigation.

## Current lab search
See `../SPL_Queries/brute_force_detection.spl`.

The search:
1. Filters Windows Security events with Event ID 4625.
2. Normalizes likely target-account and source-address field names with `coalesce`.
3. Groups events into five-minute time buckets.
4. Counts failures by time bucket, host, target user, and source IP.
5. Returns groups with at least five failures.

## Threshold rationale
Five failures in five minutes is an illustrative starting threshold for this lab, not a universal security baseline. Real environments should tune thresholds using normal authentication volume, account type, business hours, VPN/NAT behavior, and known applications.

## Important limitations
- Field extraction differs across Windows inputs, Splunk add-ons, and event formats. Validate the fields in raw events.
- Missing source addresses may be represented as `unknown`; this can group unrelated events together. Consider excluding unknown values or grouping by additional context after validating your data.
- Five-minute time buckets can split activity that crosses a bucket boundary.
- A single source may represent many users behind NAT, while one user may appear from multiple addresses.
- Event ID 4625 alone does not prove password spraying, brute force, or compromise.
- A matching threshold should create an investigation lead, not an automatic incident declaration.

## Recommended tuning workflow
1. Run the search over representative historical data.
2. Estimate normal failed-logon patterns by host, account type, source, and time.
3. Test with controlled lab-generated failures, clearly documenting that they are tests.
4. Review false positives such as mistyped passwords, stale credentials, and service-account configuration errors.
5. Consider separate detections for one account with many failures and many accounts targeted from one source.
6. Set alert suppression/throttling to avoid repeated notifications for the same ongoing pattern.
7. Reassess the threshold after changes to identity systems, VPNs, or endpoint logging.

## Companion analytic: password spraying
See `../SPL_Queries/password_spray_detection.spl`. This illustrative search looks for one source address targeting at least five distinct accounts with at least ten failures in a five-minute bucket. These values are example thresholds only. Validate source-IP and target-account extraction, consider NAT/proxy effects, and tune against normal activity before enabling alerts.

## Suggested future enhancements
- Correlate failures with successful logons using account, host, source, and time.
- Add privileged-account context and asset criticality.
- Correlate failures with successful logons using account, host, source, and time.
- Add allowlists only when they are justified, documented, and regularly reviewed.
- Include a risk score only after the contributing signals are validated.

## Production readiness
This lab rule is not production-ready by itself. Production use requires validated data onboarding, field normalization, baseline analysis, testing, alert ownership, response procedures, and monitoring of detection health.
