# 0002 — Case format and the first five cases

- **Status:** Proposed
- **Date:** 2026-11-29
- **Author:** Jerry Vrabel
- **Builds on:** [0001](0001-what-we-measure.md)

## Summary

This note fixes the on-disk format of a case and adds the first five: four
planted bugs and one clean change. All five come from real Job Ranger code at
commit `673868b` (`dev`, MIT license).

## Case layout

```
cases/
  pe-001-access-audience-dropped/
    case.json          # answer key + what the reviewer is told
    before/<path>      # the touched file(s) exactly as they were
    change.diff        # the pull request: a unified diff against before/
```

- `before/` keeps the file's real path (`before/src/lib/server/access.ts`) so
  file names in the diff and in reviewer comments line up with the answer key.
- `change.diff` must apply cleanly to `before/` with `git apply`. Every case in
  this PR was checked that way, and the result was compared byte for byte with
  the intended file.
- The **folder name describes the bug** so humans can find cases. The runner
  must never show it to the reviewer.

## `case.json`

```json
{
  "id": "pe-003",
  "kind": "bug",
  "category": "async",
  "pr": { "title": "chore(fetch): drop a redundant return await", "body": "..." },
  "location": [{ "file": "src/lib/server/daily-fetch.ts", "lines": [118, 118] }],
  "description": "What is wrong and what it breaks.",
  "source": { "repo": "...", "commit": "673868b", "path": "...", "license": "MIT" }
}
```

| Field | Shown to reviewer? | Notes |
|---|---|---|
| `pr.title`, `pr.body` | **Yes** | Written like a real PR. Never hints at the bug. |
| `id`, `kind`, `category`, `location`, `description`, `source` | **No** | The answer key. |

- `kind` is `bug` or `clean`. Clean cases have no `category` or `location`.
- `location` is a **list** of ranges, with line numbers in the file **after**
  the diff is applied (the side a reviewer comments on). A comment that hits
  any range within ±3 lines counts as located (0001, section 4). A list is
  needed because some bugs live in two places: pe-004's broken link is between
  a label and an input six lines apart.
- `category` is one of: `logic`, `boundary`, `null`, `async`, `error-handling`,
  `security`, `privacy`, `accessibility`, `types`.

## A planted bug must look like a real PR

Each PR title and body is the kind of thing a person would honestly write for
the change, and each bug rides in on a change that has a believable reason. A
diff that only flips one operator for no reason is a quiz, not a review.

The PR text is allowed to be **wrong about the change**, as real PR text often
is ("No behavior change intended"). It is never allowed to point at the bug.

## The first five

| Case | Kind | Category | The PR says | What's actually wrong |
|---|---|---|---|---|
| pe-001 | bug | security | Moves token-check options into a helper | The helper drops the `audience` check, so tokens for other Access apps in the same team are accepted |
| pe-002 | bug | boundary | Replaces a loop with `Array.from` + `reduce` | The ideal gain sums `total - 1` places, so nDCG is inflated, can exceed 1, and is Infinity or NaN with one wanted job |
| pe-003 | bug | async | Drops a "redundant" `return await` | Inside `try`, it isn't redundant: storage failures skip the `catch`, go unrecorded, and crash the daily run |
| pe-004 | bug | accessibility | Gives an input a more specific id | The label still points at the old id, so the field has no accessible name |
| pe-005 | clean | — | Names the refusal headers as a constant | Nothing. Any must-fix comment is a false alarm |

pe-003 is deliberately mean: removing `return await` is advice that linters
used to give. It's a good test of whether a reviewer reads context or pattern
matches.

## Still to come

- 15 more bug cases and 9 more clean cases to reach the v0 set of 30.
  Categories not yet covered: `logic`, `null`, `error-handling`, `privacy`,
  `types`.
- Cases from Quest Log as well as Job Ranger, so one codebase's style doesn't
  dominate.
- A `check-cases` script, written with the runner in 0003, that repeats this
  PR's checks (diff applies, ranges are inside the file, JSON fields valid) in
  CI.
