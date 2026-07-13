# End-To-End Demo

Draft developer walkthrough.

This document explains the current synthetic MVP path. It is not a production data flow
and must not be used with real contributor conversations.

## Current Demo Flow

```text
Portal-Frontend preview
  -> Anonymization-Service /anonymize
  -> NLP-Scoring-Engine baseline scorer
  -> Dataset-Publishing-Pipeline release builder
  -> Dashboard synthetic aggregate view
```

## 1. Portal Preview

Repository: `Portal-Frontend`

The portal repo currently shows the future connector/upload experience. It points users
to the live website at makeaivisible.org and explains that the final MVP should use
authorized connectors for major LLM platforms.

The file picker is a fallback preview. It does not upload or persist files.

## 2. Anonymization

Repository: `Anonymization-Service`

Run locally:

```bash
python -m venv .venv
source .venv/bin/activate
pip install -e '.[dev]'
uvicorn makeaivisible_anonymizer.main:app --reload
```

Submit the synthetic request:

```bash
curl -s http://127.0.0.1:8000/anonymize \
  -H 'content-type: application/json' \
  --data @examples/request.json
```

Expected behavior:

- direct identifiers are replaced with labels such as `[EMAIL_1]`
- response includes an opaque conversation UUID
- caller-supplied identifiers are rejected
- no raw input is persisted by the service baseline

## 3. Scoring

Repository: `NLP-Scoring-Engine`

Run:

```bash
python -m scoring_engine.cli examples/anonymized_conversation.json
```

Expected behavior:

- returns deterministic dimension scores
- includes evidence keywords
- marks output as `validated_for_claims: false`

## 4. Dataset Release

Repository: `Dataset-Publishing-Pipeline`

Run:

```bash
python -m release_builder.cli examples/reviewed_records.json --out-dir dist
```

Expected behavior:

- fails unless records are marked `approved_for_release`
- writes `aggregate_release.json`
- writes `DATASET_CARD.md`
- marks the synthetic release as not public-ready if below threshold

## 5. Dashboard

Repository: `Dashboard`

Run:

```bash
python3 -m http.server 8000
```

Open `http://127.0.0.1:8000`.

Expected behavior:

- reads synthetic aggregate data
- displays aggregate dimensions
- suppresses counts below `min_public_cohort`
- does not show individual records or quotes

## Demo Limitations

- Manual upload is only a fallback preview.
- Connectors are not implemented yet.
- PII detection is incomplete.
- Scoring is unvalidated.
- Dashboard data is synthetic.
- Governance docs require expert review before real submissions.
