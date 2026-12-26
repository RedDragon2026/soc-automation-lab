# Evidence and redaction review

The public case study is based on the original project archive and supporting incident report. The source report is represented here as Markdown, rather than publishing the original Word file and its metadata. Originals remain private.

| Evidence | What is visible | What was removed |
|---|---|---|
| 01 — Outbound rules | NSG priorities, destinations, ports and actions | NSG name and portal header |
| 02 — Detection test | Dec 25 authentication results, event IDs, logon types and timestamps | Account names, source IPs, host name and workspace |
| 03 — Incident snapshot | 98 open Medium incidents and visible RDP alert titles | Workspace, incident numbers, host suffixes, unrelated Cloud Shell content and IPs |
| 04 — Findings query | Query structure, seven rows, counts, first/last seen and distinct username counts | Host filter value, IP filter value, source IPs and attempted usernames |
| 05 — Incident closure and VM state | 108 closed; classifications; CLI output showing deallocated | Workspace name, CLI command, account prompt and unrelated content |
| 06 — Disabled rules | RDP rule disabled and severity | Workspace, host suffix and unrelated rule name |
| 07 — Resource listing | No matching resources with all type and location filters | Resource group name, subscription details and group location |

Images are original screenshots with deterministic cropping and opaque black redaction. Image metadata was stripped. No generated or fabricated screenshots were added. Counts, relevant status values and UTC timestamps in the retained evidence were not changed.

The findings screenshot supports 564 + 3 + 2 + 2 + 1 + 1 + 1 = 574 events, and 564 / 574 = 98.26%. The incident overview verifies workspace-level closure counts, not unique attacks. The successful-logon search result, exact inbound rule transitions and deallocation timestamp are reported by the analyst but not independently shown in the supplied screenshots. No additional Azure actions or KQL execution were performed for this publication review.

See `SHA256SUMS` for checksums of the sanitized evidence files. These hashes identify the published excerpts, not the original private screenshots.
