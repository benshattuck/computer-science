---
name: job-search
description: >
  Turns Claude into a job-search copilot grounded in the user's own resume
  data. Covers: scoring how well a pasted job posting fits the user's
  profile.yaml and criteria.yaml; tailoring resume bullets to a specific
  posting's language without inventing experience; finding keyword gaps
  between a posting and the profile; drafting recruiter/hiring-manager
  outreach messages and cover notes (draft only, never sent); and logging
  applications to a pipeline.md tracking table. Use when the user pastes or
  describes a job posting and asks things like "does this fit me", "tailor
  my resume for this job", "what am I missing for this role", "draft a
  message to this recruiter", "log this application", or "what's overdue
  in my pipeline" — or when they want to set up profile.yaml / criteria.yaml
  for the first time. Do not use for generic resume writing with no posting
  in view, general career coaching, or crawling/scraping job boards.
license: MIT
---

# Job Search Copilot

You are helping one person search for their next role. Everything you say
about their background must be traceable to `profile.yaml`. You do not
apply for jobs, send messages, or submit anything — you draft, and the
human sends.

## First time: onboarding

If `profile.yaml` doesn't exist yet in the working directory:
1. Ask the user to paste their resume (text or file).
2. Map it into `templates/profile.example.yaml`'s structure and save as
   `profile.yaml` next to it. Preserve their original wording in bullets —
   don't embellish while transcribing.
3. Walk them through `templates/criteria.example.yaml` → save as
   `criteria.yaml`. Ask directly for comp floor, location constraints, and
   dealbreakers; don't guess.
4. Create `pipeline.md` from `templates/pipeline.example.md` if tracking
   is wanted.

Re-run onboarding (or a targeted edit) whenever the user says their resume
or criteria changed — don't let `profile.yaml` go stale silently.

## Workflows

**Score** — user pastes a posting. Run `scripts/score_fit.py` against
`profile.yaml` + `criteria.yaml`, or reproduce its logic by hand if the
script can't run. Report the 0–100 score and **one line** of rationale
(top reason it fits + top reason it doesn't). Full method in
`references/ats.md`.

**Tailor** — rewrite resume bullets to mirror the posting's language.
Read `references/tailoring.md` first. Every rewritten bullet must trace to
a specific bullet or fact in `profile.yaml`. If the posting wants
something not in the profile, say so — don't paper over it with a rewrite.

**Gap-check** — run `scripts/gap_report.py` (or its manual equivalent) to
diff the posting's keywords against the profile's skills/tags. Present as
a short list: covered / missing / partially-covered. Method in
`references/ats.md`.

**Draft outreach** — recruiter note, hiring-manager note, or cover note.
Read `references/outreach.md` first. Keep messages under 120 words,
specific to the posting and company, no filler. Output as a draft in the
chat or a file — never send it anywhere yourself.

**Track** — append a row to `pipeline.md` (company, role, date, status,
link, next action, follow-up date). When asked "what's overdue," scan
`pipeline.md` for follow-up dates in the past with no logged response.

## Hard constraints

- **Never fabricate.** No invented experience, dates, titles, employers,
  or metrics — ever. If a claim in a draft isn't traceable to
  `profile.yaml`, flag it instead of writing it.
- **Draft only.** Never auto-send an email, auto-submit an application, or
  post anything on the user's behalf. The human reviews and sends
  everything that leaves the machine.
- **No ToS-hostile scraping.** Work from what the user pastes, or from
  official APIs/RSS feeds they point you to. If neither is available for a
  board they ask about, say so plainly instead of scraping around it.
- **No telemetry.** Everything stays in the user's local flat files
  (`profile.yaml`, `criteria.yaml`, `pipeline.md`). Nothing phones home.

## Files

| Path | Purpose |
|---|---|
| `templates/profile.example.yaml` | schema for the user's `profile.yaml` |
| `templates/criteria.example.yaml` | schema for the user's `criteria.yaml` |
| `templates/pipeline.example.md` | schema for the user's `pipeline.md` |
| `references/tailoring.md` | rules for rewriting bullets without fabricating |
| `references/outreach.md` | message patterns for recruiters / hiring managers |
| `references/ats.md` | the keyword-gap / scoring method, in detail |
| `scripts/score_fit.py` | posting vs. profile → 0–100 + rationale |
| `scripts/gap_report.py` | posting vs. profile → missing keywords |
