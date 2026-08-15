# Domain Glossary — {{PROJECT_NAME}}

The shared vocabulary of this project. Agents read this **first**, before any spec.

Why this file exists: most "the AI misunderstood the requirement" failures are actually
vocabulary failures. The model used the industry-generic meaning of a word where this
project has a narrower one. Fix the vocabulary and the misunderstandings stop.

Keep it short. If it grows past two screens, it has become a spec — move detail out.

---

## Rules for this file

- One term per heading. Define it in one or two sentences.
- Where a term is commonly confused with something else, say so explicitly.
- Record the **units**, **format**, and **allowed range** of any measurable term.
- If a term has a different meaning to the client than to engineers, record both.

---

## Terms

### {{TERM}}

{{One-sentence definition.}}

- **Not to be confused with:** {{the thing agents keep assuming it means}}
- **Represented in code as:** {{type or module}}
- **Constraints:** {{units, format, range, optionality}}

### {{TERM_2}}

{{Definition.}}

---

## Actors

| Actor | What they can do | What they can never do |
| --- | --- | --- |
| {{ACTOR}} | {{capability}} | {{prohibition}} |

---

## States and transitions

```
{{state}} → {{state}} → {{state}}
```

Any transition not drawn above is invalid and must be rejected by code, not by convention.

---

## Things that look optional but are required

List them here. This is the section that prevents an agent from "simplifying" a
requirement it did not understand.

- {{requirement}} — required because {{reason}}

## Things that look required but are optional

Equally important: this stops agents hard-coding an assumption that real data violates.

- {{field}} — genuinely optional; {{real example that proves it}}
