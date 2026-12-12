Quickstart:

```bash
npx skills add mattpocock/skills --skill=review-docs
```

```bash
npx skills update review-docs
```

[Source](https://github.com/mattpocock/skills/tree/main/skills/engineering/review-docs)

## What it does

`review-docs` answers one question per memory doc, with a diff as the input: does this change make the doc wrong or incomplete? It reports the doc, the section and the sentence to edit — and the replacement — and never touches the file. The docs it covers are `architecture.md`, `AGENTS.md`, `CONTEXT.md` and the ADRs, the four that no test enforces and no build fails on.

Its defining constraint is that **the diff decides, not the session**. It pins a fixed point, reads the shape of the change before the patch, and only opens a doc when the change hits one of four explicit triggers. That is what keeps it from turning into a prose rewrite of everything the agent happens to remember doing.

## When to reach for it

Type `/review-docs`, or the agent reaches for it automatically when a task fits — most often because [update-project-state](https://aihero.dev/skills-update-project-state) calls it on the work it is recording, so the normal path never asks you to type it.

Reach for it directly at the end of a phase, or whenever a change moved structure, standards, domain language or a real trade-off. For a review of the *code*, use [code-review](https://aihero.dev/skills-code-review) instead; for the whole knowledge base at once — contradictions between docs, not the effect of one diff — use [audit-project-knowledge](https://aihero.dev/skills-audit-project-knowledge).

## Four triggers, one table

A doc is in play only when the change hits its trigger. `architecture.md` for a module, dependency, data flow, infrastructure piece or platform boundary added, removed or reshaped. `AGENTS.md` for a rule that is now mandatory for every future change. `CONTEXT.md` for a new domain term, a renamed concept or a changed domain rule. `docs/adr/` for a decision that is hard to reverse, surprising without context, and the result of a real trade-off.

Everything else is a non-trigger, and saying so is part of the job: a one-off implementation choice, a local pattern, a temporary workaround, a bug fix that restores documented behaviour. An empty report is a valid result, not an invitation to invent work.

For each trigger it greps the module name, the term or the ticket number, reads that section only, and quotes the sentence that no longer holds — or names the statement the change now requires. A doc with two contradictory paragraphs is worse than a short one, so the report prefers deleting a stale sentence over appending a correction. It never writes a changelog line; the doc describes the system as it is now.

## It's working if

- Every "needs update" carries a quoted sentence from the doc and a proposed replacement, not just an area name.
- `architecture.md` and `AGENTS.md` come back as flags with an action — nothing was edited.
- `CONTEXT.md` and ADRs come back pointed at [grill-with-docs](https://aihero.dev/skills-grill-with-docs), which owns them.
- The diff's fixed point is named in the report, and the diff's unremarkable parts got no bullet at all.

## Where it fits

`review-docs` is a **sub-step of the chain**, called by `update-project-state` between marking the ticket done and the commit:

```txt
grill-with-docs → to-spec → to-tickets → implement → code-review → update-project-state (→ review-docs)
```

Its closest neighbour is [update-project-state](https://aihero.dev/skills-update-project-state), which owns the memory and delegates the doc judgement here; [grill-with-docs](https://aihero.dev/skills-grill-with-docs) is the skill that then *writes* the term or the ADR. When you're unsure which skill or flow fits, [ask-matt](https://aihero.dev/skills-ask-matt) routes you.
