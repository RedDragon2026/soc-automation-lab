# Phase 3 — Azure RDP Honeypot with Microsoft Sentinel

**Completed lab | December 25–26, 2026 | Azure for Students**

## Objective

I wanted to see what would happen when a Windows Server 2022 lab VM was exposed to RDP, and whether I could detect and investigate the resulting authentication attempts in Microsoft Sentinel. This was a personal cybersecurity lab in my Azure student subscription, not a production environment.

I built on the log collection and detection engineering work from Phase 2. This time the source was Windows security events rather than Azure administrative activity.

## Results

| Finding | Observed result |
|---|---:|
| Failed logon events from external sources | 574 |
| Distinct external source IP addresses | 7 |
| Failed logons from the most active source | 564 (98.3%) |
| Workspace incidents shown as closed in the final 24-hour overview | 108 |
| Successful logons from external addresses | None found in my reported 72-hour search |

The findings query excluded my own IP address and returned seven source rows. The counts are authentication events, not unique attacks or people. The successful-logon result reflects the search I documented in my incident report; its result screenshot was not included in the evidence package.

[Full incident report](INCIDENT-REPORT.md) · [Evidence review](EVIDENCE-REVIEW.md)

## Lab architecture

```mermaid
flowchart LR
    A[External RDP traffic] --> N[Network security group]
    N --> V[Windows Server 2022 lab VM]
    V -->|Azure Monitor Agent and DCR| L[Log Analytics workspace]
    L --> S[Microsoft Sentinel]
    S --> I[Incident investigation]
```

## What I did

1. Provisioned a Windows Server 2022 VM and initially restricted RDP to my own IP address.
2. Connected Windows Security Events via Azure Monitor Agent using a data collection rule with the Common event set.
3. Tested event collection and detection using authorized authentication attempts.
4. Configured outbound NSG rules to permit Azure Monitor and Azure Resource Manager over HTTPS and deny other internet traffic.
5. Temporarily allowed public RDP access for observation, monitored authentication events and investigated the Sentinel incidents.
6. Restricted inbound RDP again, deallocated the VM, closed the incidents, disabled the detection rule and removed the lab resources.

The screenshots support the outbound rules, event collection, incident activity, VM deallocation, disabled rule and empty resource listing. The inbound-rule changes are documented in my incident report; screenshots of those changes were not included.

## Detection engineering

| Setting | Configuration used in the lab |
|---|---|
| Data source | `SecurityEvent` |
| Event ID | 4625 (failed logon) |
| Logon types | 3 and 10 |
| Threshold | Four or more failures per source IP and computer |
| Analytics frequency | Every five minutes |
| Lookback period | 15 minutes |
| Severity | Medium |
| Entity mapping | IP address and host |
| ATT&CK mapping | T1110.001 — Password Guessing (analyst assessment) |

- [Original brute-force detection query (sanitized)](queries/brute-force-rule.kql)
- [Failed logon findings query (sanitized)](queries/attack-summary.kql)
- [Successful logon investigation query (sanitized)](queries/successful-logons.kql)

The host name and analyst IP have been replaced with placeholders. The queries reflect the supplied lab versions; the 24-hour and 72-hour search windows were selected separately in the query interface. I have not retested these sanitized copies in Azure.

## Evidence

The following screenshots are excerpts of my actual lab evidence, with identifying information cropped or covered. No counts or event values were changed.

### Outbound internet restriction

![NSG outbound rules](evidence/01-outbound-rules.png)

### Authentication test

![Event 4624 and 4625 test results, with account and IP information redacted](evidence/02-detection-test.png)

### Incident detection

![Intermediate workspace snapshot showing 98 open Medium-severity incidents](evidence/03-incident-snapshot.png)

### Failed authentication findings

![Seven source rows with the original event counts and timestamps](evidence/04-findings-query.png)

### Incident closure and VM shutdown

![108 closed workspace incidents and VM deallocated output](evidence/05-incidents-closed-vm-off.png)

### Detection rule disabled

![Disabled Medium-severity RDP analytics rule](evidence/06-rules-disabled.png)

### Resource cleanup

![Empty resource listing after cleanup](evidence/07-resources-deleted.png)

## Lessons learned

The main issue was not getting the alerts to fire. It was the volume of repeat incidents. Running the rule every five minutes with a 15-minute lookback created overlapping evaluation windows. One source consistently generated most of the activity, and the workspace ended with 108 closed incidents in its 24-hour view. I would test a 15-minute frequency and 15-minute lookback, with alert grouping by source IP, and measure whether this reduces duplicate incidents without missing late-arriving events.

I also noticed that a threshold of four failures can miss low-volume sources. A separate daily hunting query would help identify this activity without generating an incident for every failed logon.

This lab reinforced why internet-facing RDP should not be used on production systems. I would use a private access method such as Azure Bastion or a VPN, or just-in-time access where appropriate.

The proposed detection changes have not yet been implemented or validated. This lab did not deploy automated containment or demonstrate an end-to-end production response.

## Skills demonstrated

Azure networking and NSGs, Windows security event auditing, log ingestion, KQL, Sentinel scheduled analytics, incident investigation, detection tuning recommendations, evidence handling and resource cleanup.

**Secure by design. Validated through practice. Sanitize Sensitive Data.**
