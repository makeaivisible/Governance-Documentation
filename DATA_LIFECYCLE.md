# Data Lifecycle

Draft for expert review.

## Stages

1. Contributor reads consent/assent information.
2. Contributor uploads an AI conversation export.
3. Raw input is processed by the anonymization service.
4. Raw input is discarded unless an approved retention exception exists.
5. Anonymized records enter review and scoring.
6. Approved records are aggregated for public reporting.
7. Dataset releases are generated only after privacy checks pass.
8. Retention and deletion requests are handled according to the final policy.

## MVP Data Flow

```text
Portal upload -> Anonymization service -> Human privacy review -> Scoring -> Aggregate release -> Dashboard
```

The MVP should use synthetic exports until consent, legal, IRB, and privacy review are
complete. Raw exports should be treated as temporary processing input. They should not
be written to public repositories, issue comments, screenshots, analytics tools, or
client-side storage.

## Repository Responsibilities

| Repository | Allowed input | Allowed output |
| --- | --- | --- |
| Portal-Frontend | Contributor-selected export file during active upload | Upload status and anonymization result status |
| Anonymization-Service | Raw export during request processing | Redacted messages and redaction report |
| NLP-Scoring-Engine | Anonymized records only | Scores with confidence and rubric metadata |
| Dataset-Publishing-Pipeline | Reviewed anonymized/scored records | Aggregate artifacts and dataset cards |
| Dashboard | Publication-approved aggregate data | Aggregate charts and methodology notes |
| Governance-Documentation | Policies and review notes | Draft protocols and review checklists |

## Deletion And Retention Draft

- Raw uploads: discard after anonymization unless a reviewed retention exception exists.
- Anonymized records: retain only with review metadata and deletion-request handling.
- Public aggregates: regenerate when a deletion request changes approved source records.
- Logs: avoid raw message text; prefer request IDs, timestamps, status, and aggregate counts.

## Open Questions

- What retention period, if any, is appropriate for raw processing logs?
- What expert review is required before accepting submissions from minors?
- What minimum cohort thresholds should apply before publication?
- Who can approve retention exceptions, and where are those approvals recorded?
- What deletion SLA is appropriate for minors and caregivers?
