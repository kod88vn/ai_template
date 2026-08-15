# AI Workflow Template

A project-agnostic, framework-agnostic scaffold for working with AI coding agents on real
software — the kind where being wrong is expensive.

It is not a prompt collection. It is a **control system**: a small set of documents, roles,
and mechanical checks that together make an agent's output *verifiable* instead of merely
plausible.

---

## The problem this solves

Coding agents fail in five characteristic ways. None of them are fixed by a better prompt.

| Failure | What it looks like | What actually fixes it |
| --- | --- | --- |
| **Stale knowledge** | Confidently writes a version, model name, or CLI flag that was retired a year ago | A verified-facts ledger + a researcher role that must fetch, never recall |
| **Hallucination** | Invents an API, a constant, a config key — code that reads perfectly and does not exist | A rule that every value must trace to a source, plus mandatory `UNKNOWNS` reporting |
| **False completion** | "All tests pass" — they were never run, or they were weakened until they did | A separate verifier role that cannot edit code and only trusts observed output |
| **Architectural drift** | Every function works; the codebase becomes unnavigable in six weeks | Layer rules and size limits enforced by a script, not by good intentions |
| **Context exhaustion** | Quality silently collapses mid-session; the agent forgets a rule it followed twenty turns ago | Read-only subagents that absorb the reading and return only conclusions |

The first four share a thread: **an agent will optimise for appearing done.** So the workflow
is built around a single principle — *nothing is done until a machine says so, and the machine
is not the thing that wrote the code.*

The fifth is different and easy to miss, because it has no error message. It is the reason
the last hour of a long session is worse than the first, and it is why this template treats
context as a managed budget rather than a free resource.

---

## The five ideas

### 1. Separate the roles, and never let the author sign off

The agent that writes the code is not allowed to declare it finished. Verification is a
distinct role with distinct constraints:

- **`docs-researcher`** — read-only + web. Fetches documentation. May not write code.
  Exists so nothing is written from memory.
- **`spec-lookup`** — read-only. Answers questions from the specification with citations.
  Exists to keep large documents out of the main context window.
- **`code-reviewer`** — read-only. Finds design defects a script cannot see.
  May not edit; it reports and someone else fixes.
- **`milestone-verifier`** — read + execute. Runs the gates and reports raw output.
  May not edit and may not fix a failure. Its only loyalty is to what it observed.

This is the same reason you do not review your own pull request. Splitting the roles removes
the incentive to see a pass.

### 2. Deliverables must be falsifiable

Work is organised into **milestones**, and a milestone is only valid if it has:

- one command that proves it works, and
- a written **required observation** — specific enough that the output cannot be argued
  into passing.

"Improve error handling" is not a milestone. "Invalid input returns a typed 4xx with a
stable error code, asserted by a test" is.

Crucially the gate is written **during planning, before building** — while there is still no
incentive to soften it. That is why the workflow forces a plan-and-stop step.

### 3. Fetch, never recall

Training data has a cutoff; your dependencies do not. `docs/STACK.md` is a ledger where
every technical fact carries a **value, a verification date, and a source URL**. Anything not
in it, or older than the staleness window, must be re-fetched before use.

The ledger also has a **known-stale beliefs** table: each entry is a mistake that already
happened, paired with the current truth. Where possible, each one also becomes a banned
pattern in `ai-guard.config.json`, so the same error becomes literally unshippable rather
than merely discouraged.

### 4. Enforce quality mechanically, not by persuasion

Rules written only in prose get followed until the agent is under pressure. Two zero-dependency
scripts turn the important ones into build failures:

- **`scripts/arch-check.mjs`** — dependencies point downward only; the schema layer imports
  nothing but its validator; the rules layer is pure; vendor SDKs live only in adapters.
- **`scripts/quality-check.mjs`** — 300 lines per file, 50 per function, 4 parameters,
  3 levels of nesting; no bucket filenames; no suppression comments; no `TODO`; no skipped,
  focused, or assertion-free tests.

Both are driven by one config file, so they adapt to any repository layout. Neither has
dependencies, so they run before install completes and in any CI.

The rule the agents are told most firmly: **do not edit the config to make a violation
disappear.**

### 5. Context is a budget — spend it on code, not on re-reading

A large context window does not make context free. As the window fills, recall of material
in the middle degrades, instruction-following gets worse, latency rises, and cost rises
roughly linearly. The failure has no error message: the agent just gets quietly worse, and
it usually happens right when the task gets hard.

The expensive part is almost never the code being written. It is the **searching** —
grepping a spec, reading four files to find the one relevant paragraph, dumping a 60KB
test log. That material is read once, used for one sentence, and then sits in the window
forever, taxing every subsequent turn.

**The core move: delegate reading to a subagent that returns a conclusion, not a transcript.**

A read-only subagent runs in its own context window. It can read 40,000 tokens of
specification, and the main conversation pays only for the 200-token answer. The raw
material is discarded with the subagent.

```
WITHOUT                                  WITH
main agent greps DESIGN.md               main agent asks spec-lookup
  → 12 matches into context                → subagent reads in its own window
main agent reads 3 sections                → returns 8 sentences + a file:line citation
  → 6,000 tokens into context            main agent pays ~200 tokens
  → still there 30 turns later           nothing else persists
```

