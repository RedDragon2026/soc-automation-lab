# Incident report — RDP brute-force activity on an Azure honeypot

December 25–26, 2026 | Personal Azure for Students lab

## Summary

I deliberately exposed a Windows Server 2022 lab VM to RDP for a limited observation period. Microsoft Sentinel detected repeated failed authentication attempts and created Medium-severity incidents. The findings query returned 574 failed logon events from seven external source IP addresses, with 564 events (98.3%) associated with one source.

My 72-hour search for successful external logons returned no rows, according to the original incident report. That result is limited to the events collected and query filters used; it does not establish that compromise was impossible. A screenshot of that search result was not supplied.

## Environment

| Component | Detail |
|---|---|
| Host | Windows Server 2022 lab VM (name redacted) |
| Logging | Azure Monitor Agent; data collection rule, Common event set |
| SIEM | Microsoft Sentinel with Log Analytics |
| Inbound | RDP only; initially limited to the analyst IP |
| Outbound | Azure Monitor and Azure Resource Manager allowed on TCP 443; other internet traffic denied by NSG |

The outbound rules still show the default VirtualNetwork allow rule. I am not treating outbound internet restriction as proof that all possible lateral paths were blocked.

## Detection

I configured a scheduled analytics rule to flag four or more failed logon events (4625) for an IP and computer using logon types 3 and 10. The rule ran every five minutes over a 15-minute lookback. I validated the collection of successful and failed authentication events with my own authorized test logons before allowing public RDP access. The original report records a resulting test incident; the supplied test screenshot shows the four failed events (type 3), not the incident details.

See the [detection query](queries/brute-force-rule.kql) and [test event evidence](evidence/02-detection-test.png).

## Timeline (UTC)

| Date and time | Activity |
|---|---|
| Dec 25, 13:22 | Authorized test failed logons recorded |
| Dec 25, 21:50 | Public RDP exposure began, per my original report |
| Dec 26, 00:28 | Earliest external failed logon in the findings |
| Dec 26, 00:47 | First observed event from the most active source |
| Dec 26, 09:11 | Last external failed logon in the findings |
| After 09:11 | Inbound RDP restricted again, VM deallocated, incidents closed, rule disabled and lab resources removed |

The last observed event occurred about 11 hours and 21 minutes after the reported exposure began. The exact deallocation time was not captured from the Azure Activity log, so this is not a verified total exposure duration.

## Findings

IP addresses and attempted account names are omitted from the public report; source labels correspond to the order in the findings screenshot. Timestamps are UTC on December 26 and are rounded to the minute as in my original report.

| Source | Failed logon events | First observed | Last observed |
|---|---:|---|---|
| Source A | 564 | 00:47 | 09:11 |
| Source B | 3 | 03:09 | 07:44 |
| Source C | 2 | 00:28 | 09:04 |
| Source D | 2 | 09:09 | 09:09 |
| Source E | 1 | 08:08 | 08:08 |
| Source F | 1 | 02:17 | 02:17 |
| Source G | 1 | 04:26 | 04:26 |
| **Total** | **574** | | |

[Original findings screenshot, sanitized](evidence/04-findings-query.png)

The most active source averaged about 1.12 failed logons per minute across its first-to-last observation span of approximately eight hours and 24 minutes. The pattern of repeated failures and attempted account names is consistent with password guessing (MITRE ATT&CK T1110.001). None of the attempted usernames was the VM's actual administrator account, according to my original report. One result had a blank username. I cannot attribute these events to particular people or definitively identify attacker intent from source IPs and authentication events alone.

## Response and closure

I restricted inbound RDP to my own IP again and deallocated the VM. The Azure CLI output shows `VM deallocated`. The Sentinel 24-hour workspace overview shows 108 closed Medium-severity incidents, including 101 classified true positive and seven benign positive, with zero new or active incidents. These counts are for the workspace view; they include test activity and should not be read as 108 unique attacks or as independently verified malicious-source classifications.

I disabled the RDP analytics rule and removed the lab resources. The resource group listing shows no resources matching its all-type and all-location filters. That screenshot is evidence of the lab resource listing, not proof that every resource across the subscription was deleted or that all billing stopped.

- [Incident closure and VM state](evidence/05-incidents-closed-vm-off.png)
- [Analytics rule disabled](evidence/06-rules-disabled.png)
- [Resource listing after cleanup](evidence/07-resources-deleted.png)

## Lessons learned and proposed improvements

- The overlapping five-minute run interval and 15-minute lookback created repeat incidents. I would correlate alerts with underlying events, test a 15-minute run interval and 15-minute lookback, and group alerts by source IP if the retest supports that configuration. I would also measure ingestion delay to avoid detection gaps.
- A four-event threshold may not detect a source that only attempts one to three logons per window. I would supplement the scheduled rule with a daily hunting query.
- Internet-facing RDP is inappropriate for production administration. I would use a private management path or just-in-time access where appropriate, strict network controls and MFA where supported.

These improvements were not retested as part of this exercise.

## Limitations

- One lab VM and a partial-day observation window are not representative of general attack rates.
- The successful-logon query excludes my analyst IP and searches selected event IDs and logon types. Its zero-row result is reported, not backed by a supplied screenshot.
- The exact exposure end and deallocation time were not captured.
- Incident totals are workspace-wide, not deduplicated event or attacker counts; alert-to-event correlation was not included.
- I documented manual response and cleanup. No automated containment execution was demonstrated.
- The historical evidence was reviewed offline; no new Azure actions or query runs were performed during portfolio preparation.
