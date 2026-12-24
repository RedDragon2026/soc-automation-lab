# Evidence and privacy review

Nine source screenshots were visually reviewed and selected for the claims they support. Eight were copied with unchanged image pixels and no embedded metadata. On the ninth (closure), two opaque black masks remove the owner field and private incident-link field; every pixel outside those masks is unchanged. The original screenshots remain private. Raw screenshots containing a school account, alert identifiers, correlation identifiers, subscription/tenant identifiers, full resource identifiers, unrelated workspaces or raw event snapshots were excluded. Duplicate uploads were not included. Do not add them to this package without a separate redaction verification.

| Image | Review |
|---|---|
| 01-sentinel-incidents.png | Six low-severity training incidents; header had already been masked in the supplied screenshot. No visible account or unique full resource identifiers. |
| 02-alert-event-correlation.png | UTC timestamps, severity, rule name, and bounded query; no displayed alert IDs or account identifiers. |
| 03-rule-run-windows.png | UTC rule-run windows, scheduled query metadata, and event times; no displayed personal or full resource identifiers. |
| 04-unchanged-rule-verification.png | Boolean checks of original query; no compressed/raw event data or account identifiers. |
| 05-revised-rule-validation.png | UTC event/ingestion times and count results only; no raw caller or resource IDs. |
| 06-administrative-diagnostic-export.png | Administrative export and generic lab workspace; no subscription/tenant ID. |
| 07-initial-telemetry-validation.png | Count of six Azure Activity records at the initial checkpoint; not six incidents. |
| 08-rule-creation.png | Low-severity scheduled rule form; no personal identifiers. |
| 09-incident-closure-redacted.png | Closed status and investigation note preserved. Owner and private incident-link field covered by irreversible opaque black masks. |

The generic lab workspace and resource-group names, lab incident number, operation name, rule name and date/time remain to make the evidence intelligible. They identify a controlled training setup, not a production tenant. All selected copies were re-encoded with no PNG metadata and compared pixel-for-pixel against their originals; only the two intentional redaction rectangles in image 09 differ. The rectangles were verified to contain solid black pixels throughout. A supplementary OCR pattern scan found no candidate email addresses, GUIDs, or IPv4 addresses; this complements, rather than replaces, visual review. The Markdown includes no raw account names, emails, network addresses, tenant/subscription IDs, full resource IDs, credentials, alert GUIDs, or encoded event snapshots.

Only sanitized evidence is included in this public case study. The raw screenshots remain private.
