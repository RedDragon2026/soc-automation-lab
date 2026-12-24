# Azure SOC Incident Response Lab | Microsoft Sentinel

**Owner:** Francisco Padilla  
**Exercise date:** December 23, 2026 (Pacific time; December 24 UTC)  
**Environment:** Authorized Azure for Students training subscription; live Azure control-plane telemetry  
**Status:** Completed: detection build, duplicate-alert investigation, and two-operation tuning retest validated; incident #6 closure confirmed at 9:37 PM Pacific on December 23 and independently supported by the incident screenshot.

## Objective

I wanted to get more hands-on experience with SIEM monitoring and incident response in Azure. I built a detection from the ground up, then followed the alerts back to the source logs, investigated why the alerts were repeating, and tested a change to reduce unnecessary alerts. All activity in this exercise was an authorized, non-destructive lab resource-group tag change. No compromise, credential attack, automated containment, or production incident was simulated or claimed.

## Architecture

```mermaid
flowchart LR
    A["Azure CLI / authorized lab tag write"] --> B["Azure Activity Log"]
    B --> C["Subscription diagnostic setting: Administrative"]
    C --> D["Dedicated Log Analytics workspace: AzureActivity"]
    D --> E["Microsoft Sentinel scheduled analytics rule"]
    E --> F["Low-severity alerts and incidents"]
    F --> G["Analyst triage: source event, caller, target, authorization"]
    F --> H["SecurityAlert KQL: compare run windows and source events"]
    H --> E
    G --> I["Benign/expected activity disposition and documentation"]
```

- Resource group: `rg-soc-ir-lab` (North Central US)
- Workspace: `law-soc-ir-20261223`
- Diagnostic setting: subscription Administrative category only, routed to the dedicated workspace
- Rule: `SOC-IR-001 - Lab tag change`; low severity; five-minute frequency; 30-minute event-time lookback; five-minute ingestion-time filter; incident generation enabled
- No VMs, paid-data connectors, or automated response actions were needed for this exercise. Verify actual billing separately; diagnostic export is subscription scoped, so filter to the dedicated resource group.

## Implementation and investigation

1. I created a resource group and dedicated Log Analytics workspace, enabled Sentinel, and configured the Administrative Azure Activity export. When my first query returned no records, I checked ingestion and confirmed that the workspace was receiving live Azure Activity logs before building the detection.
2. I generated controlled tag changes using Azure CLI. I used merge to preserve the existing tags and confirmed each successful operation in the source logs.
3. Azure generated separate Start and Success records for the same operation, so I filtered for successful tag writes and grouped by correlation ID.
4. Once the scheduled rule was enabled, I saw six low-severity incidents. There were four successful operations in the lab, but one took place before the rule was enabled. I wanted to know whether the six incidents represented separate operations or repeated detections.
5. I queried `SecurityAlert` and compared the source event timestamps with the alert times. All three post-rule operations had two distinct alerts each. My raw source query returned one successful source record per operation, so I investigated the rule rather than assuming there were duplicate logs.
6. I inspected the scheduled query windows in the alert metadata. The same events appeared in consecutive windows, and the ingestion filter had a lower bound but no upper bound. I proposed adding an upper bound while keeping the 30-minute lookback to account for ingestion delays.
7. The first retest (Baseline-005) still generated two alerts. Instead of suppressing the rule, I checked the original query recorded in each alert and reopened the rule editor. The new condition was missing, so I saved the change and verified it through the subsequent alert metadata.
8. I generated two more authorized operations (Baseline-006). Each produced one alert, and both alerts contained the revised query. I also reviewed incident #6, confirmed it matched the authorized exercise, documented why containment was unnecessary, and closed the incident.

## Evidence and results

| Test evidence | Successful operations | Distinct alerts | Alerts per operation |
|---|---:|---:|---:|
| Initial scheduled-rule test (Baseline-002 through -004) | 3 | 6 | 2 |
| Baseline-005 (unchanged query, verified) | 1 | 2 | 2 |
| Baseline-006 (revised query, verified) | 2 | 2 | 1 |

The retest demonstrated **50% fewer alerts per operation (2 to 1)** and no duplicate alerts observed across these two controlled test events. Both events were detected. This is not a general guarantee against duplicates or missed detections, nor a claim about production false-positive rates.

Final retest (UTC):

| Event time | Ingested at | Alert count | Revised-query count |
|---|---|---:|---:|
| 05:09:37.595 | 05:12:52.644 | 1 | 1 |
| 05:09:50.490 | 05:13:40.170 | 1 | 1 |

Checked at approximately 05:28 UTC, more than 14 minutes after both events were ingested. Earlier events were not retested by suppressing existing alerts.

1. [Six low-severity incidents](evidence/01-sentinel-incidents.png)
2. [Six distinct alerts matched to three source timestamps](evidence/02-alert-event-correlation.png)
3. [Consecutive scheduled query windows](evidence/03-rule-run-windows.png)
4. [Baseline-005 original-query verification: upper bound absent](evidence/04-unchanged-rule-verification.png)
5. [Baseline-006: two events, one revised-rule alert each](evidence/05-revised-rule-validation.png)
6. [Administrative diagnostic export configuration](evidence/06-administrative-diagnostic-export.png)
7. [Initial live telemetry verification](evidence/07-initial-telemetry-validation.png)
8. [Scheduled rule creation](evidence/08-rule-creation.png)
9. [Incident #6 closed with investigation note (redacted)](evidence/09-incident-closure-redacted.png)

The incident-level evidence showed a successful authorized lab tag modification, low severity, with a single alert and event. The raw alert screenshot contained private identifiers and is excluded. The separate closure screenshot has an opaque mask over the owner field and private incident link, while preserving the Closed status and investigation note. See [incident record](INCIDENT-RECORD.md) and [evidence review](EVIDENCE-REVIEW.md).

## Queries

- [Scoped detection pattern, revised ingestion filter](queries/detection.kql)
- [Validate source-to-alert counts and rule revision](queries/validate-retest.kql)
- [Compare alert and rule-run timestamps](queries/compare-rule-runs.kql)

These queries are scoped to the lab; change the workspace, resource group, rule name and cutoff for a fresh run. Never copy raw alert event snapshots into public evidence.

## What I learned

The biggest lesson for me was not to assume a configuration change worked just because I had entered it. I needed to verify the saved rule and confirm that the new alerts actually used the updated query. I also learned that multiple SIEM alerts do not necessarily mean multiple incidents. By comparing the alerts with the source event and the rule-run windows, I could determine what was happening without suppressing activity I still needed to monitor.

In this lab, the tag changes were authorized, so containment was not required. The incident view did not have mapped entities; in a future iteration I would evaluate entity mapping to make investigations easier. I would also run additional controlled tests before relying on this tuning in production.

## Official references

- [Microsoft Sentinel scheduled analytics rules](https://learn.microsoft.com/en-us/azure/sentinel/scheduled-rules-overview)
- [Handle ingestion delay in Microsoft Sentinel](https://learn.microsoft.com/en-us/azure/sentinel/ingestion-delay)
- [Microsoft Sentinel security alert schema](https://learn.microsoft.com/en-us/azure/sentinel/security-alert-schema)
- [Azure Activity table schema](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/azureactivity)
- [SecurityAlert table schema](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/securityalert)
- [Troubleshoot analytics rules](https://learn.microsoft.com/en-us/azure/sentinel/troubleshoot-analytics-rules)
- [Sentinel billing and free data sources](https://learn.microsoft.com/en-us/azure/sentinel/billing)

**Secure by design. Validated through practice. Sanitize Sensitive Data.**
