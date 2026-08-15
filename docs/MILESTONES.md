# Milestones

The unit of work is a **milestone**, not a task. A milestone is only valid if a machine
can prove it is finished.

## What makes a milestone valid

A milestone must satisfy all five:

1. **Vertical.** It delivers observable behaviour end to end, not a layer.
   "Add the database schema" is not a milestone. "Upload returns a stored, retrievable file" is.
2. **Small.** One session. If it needs two, it is two milestones.
3. **Gated by a command.** There is one command whose output proves it works.
4. **Observable.** The required observation is written down *before* building, in words
   specific enough that the result cannot be argued into passing.
5. **Ordered.** It depends only on milestones above it.

If you cannot write the gate command, you do not yet understand the milestone.
Stop and split it until you can.

## Anti-patterns

| Bad milestone | Why it fails | Fix |
| --- | --- | --- |
| "Set up the project" | No observable behaviour | Fold into the first vertical slice |
| "Refactor for clarity" | No gate | Make it behaviour-preserving with a before/after test run |
| "Improve error handling" | Unfalsifiable | "Invalid input returns a typed 4xx with a stable code" |
| "Finish the API" | Not one session | Split by endpoint or by scenario |

---

## Milestone table

| Id | Name | Gate command | Required observation |
| --- | --- | --- | --- |
| M0 | {{Scope and guardrails}} | {{command}} | {{what must be visible in the output}} |
| M1 | {{First vertical slice}} | {{command}} | {{observation}} |
| M2 | {{...}} | {{command}} | {{observation}} |
| M3 | {{...}} | {{command}} | {{observation}} |

**Deferred — do not build these:** {{list}}.
Naming them explicitly is what stops an agent from helpfully adding one.

---

## Per-milestone detail

### M0 — {{name}}

**Delivers:** {{one sentence of observable behaviour}}

**In scope**
- {{item}}

**Out of scope**
- {{item}}

**Gate**
```sh
{{command}}
```
**Required observation:** {{the exact thing that must appear. Not "it works".}}

**Tests that must exist afterwards**
- {{behaviour}} — fails if the feature is removed

**Known unknowns**
- {{question to resolve before or during, and who answers it}}

---

### M1 — {{name}}

{{repeat the same structure}}

---

## Completion log

Filled in as milestones land. This is the audit trail.

| Id | Completed | Commit | Evidence | Deviations from plan |
| --- | --- | --- | --- | --- |
| {{M0}} | {{YYYY-MM-DD}} | {{sha}} | {{gate output summary}} | {{what differed and why}} |
