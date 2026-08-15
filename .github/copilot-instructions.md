# Copilot Instructions

The full agent constitution for this repository is in [AGENTS.md](../AGENTS.md).
The domain glossary is in [CONTEXT.md](../CONTEXT.md).
Verified version and API facts are in [docs/STACK.md](../docs/STACK.md).

Read those before writing code. Do not duplicate their content here — this file is a
short, high-frequency reminder list, not a second source of truth.

Keep this under 30 lines. It is prepended to most requests; every line costs context on
every turn. Put only the rules that are violated often enough to be worth the tax.

Quick reminders:

- Package manager is **{{PACKAGE_MANAGER}}**. {{Exact invocation form.}} Never {{wrong form}}.
- {{The one version/model/API fact agents get wrong most often.}}
- Layers point downward only: {{L0}} → {{L1}} → {{L2}} → {{L3}} → {{L4}} → {{L5}}.
- Max 300 lines per file, 50 per function. One level of abstraction per function.
- Never invent a technical value, an API, or a version number. Fetch it or ask.
- Delegate spec lookups and broad searches to a read-only subagent. Keep raw search
  output out of this window; ask for a conclusion, not a transcript.
- One milestone per session. Verify with real command output before claiming done.
- {{The single most commonly broken domain rule.}}
