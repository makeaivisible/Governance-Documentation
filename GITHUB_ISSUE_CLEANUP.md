# GitHub Issue Cleanup Plan

Draft maintainer checklist.

The MVP branches have landed, but several initial issues still describe work that is now
partly complete. This file proposes how to update them without losing the next steps.

## Close Or Update

### Portal-Frontend

- `#1 MVP: Build mobile-first consent and upload prototype`
  - Suggested status: close as MVP prototype complete.
  - Follow-up issue: connector-first authorization mock.

- `#2 MVP: Add platform export guidance`
  - Suggested status: keep open or replace.
  - Update direction: platform guidance should focus on connector targets, with manual
    exports as fallback only.

### Anonymization-Service

- `#2 MVP: Add PII detector test suite`
  - Suggested status: keep open.
  - Update direction: active detectors exist for direct identifiers; expected-failure
    tests now document names, schools, addresses, and indirect identifiers.

### NLP-Scoring-Engine

- `#1 MVP: Create baseline scoring schema and deterministic rubric scorer`
  - Suggested status: close as baseline complete.
  - Follow-up issue: schema hardening and richer rubric examples.

- `#2 MVP: Build evaluation harness for human-label comparison`
  - Suggested status: keep open.
  - Update direction: next step is synthetic human-label fixtures and agreement report.

### Dataset-Publishing-Pipeline

- `#1 MVP: Create release manifest and aggregate export builder`
  - Suggested status: partially complete.
  - Update direction: aggregate builder exists; release manifest can be expanded.

- `#2 MVP: Draft dataset card and release checklist generator`
  - Suggested status: partially complete.
  - Update direction: dataset card draft exists; checklist generator still needs depth.

### Dashboard

- `#1 MVP: Build synthetic aggregate dashboard`
  - Suggested status: close as synthetic baseline complete.

- `#2 MVP: Add privacy threshold and suppression rules`
  - Suggested status: partially complete.
  - Update direction: suppression exists in UI; add tests and policy configuration.

### Governance-Documentation

- `#1 MVP: Draft data lifecycle and consent documents`
  - Suggested status: partially complete.
  - Update direction: drafts exist; expert/legal/IRB review still required.

- `#2 MVP: Draft human review and scoring validation protocol`
  - Suggested status: partially complete.
  - Update direction: protocol exists; calibration metrics and validation thresholds need review.

## Suggested New Issues

- Portal: Design connector authorization mock
- Portal: Document platform-specific connector feasibility
- Governance: Review connector consent and revocation policy
- Anonymization: Promote expected-failure PII gap tests into passing detectors
- Scoring: Add synthetic human-label evaluation harness
- Dataset: Expand release manifest and review checklist
- Dashboard: Add automated suppression tests
