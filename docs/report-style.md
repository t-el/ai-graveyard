# AI Graveyard & Oracle: Report Style Guide

The spec every daily report follows. Reference example: `content/reports/2026-11-27.md`.

**Concept.** Each day, grade ONE specific, real, verifiable AI claim, prediction or product launch made **6–24 months before** the report date (by a CEO, lab, analyst, pundit or company) against what actually happened since. Exact quote with a link, sourced outcome, a verdict and a 0–10 score. Then update the leaderboard.

## 1. Files (both in the same commit)

- Report: `content/reports/YYYY-MM-DD.md` (date in **Africa/Casablanca**).
- Leaderboard: append one entry to `data/leaderboard.yaml` (see §6).
- UTF-8, LF, no raw HTML. One report per day.

## 2. Front matter (YAML, exact keys)

```yaml
---
title: "<Claimant>'s <short claim>: <Verdict>"     # e.g. "Dario Amodei's '90% of code' call: Too early", ≤ 90 chars
date: 2026-11-27T10:00:00+00:00          # ISO 8601, never in the future
lastmod: 2026-11-27T10:00:00+00:00
description: "<140–160 chars: who claimed what, when, and the verdict + score>"
summary: "<1 sentence ≤ 200 chars for list pages>"
claimant: "Dario Amodei"                  # person, or the org if no single person said it
org: "Anthropic"
said_on: "2025-03-10"                     # date the claim was made (YYYY-MM-DD)
due_by: "2026-03-10"                      # deadline implied by the claim, or "undated"
verdict: "Too early"                      # exactly one of the six verdicts in §4
score: 5.5                                # 0–10, half points allowed, = sum of the rubric
tags: ["Anthropic", "AI Coding", "Predictions"]   # 4–8, Title Case
categories: ["Verdict"]                   # always exactly this
keywords: ["<3–6 search phrases>"]
ShowToc: true
TocOpen: false
draft: false
---
```

The cover is generated at build time and prints `Verdict: <verdict> · <score>/10`, so `verdict` and `score` must be set.

## 3. Body: section order (H2 headings, exact text)

1. `## The claim`: the exact quote as a blockquote, including any hedge or qualifying sentence that changes its meaning. Then one line: `— <Name>, <role>, <venue>, <Mon D, YYYY> ([source](url))`. Then **Due by:** and **What would count as true:** (one sentence defining the test before looking at the outcome).
2. `## Context`: 2–4 sentences. What was happening when it was said, and what the claim was reacting to. No outcome yet.
3. `## What actually happened`: 4–8 bullets of evidence, each with a date and a source link. Prefer primary data (company reports, filings, official statistics, papers). Include evidence that cuts *both* ways. Include the claimant's own later statements when they exist, labeled as such.
4. `## Scorecard`: a Markdown table with exactly these rows and a one-line reason for each:
   ```markdown
   | Part | Score | Why |
   |---|---|---|
   | Direction | x / 3 | … |
   | Magnitude | x / 3 | … |
   | Timing | x / 3 | … |
   | Testability | x / 1 | … |
   | **Total** | **x / 10** | |
   ```
