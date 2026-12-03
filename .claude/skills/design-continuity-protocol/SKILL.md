---
name: "design-continuity-protocol"
description: "Use for any front-end, UI or design-system task, and after any context compaction or new session on such work, to keep tokens, decisions and taste rules in files and prevent design drift."
---

# Design continuity protocol

Context compaction keeps what was decided and loses why, the exact values, the visual references and the user's taste calibration. This protocol keeps all of that in files so it can be re-read instead of remembered.

## Files

Use the project's existing equivalents if it has them. Otherwise create these before writing any UI code:

- `design/tokens.*` — colors, type scale, spacing, radii, motion, breakpoints. Exact values only.
- `design/CONVENTIONS.md` — component naming, variant and state patterns, and taste rules.
- `design/DECISIONS.md` — the decision log.
- `design/refs/` — screenshots, mockups and reference images.

## Rules

1. **Files are the source of truth, never chat.** Any value or convention agreed in conversation is written to the tokens or conventions file in the same turn.
2. **Log every design decision when it is made.** One line each in `design/DECISIONS.md`: `choice | reason | alternatives rejected`.
3. **Turn taste feedback into rules.** When the user reacts to a design ("tighter", "less corporate"), write an explicit rule in `design/CONVENTIONS.md` (for example "no drop shadows; depth via borders only") and confirm the wording with the user.
4. **Work in phases: system, then components, then pages.** At each phase boundary, update the files and tell the user it is a good point to compact or start a new session. Do exploratory, taste-heavy work in short sessions that end with a written file.
5. **Re-read before designing.** At session start and after any compaction, read tokens, conventions, decisions and refs before proposing or writing UI. If visual references are no longer visible and fidelity matters, ask the user to re-attach them.
6. **Audit before calling a phase done.** Check new work against tokens and conventions. List every hardcoded value and deviation, and fix or flag each one.

## Hard constraints

- Never invent a color, spacing, type or motion value. If it is not in tokens, ask, then add it to tokens.
- Never re-propose an option recorded as rejected in the decision log without saying so and giving a new reason.
- If a request conflicts with a logged decision or convention, point out the conflict and ask which wins; update the file with the answer.

## Where the project has tooling

Suggest a lint rule (stylelint or ESLint) that fails on raw hex, pixel or font values outside the tokens file, so the audit in rule 6 does not depend on memory.

## In this repository

The protocol's files already exist and point at the repository's own sources. Start with `design/CONVENTIONS.md`: its first table maps each protocol file to the file it stands for, and its "Logging a decision" section says how a decision becomes an NDS row in `docs/reference/23-decisions.md`. Token changes go to `tokens/near-ai.tokens.json`, then `make build` and `make check`.
