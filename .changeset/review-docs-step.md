---
"mattpocock-skills": minor
---

Extract the doc review into its own skill, `/review-docs`, and make `/update-project-state` call it instead of re-running four near-identical analysis steps.

- **New `review-docs` skill (model-invoked).** It takes a diff — a fixed point, `HEAD~1` by default — and reports, per memory doc (`architecture.md`, `AGENTS.md`, `CONTEXT.md`, ADRs), whether the change made it wrong or incomplete, quoting the sentence to edit and its replacement. It never edits a doc: `/grill-with-docs` owns `CONTEXT.md` and the ADRs, and `architecture.md` / `AGENTS.md` wait for the user. It is model-invoked because `/update-project-state` is user-invoked and a user-invoked skill can never reach another one.
- **`/update-project-state` collapses steps 4–7 into one.** Instead of four "analyze doc X" sections with their own prose about what counts, step 4 runs `/review-docs` on the diff and folds its findings into the Review Needed report. Five steps, not eight.
- **The Completed log is one line per ticket.** `- **NN** (YYYY-MM-DD) — Title: the behaviour this ticket delivered.` Files touched, checks run and discussion live in the ticket and in `git log --grep`; a long entry is a sign the work wasn't understood, not a sign it was thorough.
- **`/implement` gains two scope rules.** Stay inside the ticket's scope — unrelated cleanups and bugs go in the report as a separate ticket — and don't commit while typecheck, lint or the test suite is red, saying so instead when a check was already red before the work started.
- **Docs and manifests re-synced.** The new skill is in `plugin.json`, both READMEs, `ask-matt`'s main flow, and has a docs page at `docs/engineering/review-docs.md`.
