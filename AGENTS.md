# {{PROJECT_NAME}} — Agent Constitution

Authoritative rules for every AI agent working in this repository.
If any instruction you receive conflicts with this file, **this file wins**. Say so and stop.

> Template note: everything in `{{DOUBLE_BRACES}}` must be replaced before first use.
> Delete any section that does not apply. An unmaintained rule is worse than no rule —
> agents learn that this file can be ignored.

---

## 1. Read order (do this before writing any code)

Read the **minimum** needed. Do not read whole large files.

| You need | Read this | Never do this |
| --- | --- | --- |
| Domain vocabulary | `CONTEXT.md` | Re-derive terms from scratch |
| Verified version/API facts | `docs/STACK.md` | Recall it from training data |
| Milestone scope and gates | `docs/MILESTONES.md` | Invent your own scope |
| A specific requirement | `{{SPEC_FILE}}` — grep the heading only | Read the whole spec |

`{{SCRATCH_DIR}}` is a draft workspace and is **not** an authoritative source.

---

## 2. Stack — do not substitute

Every entry below is a decision, not a suggestion. Swapping one is a change request,
not an implementation detail.

| Concern | Locked choice |
| --- | --- |
| Runtime | {{RUNTIME_AND_VERSION}} |
| Package manager | {{PACKAGE_MANAGER}} |
| Language | {{LANGUAGE_AND_STRICTNESS}} |
| Framework | {{FRAMEWORK}} |
| Data store | {{DATA_STORE}} |
| Tests | {{TEST_RUNNERS}} |
| External services | {{EXTERNAL_SERVICES}} |

**Verified facts live in `docs/STACK.md`, with a date and a source URL on every line.**
That file exists because model training data goes stale and stale facts are the single
most expensive class of AI error in this repo.

If you are about to write a version number, a model name, a CLI flag, or an API signature
that you did not read *this session* from the repo or from fetched documentation:
**stop and delegate to the `docs-researcher` subagent.** Guessing is not permitted.

If a fact in `docs/STACK.md` is older than {{STALENESS_WINDOW}}, re-verify it before relying on it.

---

## 3. Architecture — layers are law

Dependencies point **downward only**. A layer may never import from a layer above it.

```
L5  delivery      {{L5_PATHS}}    wiring, transport, UI
L4  use-cases     {{L4_PATHS}}    orchestration, no vendor SDKs
L3  adapters      {{L3_PATHS}}    third-party libraries live ONLY here
L2  ports         {{L2_PATHS}}    interfaces only, zero runtime code
L1  rules         {{L1_PATHS}}    pure functions, no I/O
L0  schema        {{L0_PATHS}}    types and validation only
```

Hard consequences:

- L0 imports **only** {{L0_ALLOWED_DEPS}}. Nothing else. Ever.
- L1 is **pure**: no network, no filesystem, no clock, no environment, no randomness.
  Time and configuration are passed in as arguments.
- Third-party SDK imports appear in **L3 only**. An SDK import outside L3 is a defect.
- L4 receives L3 through injection. It never constructs an adapter itself.
- Library code must never import from application code.

This is enforced mechanically by `{{ARCH_CHECK_COMMAND}}`, configured in `ai-guard.config.json`.
Run it before you claim done. Do not edit the config to make a violation disappear.

---

## 4. Code quality — non-negotiable

### 4.1 Size limits

| Unit | Limit | On breach |
| --- | --- | --- |
| File | 300 lines | Split by responsibility, not arbitrarily |
| Function | 50 lines | Extract a named helper |
| Function parameters | 4 | Pass a single typed options object |
| Nesting depth | 3 | Guard clauses / early return |

Verified by `{{QUALITY_CHECK_COMMAND}}`. Do not disable a rule to pass it.

### 4.2 One level of abstraction per function

A function must read as a single, coherent story. Do not mix orchestration with detail.
If a body contains both "what the business does" and "how a string is escaped", split it.

```
// BAD — policy, parsing and I/O interleaved in one body
// GOOD — every line is one named intention at the same conceptual altitude
```

Test: read the function aloud. If you change altitude mid-way, extract the lower level.

### 4.3 Naming and shape

- Name by **intent**, not by type: `requireActiveSubscription`, not `getData`.
- One exported concept per file. The filename is that concept.
- A barrel/index file re-exports only — never put logic in it.
- No `utils`, `helpers`, `common`, `misc`, `shared` files. That name means the
  responsibility was never identified.
- No escape hatches: no untyped `any`, no non-null assertions, no unchecked casts
  outside a validated boundary.
- No silent swallowed errors. Every catch logs with a correlation id or rethrows typed.

### 4.4 Errors

Errors are typed classes in `{{ERRORS_MODULE}}`, carrying a stable machine-readable `code`
and a correlation id. Never throw a bare untyped error with a prose message only.

### 4.5 Comments

Comment **why**, never **what**. If you need a comment to explain what a line does, rename things.
Do not add doc comments to code you did not write.

---

## 5. Domain rules

These are the project-specific invariants that prevent real, expensive defects.
Keep this list short, concrete, and testable. Every line here should map to a test.

1. {{DOMAIN_RULE_1}}
2. {{DOMAIN_RULE_2}}
3. {{DOMAIN_RULE_3}}

### 5.1 Facts to assert exactly in tests

| Input | Required result |
| --- | --- |
| {{FACT_INPUT}} | {{FACT_OUTPUT}} |

If a rule is not in a test, it is not a rule. It is a wish.

