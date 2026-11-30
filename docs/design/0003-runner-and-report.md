# 0003 — The runner, the reviewer and the report

- **Status:** Proposed
- **Date:** 2026-11-30
- **Author:** Jerry Vrabel
- **Builds on:** [0001](0001-what-we-measure.md), [0002](0002-case-format-and-first-cases.md)

## Summary

A small TypeScript command-line tool with three commands:

```
pe run      # send every case to the reviewer, save what it said
pe judge    # I give each finding a verdict, by hand
pe report   # turn verdicts into the numbers, as Markdown
```

Running and judging are separate on purpose. A run costs money and can't be
repeated exactly; judging is free and can be redone. Keeping them apart means a
mistake in judging never costs a second API bill.

## 1. What the reviewer sees

For each case, exactly this and nothing else:

- the PR title and body from `case.json`
- `change.diff`
- the full `before/` file(s), as context

It never sees the folder name, the case id, or any other field of `case.json`.
A test enforces this: it builds the reviewer's input for every case and fails
if any answer-key text (description, category, folder slug) appears in it.

## 2. The reviewer prompt

The prompt lives in `prompts/review-v1.md`, committed and versioned. It asks
for a plain, careful pull-request review: the kind I'd want from a colleague.
It does **not** mention planted bugs, evals, or that anything is being tested.

The reviewer answers in a fixed JSON shape (structured output):

```json
{
  "summary": "One or two sentences.",
  "findings": [
    {
      "file": "src/lib/server/daily-fetch.ts",
      "line": 118,
      "kind": "must-fix",
      "comment": "What is wrong and why."
    }
  ]
}
```

`kind` is `must-fix`, `suggestion` or `question`. Only `must-fix` findings can
be catches or false alarms (0001, section 4). A finding that doesn't fit the
shape is kept as raw text and counted as unusable, never silently dropped.

Changing the prompt means a new file (`review-v2.md`). Old results always
record which prompt produced them.

## 3. The model adapter

Copied from Job Ranger's `src/lib/models/` (types, `complete`, the dated price
table, the Anthropic adapter and its contract tests), with the source commit
recorded in a header comment. It calls the API with `fetch`, no SDK, and every
call is priced from the dated table. A model not in the table can't be called.

**First reviewer:** `claude-sonnet-5-5`, pinned. Haiku is too weak to be the
interesting first answer; Opus can be a later comparison.

## 4. The API key

- A **separate key** named `planted-evidence`, made in the Anthropic Console,
  so its spending shows separately from Job Ranger's and it can be revoked on
  its own.
- Stored in a local `.env` file. `.env` is in `.gitignore`, and the runner
  refuses to start if `git ls-files .env` shows it tracked.
- The key is never logged, never written to results, and never included in
  error messages. A test checks results files for the key's prefix.

## 5. The spending cap: $20

Two locks, because code can have bugs:

1. **In the runner (soft lock).** Before a run, it estimates the cost from the
   case sizes and the price table. It then adds up the recorded cost of every
   earlier run in `results/`. If *spent so far + this estimate* would pass
   **$20.00**, it refuses to start and says how much is left. During the run it
   checks the real cost after every call and stops if the cap is reached.
   The cap is a setting (`PE_SPEND_CAP_USD`, default `20`).
2. **In the Anthropic Console (hard lock).** A spend limit set on the workspace
   the key belongs to. This one holds even if the runner has a bug.

**Rough cost**, from the price table (Sonnet 5.5, $2 / $10 per million tokens)
and an estimated ~4,000 tokens in and ~1,500 out per call: about $0.02 a call.
The current 5 cases × 3 runs ≈ $0.35. The full v0 set (30 × 3) ≈ $2. That's an
estimate, not a promise; the real figure comes from the first run and goes in
the report.

## 6. Results on disk

```
results/
  2026-11-30T18-05-12Z-sonnet-5-5-review-v1/
    run.json        # model, prompt version + hash, case ids, runs per case,
                    #   price-table version, total cost, started/finished
    raw/pe-001-1.json  # the full answer for each call, as returned
    verdicts.json   # written by `pe judge`
    report.md       # written by `pe report`
```

Results are committed. They are the evidence behind every number, and they
contain nothing secret.

## 7. Judging

`pe judge` walks through each bug case, one at a time, in plain text:

- shows the answer key (the bug and its location)
- lists the reviewer's `must-fix` findings, marking which ones fall within ±3
  lines of a bug location ("near the bug" / "elsewhere": words, not color)
- asks me: **caught**, **located** or **missed**

For clean cases it lists every `must-fix` finding and I confirm each one as a
false alarm or not. Verdicts can be resumed and changed later. Judging takes
input from the keyboard only, one question at a time, so I can stop and pick
up where I left off.

## 8. The report

`report.md` shows, with sample sizes on every line:

- catch rate across all runs, with a 95% Wilson interval
- per case: caught in 3/3, 2/3, 1/3 or 0/3 runs
- per category
- false-alarm rate on clean cases
- unusable answers, if any
- the real cost of the run and the cost per case

Tables only, readable as plain text. No chart in v0.

## 9. Testing (before any real API call)

- A **fake reviewer** (no network, no cost) with scripted answers: always
  right, always silent, wrong file, right file but wrong line, broken JSON.
  These drive the tests for run, judge and report end to end.
- The adapter keeps Job Ranger's contract tests, run against recorded
  fixtures.
- Unit tests for the Wilson interval (checked against known values), the
  ±3-line location check, and the spend-cap arithmetic, including "exactly at
  the cap".
- CI (GitHub Actions) runs lint, type-check and tests on every PR. It never
  has an API key.

The first real run happens only after all of that is green, on the current
five cases.

## Out of scope for 0003

- An AI judge (0001, section 5: only after it agrees with my verdicts)
- Other providers or models
- A web view of results

## Open questions

1. Is Sonnet 5.5 the right first reviewer, or do you want Opus as the first
   number (higher cost per call, still well inside the cap)?

## Decided: a shakedown run first

The first real run does **1 run per case**, as a shakedown. Its purpose is to
find problems in the prompt, the answer format and the judging steps while
there are only 5 reviews to judge, not 15. Its numbers are **not reported** as
results; its folder is named `…-shakedown` and the report says so at the top.

After fixing what the shakedown shows, the first reported run uses 3 runs per
case. Expected cost for both together: under $0.50.

## Plan

1. This note.
2. PR: project setup, adapter copied from Job Ranger, fake reviewer, `pe run`
   with the spend cap, tests and CI.
3. PR: `pe judge` and `pe report`, tests.
4. Shakedown run (1 per case) on the five cases; fix what it shows.
5. First reported run (3 per case); results and report committed.
