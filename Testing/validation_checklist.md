# Lab Validation Checklist

Use this checklist when reproducing the project or preparing portfolio evidence.

## Data ingestion
- [ ] Splunk is receiving Windows Security events.
- [ ] Events are searchable in the intended index.
- [ ] The actual source and sourcetype are recorded.
- [ ] The raw event contains the expected Windows event details.
- [ ] The time range and host are correct.

## Field validation
- [ ] Event ID is extracted consistently (for example, `EventCode` or `EventID`).
- [ ] Target account is distinguished from subject account.
- [ ] Source address is checked in the raw event.
- [ ] Logon type, status, and sub-status are reviewed.
- [ ] Any missing or renamed fields are documented.

## Search validation
- [ ] Successful-logon search returns Event ID 4624 records.
- [ ] Failed-logon search returns Event ID 4625 records.
- [ ] Summary search groups results as intended.
- [ ] User/source search uses the target-account field.
- [ ] Timeline search uses the expected time range.
- [ ] Threshold detection is tested with controlled data.

## Alert validation
- [ ] Alert schedule and time range are documented.
- [ ] Trigger condition is appropriate for the search.
- [ ] Threshold is justified by observed lab data.
- [ ] Suppression/throttling is configured where appropriate.
- [ ] False-positive scenarios are considered.
- [ ] Alert behavior is tested before relying on notifications.

## Portfolio evidence
- [ ] Add a screenshot of the Splunk search showing the selected time range.
- [ ] Add a screenshot of the raw event details with sensitive information reviewed.
- [ ] Add a screenshot of the dashboard or panels, if implemented.
- [ ] Add a screenshot of the alert configuration, if implemented.
- [ ] Use descriptive filenames and captions.
- [ ] Remove passwords, tokens, personal identifiers, and unrelated private data.
- [ ] Ensure screenshots are genuine and match the written report.

## Final review
- [ ] README accurately describes what was actually completed.
- [ ] Investigation report separates observations from assumptions.
- [ ] No claim of professional SOC employment or confirmed attack is made.
- [ ] SPL searches are tested against the current environment.
