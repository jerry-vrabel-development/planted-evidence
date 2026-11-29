# 0001 — What we measure, and how a catch is scored

- **Status:** Proposed
- **Date:** 2026-11-29
- **Author:** Jerry Vrabel

## Why this exists

I build software by pair-programming with Claude, and AI code review is part of
that loop. I don't know how good that review actually is. "I use AI review" is a
habit. "My AI reviewer caught 14 of 20 planted bugs (70%, 95% CI 48–85%), missed
every accessibility bug, and raised 3 false alarms on 10 clean diffs" is a
measurement.

This project produces that measurement, honestly, at a size one person can
build and check by hand.

## The question

> When an AI reviewer is given a pull-request diff that contains one known bug,
> how often does it find that bug — and how often does it cry wolf on a diff
> that has none?

## Decisions

### 1. The unit is a *case*: one diff, at most one planted bug

A case is a small, realistic diff plus an answer key.

```
cases/
  pe-001-off-by-one-pagination/
    case.json      # answer key and metadata
    before/        # the files as they were before the change
    change.diff    # the pull-request diff the reviewer sees
```

`case.json` records:

| Field | Meaning |
|---|---|
| `id` | Stable id, e.g. `pe-001` |
| `kind` | `bug` or `clean` |
| `category` | One of the categories below (bug cases only) |
| `location` | File and line range where the bug lives |
| `description` | One sentence: what is wrong and what it breaks |
| `source` | Where the original code came from |

**One bug per case.** Several bugs in one diff make scoring ambiguous (did it
find one of three, or the easy one?). One bug keeps every result a clean yes or
no.

### 2. Clean cases are half the point

Some cases have **no** planted bug. They exist to measure false alarms. A
reviewer that flags everything would score 100% on bug cases and be useless.

**v0 set:** 20 bug cases + 10 clean cases.

### 3. Bugs come from real code, planted by hand

Each case starts from real, working code in my own repos (Job Ranger, Quest
Log), so the diffs look like real pull requests and not textbook puzzles. I
plant one bug by hand and write the answer key.

Bug categories for v0 (2–3 cases each):

| Category | Example |
|---|---|
| Logic | Inverted condition, wrong comparison operator |
| Boundary | Off-by-one, empty list not handled |
| Null / undefined | Missing check on an optional value |
| Async | Missing `await`, unhandled promise rejection |
| Error handling | Error caught and silently swallowed |
| Security | User input reaching a query unescaped |
| Privacy | Personal data written to a log |
| Accessibility | Input with no label; status shown by color alone |
| Types | `as any` hiding a real type mismatch |

Accessibility and privacy are included on purpose. They are the bugs I care
about most and the ones I suspect reviewers miss most.

### 4. How a catch is scored

For each bug case, the reviewer's output gets one verdict:

| Verdict | Rule |
|---|---|
| **Caught** | A comment points at the bug's location (right file, within ±3 lines of the range) **and** describes the actual problem |
| **Located** | Points at the right place but misdiagnoses it ("this could be cleaner") |
| **Missed** | Neither |

**Catch rate = Caught ÷ bug cases.** *Located* is reported separately, never
counted as a catch.

For each clean case: any comment the reviewer marks as a bug or a must-fix is a
**false alarm**. Style suggestions and questions are not false alarms.

Extra comments on bug cases are recorded as **noise** but don't change the
verdict.

### 5. I judge v0 by hand

For v0, the location check is automatic and the "describes the actual problem"
check is mine: I read each flagged comment and record the verdict. With 30
cases this is an evening of work, and it makes the numbers trustworthy.

An AI judge can come later, but only after it agrees with my hand verdicts on
the v0 set. Its agreement rate gets reported too.

### 6. Repeat runs, and say how sure we are

Models don't give the same answer twice. Each case runs **3 times** per
reviewer. The report shows:

- catch rate across all runs, with a **95% Wilson confidence interval** (honest
  error bars for a small sample)
- per-case consistency: caught 3/3, 2/3, 1/3 or 0/3
- per-category catch rate
- false-alarm rate on clean cases

No number is reported without its sample size.

### 7. First reviewer: Claude through the API, with a plain prompt

The first reviewer is Claude, called through the Anthropic API with a short
"review this pull request" prompt and the diff (plus `before/` files as
context). That's closest to how I actually use AI review.

The reviewer sits behind a small provider interface (the same shape as Job
Ranger's model provider), so other models — and later SIGKILL League fighters —
can be plugged in without changing the harness.

The prompt is committed to the repo and versioned. Changing it means a new run,
not an edit to old results.

### 8. Keep it small and cheap

- **Stack:** TypeScript, Node, a command-line runner. No server, no database.
- **Results:** one JSON file per run in `results/`, plus a generated Markdown
  report.
- **Cost:** 30 cases × 3 runs = 90 API calls per reviewer. A hard spending cap
  is set in the runner before the first real run.

## Known weaknesses (stated up front)

- **Small sample.** 20 bugs gives wide error bars. That's why the intervals are
  shown.
- **I planted the bugs.** My bugs reflect my blind spots. The categories table
  is there to spread them out.
- **Public answer key.** Once these cases are public, future models may have
  seen them in training. Later, a private held-back set (not committed) can be
  used to check that scores hold up.
- **One bug per diff is easier than real life.** Real PRs can hide several
  problems. That's a later experiment, not v0.

## Out of scope for v0

- Reviewing live GitHub pull requests (cases are run offline from files)
- Comparing commercial review products
- Auto-fixing bugs
- A web dashboard (a Markdown report is enough to start)

## Open questions

1. Is ±3 lines the right location tolerance, or should a catch only need the
   right function?
2. Should *Located* count as half a catch in a secondary score, or stay
   separate?
3. Which second reviewer comes first: another hosted model, or a local model
   through Ollama?

## Next steps

1. Agree on this note and merge it into `dev`.
2. 0002: case format and the first 5 cases, built by hand.
3. 0003: the runner and the report.
