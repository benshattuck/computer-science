# job-search

An open-source [Agent Skill](https://code.claude.com/docs/en/claude-code-on-the-web)
that turns Claude into a job-search copilot: fit scoring, resume tailoring,
keyword-gap analysis, outreach drafting, and application tracking — all
grounded in a resume file you own and control.

This is a skill, not an app. No server, no account, no database. Your data
lives in three flat files (`profile.yaml`, `criteria.yaml`, `pipeline.md`)
that you can read, edit, and version-control yourself.

## What it does

1. **Onboard** — parse your resume into `profile.yaml`, once.
2. **Score** — paste a posting, get a 0–100 fit score with a one-line why.
3. **Tailor** — rewrite bullets to match a posting's language, grounded
   strictly in `profile.yaml`. Nothing invented, ever.
4. **Gap-check** — see which keywords a posting wants that you don't have.
5. **Draft outreach** — a recruiter/HM message or cover note, under 120
   words, ready for you to review and send yourself.
6. **Track** — log applications to `pipeline.md`, get nudged on overdue
   follow-ups.

## What it deliberately doesn't do

- It doesn't scrape job boards. Paste a posting, or point it at an
  official API/RSS feed — see [`SKILL.md`](SKILL.md) for why.
- It doesn't send anything. Every message and application is a draft you
  review and act on yourself.
- It doesn't invent experience. If a claim isn't in `profile.yaml`, the
  skill won't write it — it'll tell you the gap instead.
- It doesn't phone home. No telemetry, no accounts, no hosted state.

## Install

Drop this directory into your skills folder:

```bash
git clone https://github.com/<you>/job-search ~/.claude/skills/job-search
```

Or if you're adding it to an existing skills checkout:

```bash
cp -r job-search ~/.claude/skills/job-search
```

The scripts need one dependency:

```bash
pip install pyyaml
```

## 60-second quickstart

1. Start a Claude session anywhere and say:
   > "Set up the job-search skill — here's my resume: [paste it]"

   Claude reads `SKILL.md`, walks you through building `profile.yaml` from
   your resume and `criteria.yaml` from a few quick questions (comp floor,
   location, dealbreakers), using `templates/*.example.yaml` as the schema.

2. Find a posting you're curious about and paste it in:
   > "Does this fit me?" [paste posting]

   Claude runs `scripts/score_fit.py` and gives you a score + one-line
   rationale.

3. If it's a decent fit:
   > "Tailor my resume for this" → grounded bullet rewrites, gaps flagged.
   > "What am I missing?" → `scripts/gap_report.py`'s keyword diff.
   > "Draft a note to the recruiter" → a short, specific, sendable draft.
   > "Log this in my pipeline" → a row appended to `pipeline.md`.

## Worked example

**You:**
> Set up job-search. Here's my resume: [pastes a resume for a backend
> engineer with 6 years of experience, mostly Python/AWS/payments work]

**Claude:** transcribes the resume into `profile.yaml` (preserving your
original bullet wording — nothing embellished), asks a handful of
questions to fill in `criteria.yaml` (comp floor? remote/hybrid/onsite?
any dealbreakers?), and confirms both files are saved.

**You:**
> Does this fit me? [pastes a "Senior Backend Engineer, remote, payments
> team, Python/Kafka/Postgres, Kubernetes a plus" posting]

**Claude:**
```
Fit score: 65/100
  keyword coverage: 25/60 (10 matched terms)
  title/seniority match: 20/20 (Senior Backend Engineer, senior)
  location fit: 20/20 (posting mentions 'remote')

Rationale: 65/100 — event-driven, kafka, mentorship
```

**You:** "What am I missing, and tailor my top 3 bullets for this."

**Claude:** runs the gap report (`kubernetes` isn't in your profile —
flagged, not fabricated), then rewrites three `profile.yaml` bullets to
foreground the payments/event-driven/Kafka overlap, showing you a
before/after so nothing sneaks in unreviewed.

**You:** "Draft a note to whoever's hiring for this, and log it as
applied."

**Claude:** drafts a sub-120-word outreach message referencing the
specific team and one real, matching accomplishment — for you to send —
and appends a row to `pipeline.md` with today's date and a follow-up
reminder a week out.

## Files

See [`SKILL.md`](SKILL.md) for the full workflow routing and hard
constraints, and [`references/`](references/) for the detailed method
docs (tailoring rules, outreach patterns, the keyword-gap algorithm).

## Contributing

Board integrations (official APIs/feeds only), role-specific tailoring
guides, and better keyword matching are all welcome — see
[`CONTRIBUTING.md`](CONTRIBUTING.md).

## License

MIT — see [`LICENSE`](LICENSE).