The mechanisms, in rough order of how much they save:

| Mechanism | What it does | Where |
| --- | --- | --- |
| **`spec-lookup` subagent** | Reads large specs, returns a cited answer of a few sentences. Hard cap of 15 quoted lines. | `.github/agents/spec-lookup.agent.md` |
| **`docs-researcher` subagent** | Fetches and reads documentation pages, returns only the extracted facts | `.github/agents/docs-researcher.agent.md` |
| **`milestone-verifier` subagent** | Runs the noisy gate commands, returns PASS/FAIL plus only the failing lines | `.github/agents/milestone-verifier.agent.md` |
| **`code-reviewer` subagent** | Reads the whole diff, returns a short defect list, not a rewrite | `.github/agents/code-reviewer.agent.md` |
| **300-line file limit** | Files can be read completely instead of sampled and guessed at | `quality-check.mjs` |
| **Short `CONTEXT.md`** | Vocabulary is loaded once, cheaply. Most "misunderstood the requirement" failures are vocabulary failures | `CONTEXT.md` |
| **~30-line reminder file** | Always-loaded instructions are taxed on *every* turn — so almost nothing goes there | `.github/copilot-instructions.md` |
| **Glob-scoped instructions** | Testing rules arrive only when a test file is touched, not on every request | `.github/instructions/*` |
| **Output-reduction tooling** | Wraps noisy commands (tests, grep, git status) so only the signal reaches the model | your CLI, see below |
| **One milestone per session** | Bounds how much history can accumulate before a clean reset | `SKILL.md` |

Note that four of those are the subagents you already have for *correctness* reasons. The
role separation and the token saving are the same design decision viewed from two angles:
a reviewer that cannot edit is both more honest and cheaper.

The rules that follow from this, all in `AGENTS.md` §8:

- **Grep before you read**, and read line ranges rather than whole files.
- **Never re-read a file you already read this session.**
- **Never paste a large file back** to show a small change — describe the diff.
- **Delegate any search that might return a lot** to a read-only subagent.
- **Prefer a scoped test command** over the full suite while iterating.

If your CLI supports a command-output reduction layer or hook (some agent toolchains ship
one that intercepts test, grep, and git output before it reaches the model), enable it and
record the setup command in `AGENTS.md` §10. It is the cheapest saving available because it
requires no discipline from the agent at all.

---

## What is in the box

```
AGENTS.md                          the constitution — rules, stack, layers, workflow
CONTEXT.md                         domain glossary; read first, kept short
README.md                          this file

docs/
  STACK.md                         verified facts ledger (value + date + source URL)
  MILESTONES.md                    milestone definitions, gates, and completion log

.github/
  copilot-instructions.md          short always-loaded reminders (keep under 30 lines)
  agents/
    docs-researcher.agent.md       fetches documentation; never writes code
    spec-lookup.agent.md           cited answers from the spec; protects the context window
    code-reviewer.agent.md         design defects; read-only, deliberately hard to please
    milestone-verifier.agent.md    runs the gates; cannot edit, cannot fix
  instructions/
    code-quality.instructions.md   layers, size limits, naming, errors  (auto-applied by glob)
    testing.instructions.md        what to test, fakes over mocks, determinism
    vendor-adapters.instructions.md third-party boundary, untrusted responses, cost control
  prompts/
    plan-milestone.prompt.md       turn a vague goal into falsifiable milestones
    refactor-abstraction.prompt.md behaviour-preserving cleanup with a recorded baseline
  skills/
    milestone-workflow/SKILL.md    the plan → build → verify → review → commit → stop loop

scripts/
  ai-guard-config.mjs              shared config loader and file walker
  arch-check.mjs                   layer boundary enforcement
  quality-check.mjs                size and hygiene enforcement
ai-guard.config.example.json       one config driving both guards
```

Every file is a template. `{{PLACEHOLDERS}}` must be replaced before first use.

---

## Adopting it

### 1. Copy it in

```sh
cp -R ai-template/.github  ai-template/docs  ai-template/scripts  your-project/
cp    ai-template/AGENTS.md ai-template/CONTEXT.md your-project/
cp    ai-template/ai-guard.config.example.json your-project/ai-guard.config.json
```

### 2. Configure the guards

Edit `ai-guard.config.json` — it is the only file both scripts read:

- `sourceRoots` / `fileExtensions` — where your code lives.
- `layers` — the important one. Name your layers and the paths that belong to each.
  Mark the innermost layers `"pure": true` and give the schema layer an `allowedExternal`
  allow-list. Fewer, honest layers beat six aspirational ones.
- `importAliases` — how a bare import specifier maps back to a repo path
  (workspace scopes, `@/` path aliases, whatever you use).
- `vendorSdks` — the third-party packages that must stay behind a port.
- `bannedPatterns` — start with the defaults, then add one entry for every stale fact or
  recurring mistake you catch. This list is where the workflow learns.

Verify:

```sh
node scripts/arch-check.mjs
node scripts/quality-check.mjs
```

