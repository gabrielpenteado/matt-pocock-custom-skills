Quickstart:

```bash
npx skills add gabrielpenteado/matt-pocock-custom-skills --skill=prime
```

```bash
npx skills update prime
```

[Source](https://github.com/gabrielpenteado/matt-pocock-custom-skills/tree/main/skills/engineering/prime)

## What it does

`prime` orients a fresh session on a ticket-based project and names its **frontier** — the first open, unblocked, unclaimed ticket — then stops. It never implements, and it never writes: no code, no docs, nothing that touches your uncommitted changes.

It loads context in layers rather than all at once. A short core is always read; everything else is pulled in only when the candidate ticket needs it, or when the docs look unreliable. What the docs say stays **documented** until it's checked against the tracker, git, or code, and the report keeps the two apart.

## When to reach for it

You invoke this by typing `/prime` — the agent won't reach for it on its own.

Reach for it at the start of a fresh session on a project already running the ticket flow, before you run [implement](https://aihero.dev/skills-implement). It isn't an entry point: on a new repo, or one that hasn't entered the flow yet, start with [setup-matt-pocock-skills](https://aihero.dev/skills-setup-matt-pocock-skills), then [grill-with-docs](https://aihero.dev/skills-grill-with-docs). If you're already mid-session with fresh context, skip it.

## Prerequisites

The repo has been configured by [setup-matt-pocock-skills](https://aihero.dev/skills-setup-matt-pocock-skills), so `docs/agents/issue-tracker.md` tells `prime` where tickets live. Without it, `prime` stops and points you back to setup rather than exploring the repo.

## Verify, don't trust

`project-state.md` is only the first guess at the frontier. `prime` checks that candidate at the tracker — open, unblocked, unclaimed — and if it's already done, blocked, or claimed, walks forward to the real one and flags the stale state. Checking the tracker is the one thing it never skips to save reads.

## It's working if

- It ends with one named ticket (or a plain "none ready") and stops.
- It reads `architecture.md`, `CONTEXT.md`, or source files only when the ticket called for them.
- A stale `project-state.md` gets flagged, not repeated.

## Where it fits

`prime` is a chain step at the start of each session, ahead of the build loop:

```txt
prime → implement → code-review → update-project-state
```

Its key neighbours are [implement](https://aihero.dev/skills-implement), which builds the ticket `prime` names, and [to-tickets](https://aihero.dev/skills-to-tickets), which produced the tickets and their blocking edges it reads the frontier from. When you're unsure which skill or flow fits, [ask-matt](https://aihero.dev/skills-ask-matt) routes you.
