# Incident investigation record | SOC-IR-001

## Scope
Controlled Azure SOC training exercise, December 23 Pacific (December 24 UTC), 2026.

## Triage sample
- Incident #6; low severity; one event and one alert in the incident snapshot.
- Source operation: `MICROSOFT.RESOURCES/TAGS/WRITE`; activity status: Success.
- Source event: December 24 02:26:55.675 UTC. The alert generation time shown in the Defender alert UI was approximately 02:41:03 UTC. The SecurityAlert table separately recorded 02:40:54.725 UTC; retain the source distinction rather than equating these timestamps.
- Target: dedicated lab resource group only. Caller was inspected in the source event screenshot; identity intentionally omitted. Compare with known authorized test activity.

## Assessment
The event matches the expected authorized tag-write exercise. No evidence of malicious activity was identified in the reviewed event. This assessment is limited to available lab evidence, not an assertion that the entire subscription was uncompromised. No containment was performed or required for the expected test event.

Actual closure investigation note (visible in the independently reviewed screenshot):
> Reviewed Azure Activity logs and confirmed a successful tag modification performed as part of an authorized SOC training exercise. No evidence of unauthorized activity was identified. Containment was not required.

Disposition: expected/benign lab activity. The analyst confirmed incident #6 was closed on December 23, 2026 at 9:37 PM Pacific (December 24, 05:37 UTC). The [redacted closure screenshot](evidence/09-incident-closure-redacted.png) independently shows Closed status and the actual investigation note. The exact portal classification selector value was not visible, so the stated disposition reflects the investigation rather than an unverified selector value.

## Detection tuning outcome
Three initial post-rule operations each generated two alerts. Execution windows and source logs established repeated detections rather than duplicate successful source records. Baseline-005 duplicated under the unchanged query; saved rule and original query metadata verified this. After the revised ingestion filter was saved, two Baseline-006 operations each generated one alert and each alert's original query included the updated condition. Controlled retest passed. No broader production effectiveness claim.

## Follow-up
Incident #6 closure was confirmed by the analyst. Retain the raw private evidence separately, and verify actual costs if retaining the workspace. Do not delete or modify unrelated resources or settings. Separate the detection rule tuning from incident lifecycle closure.
