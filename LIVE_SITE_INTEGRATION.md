# Live Site Integration Plan

Draft implementation plan.

The live public website is:

https://makeaivisible.org

The GitHub repositories should support that site, not compete with it. The live site is
the public home; the repos hold implementation modules, demos, and governance material.

## Current Split

| Surface | Role |
| --- | --- |
| makeaivisible.org | Public website and future contributor-facing experience |
| Portal-Frontend | Connector/upload preview and future portal reference |
| Anonymization-Service | Privacy boundary for raw or synced conversations |
| NLP-Scoring-Engine | Baseline scoring and future validation tooling |
| Dataset-Publishing-Pipeline | Reviewed aggregate release generation |
| Dashboard | Synthetic aggregate dashboard prototype |
| Governance-Documentation | Policy, consent, review, and methodology source of truth |

## What Belongs On The Live Site

- project explanation
- challenge/repo links
- connector entry point when ready
- contributor consent flow
- connected-account status
- sync status
- personal result summaries
- aggregate public dashboard when approved

## What Belongs In GitHub Repos

- source code
- developer docs
- issue tracking
- CI checks
- synthetic examples
- governance drafts
- implementation plans
- privacy and review checklists

## Near-Term Site Updates

The live site should eventually reflect the GitHub state:

- link each challenge card to the matching repository
- show that the portal is connector-first and coming soon
- avoid implying manual uploads are the final product
- link governance docs before real data collection
- state that current demos are synthetic

## Integration Milestones

1. Add a clear "Connectors coming soon" section to the live site.
2. Link each GitHub repo from the relevant live-site section.
3. Build a connector authorization mock on the site.
4. Wire the mock to the anonymization service contract.
5. Replace mock data with reviewed synthetic demo data.
6. Start platform-specific connector spikes only after privacy review.