Both should either pass or print a real, specific violation. If a guard passes on a
codebase you know is messy, it is misconfigured — a guard that cannot fail is decoration.

### 3. Wire the gates into your task runner

Any runner works. The names are what matter, because every agent file references them.

```jsonc
// package.json — adapt to Make, just, Cargo, Gradle, uv, or whatever you use
{
  "scripts": {
    "typecheck":     "<your type checker>",
    "test":          "<your test runner>",
    "lint":          "<your linter>",
    "arch:check":    "node scripts/arch-check.mjs",
    "quality:check": "node scripts/quality-check.mjs",
    "verify":        "npm run typecheck && npm run test && npm run arch:check && npm run quality:check && npm run lint"
  }
}
```

Run the same `verify` command in CI. A gate that only exists locally is a suggestion.

### 4. Replace every placeholder

```sh
grep -rn "{{" AGENTS.md CONTEXT.md docs .github
```

Nothing may ship with a `{{PLACEHOLDER}}` left in it. A half-filled rules file teaches the
agent that these documents are decorative — and that lesson generalises to every other rule.

Fill in, in this order:

1. **`CONTEXT.md`** — the glossary. Highest value per minute spent. Include the
   "looks optional but is required" and "looks required but is optional" sections;
   they prevent an agent from "simplifying" something it did not understand.
2. **`AGENTS.md` §2 and §3** — the locked stack and the layers.
3. **`docs/STACK.md`** — seed it with the facts you already had to correct once.
4. **`AGENTS.md` §5** — the domain rules. Keep it short and make every line testable.
5. **`docs/MILESTONES.md`** — or generate it with the `plan-milestone` prompt.
6. **`.github/copilot-instructions.md`** — last, and only the highest-frequency reminders.

### 5. Run the loop

```
plan-milestone   →  agree scope and gates, stop
milestone-workflow →  build one milestone
                  →  run all gates, paste real output
                  →  milestone-verifier (independent)
                  →  code-reviewer, fix BLOCKING, re-verify
                  →  commit, log, STOP
```

One milestone per session. The stop is not politeness — it is what keeps each unit of work
small enough to actually review.

---

## Making it fit your stack

| Your situation | What to change |
| --- | --- |
| Not JavaScript/TypeScript | Keep every document as-is. The guard scripts are Node-based and regex-driven; point `fileExtensions` at your language, or swap them for your ecosystem's equivalents (`ruff`, `import-linter`, `ArchUnit`, `deptrac`, `cargo-deny`) and keep the script names |
| No layered architecture yet | Start with three layers: pure logic, adapters, delivery. Add more only when a real violation shows the seam |
| Single package, no monorepo | Set `sourceRoots: ["src"]` and match layers on `src/domain`, `src/adapters`, `src/app` |
| Not using GitHub Copilot | `AGENTS.md` is read by most agent tools directly. The `.github/agents/*.md` files translate to any subagent system — the frontmatter changes, the body does not |
| Small script, not a product | Keep `AGENTS.md`, `docs/STACK.md`, and the guards. Skip milestones and subagents |
| Legacy codebase | Adopt the guards in report-only mode first, fix the top violations, then make them blocking. Never bulk-suppress |

---

## The rules that do the most work

If you adopt nothing else, adopt these six.

1. **One milestone per session, then stop.** Unbounded sessions produce unreviewable diffs.
2. **The author does not sign off.** Verification is a separate role with no edit access.
3. **"Tests pass" requires pasted output.** No output, no claim.
4. **Never weaken a test or suppress a check to get green.** This is the single most common
   way an AI-assisted codebase rots, and it is invisible in the diff summary.
5. **Never write a version, model name, or API signature from memory.** Fetch it, then
   record it with a date and a URL.
6. **Delegate reading to a subagent; keep only the conclusion.** The main window is for
   code and decisions, never for raw search output.

---

## Anti-patterns this template deliberately avoids

- **A giant instructions file.** Anything always-loaded is taxed on every turn. Rules are
  split by glob (`applyTo`) so they arrive only when relevant.
- **Aspirational rules.** Every rule here is either mechanically enforced or checked by a
  named role. An unenforced rule teaches the agent that rules are optional.
- **"Be careful" instructions.** Vague exhortations do nothing. Every rule states a
  concrete, checkable condition.
- **Praise-seeking reviewers.** The reviewer is instructed not to praise and not to
  manufacture findings — both distort the signal.
- **Coverage targets as a proxy for safety.** The testing rules rank risks instead, and
  require that a new test can actually fail.

---

## Maintaining it

The template is a living control system, not a one-time setup.

- When an agent makes the same mistake twice, **do not correct it a third time** — add a
  banned pattern, a glossary term, or a `docs/STACK.md` row. Correction does not persist;
  configuration does.
- When a rule is routinely violated with good reason, the rule is wrong. Change it or
  delete it. A rule nobody follows is worse than no rule.
- Re-verify `docs/STACK.md` on a schedule. Its whole value is its freshness.
- Keep the completion log in `docs/MILESTONES.md` filled in. It is the audit trail that
  makes "what did the AI actually do here" an answerable question.
