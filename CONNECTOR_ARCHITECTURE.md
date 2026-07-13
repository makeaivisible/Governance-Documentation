# Connector Architecture

Draft for technical and privacy review.

The final MVP should be connector-first. Contributors should not have to manually upload
chat exports as the normal path. Instead, they should authorize connectors to supported
LLM platforms, see exactly what will sync, and view their results on
makeaivisible.org.

Manual upload remains a fallback for early testing, unsupported platforms, and local
developer demos.

## Product Goal

1. Contributor visits makeaivisible.org.
2. Contributor chooses a supported LLM connector.
3. Contributor reviews consent and sync scope.
4. Contributor authorizes access with the platform.
5. Eligible conversations sync in the background.
6. Raw text is sent through the anonymization service.
7. Contributor sees safe results and project status on the website.

## Initial Connector Targets

| Platform | MVP posture | Notes |
| --- | --- | --- |
| ChatGPT | Target connector | Prefer official export/API mechanisms when available. |
| Claude | Target connector | Confirm supported account and data access patterns. |
| Gemini | Target connector | Confirm Google account/API consent and revocation behavior. |
| Copilot | Target connector | Confirm whether user chat history access is available and appropriate. |
| Other LLMs | Later | Add only after consent, privacy, and technical feasibility review. |

## Consent And Authorization Rules

Connectors must be:

- opt-in
- revocable
- clear about what data is collected
- clear about sync frequency
- clear about what is not published
- scoped to the minimum permission needed
- separate from passwords or credential collection

The portal should never ask for platform account passwords. Authorization should happen
through official OAuth or approved platform mechanisms.

## Sync Model

The MVP should start with conservative background sync:

- pull only conversations after authorization
- store connector tokens separately from conversation content
- avoid raw message text in logs
- record sync status, timestamps, and error codes
- allow contributors to pause, disconnect, or delete synced data
- send raw chat content directly to anonymization before review/scoring

## Data Boundary

```text
LLM platform connector
  -> connector ingest worker
  -> anonymization service
  -> privacy review queue
  -> scoring engine
  -> dataset publishing pipeline
  -> aggregate dashboard
```

Raw chat content should exist only in the shortest-lived systems needed for sync and
anonymization. Public systems should receive aggregate or synthetic outputs only.

## Minimum Technical Components

- Connector registry: supported platforms, scopes, status, and limitations.
- Authorization callback handler: receives platform auth results.
- Token store: encrypted token storage with revocation metadata.
- Sync worker: fetches eligible conversations and tracks sync cursors.
- Anonymization handoff: sends normalized messages to the anonymization service.
- Contributor dashboard: shows connection status, sync history, and results.
- Deletion path: deletes or invalidates data according to policy.

## Open Questions

- Which platforms provide official APIs or exports suitable for background sync?
- Which platforms allow user-authorized chat history access?
- How often should sync run by default?
- What contributor controls are required before syncing starts?
- How should deletion requests propagate through anonymized/scored/aggregate data?
- What minimum age, assent, and caregiver consent rules apply before real submissions?
- What data must never leave the contributor browser before expert review is complete?
