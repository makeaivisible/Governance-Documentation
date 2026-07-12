# Human Review Protocol

Draft for expert review.

## Reviewer Access

Reviewers should only access anonymized records. Raw submissions should not be available in the review queue.

## Reviewer Tasks

- Confirm anonymization quality.
- Flag suspected remaining identifiers.
- Calibrate behavioral labels.
- Escalate privacy risks before scoring or publication.

## Prohibited Reviewer Actions

- Do not attempt to re-identify contributors.
- Do not search for people, schools, usernames, or links that appear in submissions.
- Do not copy reviewer-only records into public issues, docs, screenshots, or chats.
- Do not approve records that contain suspected direct or indirect identifiers.

## Review States

| State | Meaning | Next step |
| --- | --- | --- |
| `needs_privacy_review` | Anonymization completed but no human privacy check has happened. | Reviewer checks for remaining identifiers. |
| `needs_redaction_fix` | Reviewer found a privacy issue. | Return to anonymization rules or manual removal workflow. |
| `approved_for_scoring` | Privacy review passed for synthetic/demo or approved data. | Scoring engine can consume the record. |
| `approved_for_release` | Scored record passed release policy. | Dataset pipeline can aggregate it. |

## Disagreements

Disagreements should be tracked, discussed, and resolved through a documented calibration process.

## Calibration Draft

Reviewers should label the same synthetic examples before reviewing new data. The project
should track agreement rates, disagreement reasons, and examples that require policy
clarification. No public research claims should be made until calibration thresholds are
defined and met.