5. `## Verdict`: first line `**<Verdict> · <score>/10**`, then one paragraph explaining it in plain words.
6. `## Fair to say`: 2–4 bullets steelmanning the claim: what it got right, the hedges, measurement problems, and what would change the grade later (a re-grade date if it's still open).
7. `## Sources`: `- Publisher — [Title](url) (Mon D, YYYY)`, the original claim first.
8. Closing italic line: `*We grade claims, not people. Quotes are verbatim from the linked sources; scores follow the published rubric. Spot an error? Email elkarroumytaha@gmail.com and we'll correct it on the page and in the leaderboard.*`

Length: 800–1,400 words.

## 4. Verdict scale

| Verdict | Rule |
|---|---|
| **Nailed it** | Total 9–10. |
| **Mostly right** | Total 7–8.5. |
| **Too early** | Direction ≥ 2.5 AND Timing ≤ 1, total 3–7. *(Takes precedence over Half right and Missed.)* |
| **Half right** | Total 4.5–6.5 and not Too early. |
| **Missed** | Total 2–4 and not Too early. |
| **Dead on arrival** | Total 0–1.5, or a product launch that was discontinued or never shipped as announced. |

## 5. Scoring rubric (0–10, half points allowed)

- **Direction (0–3)**: 3 = moved clearly the way claimed; 2 = mostly; 1 = mixed or flat; 0 = moved the other way.
- **Magnitude (0–3)**: 3 = reached the claimed level; 2 = close (within about a quarter of it, or reached in the claimant's own domain only); 1 = well short; 0 = nowhere near.
- **Timing (0–3)**: 3 = by the stated date; 2 = up to 25% late; 1 = later than that but has since happened, or happened only partly by the deadline; 0 = not happened by the report date. Undated claims: judged against "by report date" and marked undated.
- **Testability (0–1)**: 1 = specific and checkable as stated; 0.5 = checkable after reasonable interpretation (state your interpretation in "What would count as true"); 0 = vague.
- Hedges ("may", "could") are quoted and noted, and don't change the score.

## 6. Leaderboard update rule

Every report appends **exactly one** entry to the end of `data/leaderboard.yaml`, in the same commit as the report:

```yaml
  - date: "2026-11-27"                 # report date (= filename date)
    report: "/reports/2026/11/27/"     # report permalink path, leading and trailing slash
    claimant: "Dario Amodei"           # must match front matter exactly (same spelling every time, for aggregation)
    org: "Anthropic"
    claim: "<≤ 100-char plain summary of the claim>"
    said_on: "2025-03-10"
    due_by: "2026-03-10"               # or "undated"
    verdict: "Too early"               # one of the six verdicts, exact spelling
    score: 5.5                         # number, same as front matter
```

- Never delete or reorder entries. Never change a past score except to correct a factual error. If you correct one, edit the entry in place, add `corrected: "YYYY-MM-DD: <what changed>"`, and add a correction note at the end of that report.
- The `/leaderboard/` page (`layouts/leaderboard.html`) aggregates automatically per `claimant`: number of claims, average score, last graded date. Nothing else to edit.
- Re-grading the same claim later is a new entry with a new report.

## 7. Picking the claim

- Made 6–24 months before the report date, with a verifiable original source (transcript, video with timestamp, post, filing, press release). Skip paraphrases with no original.
- Prefer claims with a stated timeframe and a measurable outcome. Rotate across CEOs, labs, analysts, pundits and companies, optimists and skeptics, and products as well as predictions (launch promises count: "shipping to everyone in Q2", "available in 50 countries"). Don't grade the same claimant twice within 14 days.
- Don't pick claims about private individuals, health or legal matters of a person, or anything whose outcome rests on unverifiable rumor.

## 8. Fairness and defamation guardrails

- Quote verbatim. Don't truncate a quote in a way that changes its meaning; include qualifiers.
- Grade the statement, never the person: no words like "liar", "con", "fraud", "delusional", "grifter", and no speculation about motives.
- Attribute outcome claims to their sources, and separate measured facts from estimates.
- When evidence is thin, say so and score conservatively; don't fill gaps with assumption.

## 9. Publishing checklist

- [ ] Claim is 6–24 months old; quote verified verbatim at the linked source
- [ ] Front matter has `claimant`, `org`, `said_on`, `due_by`, `verdict`, `score`
- [ ] Section headings exactly as in §3; scorecard total = sum = front matter `score`; verdict follows §4
- [ ] One new entry appended to `data/leaderboard.yaml`, matching front matter
- [ ] All links resolve; no raw HTML
- [ ] `hugo --minify` builds with no errors
- [ ] Commit message: `report: YYYY-MM-DD`, with both files in one commit, pushed to `main` (triggers deploy)
