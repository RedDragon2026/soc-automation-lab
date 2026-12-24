# Microsoft Sentinel SOC automation lab

## Phase 2 — live SOC investigation and detection tuning (December 23, 2026)

[Read the completed incident-response case study](case-studies/2026-12-23-incident-response/README.md).

I built a separate Azure training workspace, detected authorized administrative changes, investigated why three operations generated six alerts, and verified a revised ingestion-time filter against two new operations. Both new events produced one alert each, and I documented and closed a training incident. This is a follow-up exercise in a separate workspace, not a retest of the original December 13 rule or proof of production effectiveness.

## Phase 1 — automation and investigation task (December 13, 2026)

I tested whether a resource group tag change in my Azure lab would create a Sentinel incident and a task to verify authorization. I deployed the rules with Python and Azure CLI, corrected a missed detection and verified the expected task on Incident 2.

**Lab validation complete · December 13, 2026**  
Both incidents were New at the last check. The second alert remains an open tuning question.

## Why the first test failed

Azure Activity Logs reached Log Analytics. The scheduled rule ran successfully, but my tag-write condition required a resource ID ending in `/providers/Microsoft.Resources/tags/default`. The events carried the parent resource group ID. I changed the filter to accept either exact path within the lab group. The historical query matched four tag writes with timing filters relaxed. I then made a fresh change.

![Original comparison returned false four times](miss.png)

![Historical test and verified correction](repair.png)

## Retest results

I joined SecurityIncident.AlertIds to SecurityAlert.SystemAlertId. Times are UTC on December 13, 2026.

| Incident | Event | Alert | Incident created | Task |
|---|---|---|---|---|
| 1 | 07:45:22.022 | 08:00:07.052 | 08:00:27.593 | Unverified |
| 2 | 07:45:22.022 | 08:06:13.050 | 08:06:32.556 | Present |

![Two incident rows share the same event time](times.png)

![Cloud Shell reports the expected task on Incident 2](task.png)

The activity query returned one successful matching record and one distinct correlation ID. Ingestion occurred at 07:56:14.380, about 10 minutes 52 seconds after the change. The first incident appeared about 15 minutes 6 seconds after the change. Both alerts reference the same timestamp. I would compare rule runs and source event identifiers before deciding whether to suppress anything.

[Rule verification](rules.png) · [Incident 1 details](incident.png) · [KQL investigation](investigation.kql)

Screenshots are original result excerpts. Account details, resource identifiers and unrelated terminal output are excluded.

**Secure by design. Validated through practice. Sanitize Sensitive Data.**

