# Contributing

This skill is intentionally small: tailoring, gap analysis, outreach, and
tracking, done well, for one candidate at a time, with no server and no
telemetry. The most valuable contributions extend that scope without
compromising those constraints — see [`SKILL.md`](SKILL.md) for the
non-negotiables before proposing a change.

## Good first contributions

- **Board integrations** — a reference doc (`references/boards/*.md`)
  showing how to pull postings from a specific board's *official* API or
  RSS feed, and how to hand the result to the skill as pasted text.
  Scraping HTML in violation of a site's ToS will not be merged; see
  "What we won't merge" below.
- **Role-specific tailoring guides** — `references/tailoring-<field>.md`
  for fields with different resume conventions than software engineering
  (e.g. academic CVs, sales, design portfolios with visual work samples).
  Follow the structure of `references/tailoring.md`: what's allowed to
  change, what must never change, grounded in a profile.yaml-like source.
- **Better keyword matching** — `scripts/_common.py`'s tokenizer is
  intentionally naive (see "Known limitations" in `references/ats.md`).
  A synonym map (`k8s` ↔ `Kubernetes`), stemming, or smarter bigram
  extraction are all welcome, as long as the method stays explainable —
  no opaque ML scoring that can't produce a one-line rationale.
- **Localization** — the stopword list in `scripts/_common.py` and the
  outreach patterns in `references/outreach.md` are English-only.
- **Tests** — `scripts/` currently has none beyond manual runs. Small,
  dependency-free tests (stdlib `unittest`, fixture posting text) are
  very welcome.

## What we won't merge

- Scraping that violates a job board's Terms of Service. If a board has
  no official API or feed, the answer is "the user pastes the posting,"
  not a scraper.
- Anything that sends, applies, or posts on the user's behalf without an
  explicit review step. Every workflow in this skill produces a draft.
- Telemetry, analytics, or network calls of any kind from `scripts/`.
  They should work fully offline given local files.
- Hardcoded personal data, sample resumes with real people's information,
  or anything that turns this into a hosted/multi-user service. This
  stays a single-user, local-files skill.

## Development

The scripts are stdlib + PyYAML, no build step:

```bash
pip install pyyaml
python3 scripts/score_fit.py --posting some_posting.txt --profile templates/profile.example.yaml --criteria templates/criteria.example.yaml
python3 scripts/gap_report.py --posting some_posting.txt --profile templates/profile.example.yaml
```

When changing scoring or gap logic, update `references/ats.md` to match —
the method doc and the code should never drift apart; that's what keeps
the score explainable instead of a black box.

## Pull requests

- Keep `SKILL.md` under ~200 lines. If your change needs more explanation
  than that, it belongs in a new or existing file under `references/`.
- One concern per PR. A board integration and a tailoring guide are two
  PRs, not one.
- Describe what you tested manually, since there's no CI here yet.