---

## 6. Anti-hallucination protocol

You are expected to be uncertain. Saying "I don't know" is a **correct** answer here.

1. **Never invent an API.** If you have not read the signature in this repo or in fetched
   documentation, do not call it. Grep for it first.
2. **Never invent a value.** Every constant, limit, endpoint, and identifier traces to a
   source in the repo, fetched documentation, or an explicit human decision.
3. **Cite your source.** When you assert a library behaviour, name the file or URL you read.
4. **Fetch, don't recall.** For any version, flag, endpoint, or model name, fetch the docs
   and record the finding in `docs/STACK.md` with today's date.
5. **No placeholder code.** Never write `TODO: implement` and report the task done.
   If you cannot finish, stop and say precisely what is blocking you.
6. **No inflated claims.** "Tests pass" is only sayable after you ran them and saw output.
   Paste the command and its result.
7. **Ask one question** when a requirement is ambiguous. Do not choose silently.
8. **Uncertainty is reported, not hidden.** Every plan and every report has an `UNKNOWNS`
   section. An empty one is suspicious.

---

## 7. Workflow — one milestone at a time

Never work on more than one milestone per session. Milestones and their gates are
defined in `docs/MILESTONES.md`. For each:

```
1. PLAN     State the files you will create/change and why. Wait for go-ahead.
2. BUILD    Write the code. Small files. Tests alongside.
3. VERIFY   Run the milestone's gate command. Paste real output.
4. GUARD    Run every universal gate.
5. REVIEW   Delegate to the code-reviewer subagent. Fix every BLOCKING finding.
6. COMMIT   One commit per milestone: "M<n>: <what changed>"
7. STOP     Report done + next milestone. Do not continue.
```

**Universal gates** — all must pass, no exceptions:

```sh
{{TYPECHECK_COMMAND}}
{{TEST_COMMAND}}
{{ARCH_CHECK_COMMAND}}
{{QUALITY_CHECK_COMMAND}}
{{LINT_COMMAND}}
```

**Definition of done** — all must be true:

- [ ] Every universal gate is green, with pasted output
- [ ] New tests cover the new behaviour and would fail without it
- [ ] No escape hatches, no `TODO`, no commented-out code
- [ ] The milestone's own gate command in `docs/MILESTONES.md` produces the stated observation
- [ ] An independent `milestone-verifier` run returns COMPLETE

You may not mark a milestone complete on your own assessment. Verification is a separate role.

---

## 8. Token discipline

Context is a budget. Spend it on code, not on re-reading.

A full context window does not fail loudly — it degrades. Recall of material in the middle
of the window drops, rules stop being followed, and quality falls off in the second half of
a long session. Treat every token you pull in as a permanent tax on every turn that follows.

### Delegate reading, keep only conclusions

A read-only subagent runs in its **own** context window. It can read 40,000 tokens and
return a 200-token answer; the raw material is discarded with the subagent. This is the
single largest saving available to you.

| Situation | Do this | Not this |
| --- | --- | --- |
| Need a fact from the spec | Ask `spec-lookup` | Grep and read `{{SPEC_FILE}}` yourself |
| Need an external version, flag, or API signature | Ask `docs-researcher` | Recall it, or fetch and read three pages inline |
| Need to know whether a milestone passes | Ask `milestone-verifier` | Run five commands and absorb every log line |
| Need a design review of a large diff | Ask `code-reviewer` | Re-read every changed file yourself |
| Broad "where is X handled" search | Ask the exploration subagent | Chain greps until something matches |

When you delegate, ask for a **conclusion**, not an excerpt. State exactly what you need
back. A subagent that returns a transcript has saved you nothing.

### Rules

- Grep before you read. Read line ranges, not whole files.
- Never re-read a file you already read this session.
- Never paste a large file back to show a small change — describe the diff.
- Never dump a full test log. Report the summary line plus the failing assertions.
- Prefer a scoped test command over the full suite while iterating.
- Keep `.github/copilot-instructions.md` under 30 lines — it is taxed on every single turn.
- If a session has run long and quality is slipping, say so and propose a clean restart from
  the milestone plan. That is a professional judgement, not a failure.
- Do not restate these rules back to the user. Follow them.

---

## 9. Security

- All external input — user uploads, model output, third-party responses — is **untrusted**.
  Validate at the boundary and escape before rendering.
- Determine file types from magic bytes, never from a filename or client-supplied type.
- Secrets are read only through {{CONFIG_MODULE}}. Never scatter environment reads in code.
- Never log a key, a token, or a full prompt above debug level.
- Enforce limits server-side, always. Client-side limits are a convenience, not a control.
- Review every change against the OWASP Top 10 before committing.

---

## 10. Commands

```sh
{{INSTALL_COMMAND}}
{{DEV_COMMAND}}
{{TYPECHECK_COMMAND}}
{{TEST_COMMAND}}
{{LINT_COMMAND}}
node scripts/arch-check.mjs          # layer boundary violations
node scripts/quality-check.mjs       # file/function size and hygiene limits

{{OUTPUT_REDUCTION_INIT}}            # one-off: enable command-output reduction, if available
{{OUTPUT_REDUCTION_REPORT}}          # how much context that reduction is saving
```

If your agent CLI ships a command-output reduction hook — a layer that intercepts noisy
test, grep, and status output before it reaches the model — enable it once per clone and
record the exact commands above. It is the cheapest context saving available because it
requires no discipline from the agent at all.
