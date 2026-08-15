# Verified Stack Facts

**Every line here has a date and a source URL. No line is written from memory.**

This file is the antidote to stale training data. Model weights are frozen months or years
before you use them, so an agent will confidently emit a version number, model name, or CLI
flag that was correct once and is now wrong. Those errors are expensive because they look
authoritative and they compile-adjacent — they fail late.

## How to use this file

- **Before writing** any version, model name, endpoint, CLI flag, or config key: check here.
- **Not here?** Delegate to the `docs-researcher` subagent, then record the answer here.
- **Older than {{STALENESS_WINDOW}}?** Re-verify before relying on it.
- **Contradicted by reality?** Correct the line, keep the old value in "Known-stale beliefs"
  so the same mistake is caught next time.

---

## Verified facts

| Fact | Value | Verified on | Source |
| --- | --- | --- | --- |
| {{Runtime LTS line}} | {{value}} | {{YYYY-MM-DD}} | {{url}} |
| {{Framework major version}} | {{value}} | {{YYYY-MM-DD}} | {{url}} |
| {{Model / API identifier}} | {{value}} | {{YYYY-MM-DD}} | {{url}} |
| {{CLI command that changed}} | {{value}} | {{YYYY-MM-DD}} | {{url}} |

---

## Known-stale beliefs — an agent will get these wrong

Each row is a real error that has already happened, or one that is likely given how
common the outdated form is. Where possible, add a matching entry to
`ai-guard.config.json` → `bannedPatterns` so the guard catches it mechanically.

| Common (wrong) belief | Current truth | Guarded by |
| --- | --- | --- |
| {{stale belief}} | {{truth}} | {{banned pattern / none}} |

> Example of the pattern this is guarding against, from a real project:
> an agent repeatedly wrote a model name that had been retired, and repeatedly used a
> package-manager flag from a different package manager. Both were then added as banned
> patterns, and the error stopped occurring — not because the model improved, but because
> the guard made the mistake unshippable.

---

## Deliberately deferred

Technologies discussed but **not** in scope. Listing them stops an agent from helpfully
introducing one.

| Technology | Status | Note |
| --- | --- | --- |
| {{tech}} | deferred | {{why, and what would trigger revisiting}} |

---

## Unverifiable

Things nobody could confirm. Say so rather than guessing.

- {{fact}} — could not verify because {{404 / undocumented / behind login}}
