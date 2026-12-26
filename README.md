# Microsoft Sentinel SOC automation lab

## Phase 3 — Azure RDP honeypot and incident response (December 25–26, 2026)

[Read the Azure RDP honeypot case study](case-studies/2026-12-26-rdp-honeypot/README.md) · [Incident report](case-studies/2026-12-26-rdp-honeypot/INCIDENT-REPORT.md)

I used a Windows Server 2022 VM in my Azure for Students lab to observe RDP authentication activity and investigate the results in Microsoft Sentinel. I validated event collection with authorized test logons, restricted outbound internet traffic, and then monitored a limited period of public exposure. The findings query returned 574 failed logons from seven external source IPs, including 564 from one source (98.3%). The 24-hour workspace overview showed 108 incidents, all closed; this is not a count of unique attacks. I restricted inbound RDP again, deallocated the VM, disabled the detection rule and removed the lab resources. My main lesson was that overlapping detection windows can create repeat incidents. The revised schedule and alert grouping are recommendations for a future retest, not validated changes.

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
