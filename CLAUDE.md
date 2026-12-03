# Near AI OS Design System

This repository follows the design continuity protocol (`.claude/skills/design-continuity-protocol/`). Decisions, exact values and taste rules live in files, never only in chat.

## Before any UI or token work

At session start and after every compaction, read:

1. `design/CONVENTIONS.md`: which file is the source for what, naming and states, the owner's taste rules, and the rejected list.
2. `design/tokens.json`: a link to `tokens/near-ai.tokens.json`, the only token file edited by hand.
3. `design/DECISIONS.md`: a link to `docs/reference/23-decisions.md`, the NDS register.
4. `design/refs/`: visual references. If a session can't see them and fidelity matters, ask for them again.

`docs/brand-book.md` is the long form of the rules; each component's spec is `components/<Name>/README.md`.

## Rules

- Never invent a color, spacing, type, radius or motion value. If it is not a token, ask, then add it to `tokens/near-ai.tokens.json` and run `make build` and `make check`.
- Log a decision as it is made: the next NDS row in the register, with the reason and the rejected alternatives (see "Logging a decision" in `design/CONVENTIONS.md`).
- Turn the owner's taste feedback into a one-line rule in `design/CONVENTIONS.md`, and confirm the wording with the owner.
- Never propose an option the register or the rejected list records as rejected without saying so and giving a new reason. If a request conflicts with a decision, name the decision and ask which wins.
- Work in phases (system, components, pages). At each phase boundary, update the files and say it is a good point to compact.
- Before calling a phase done, run `make check` and the raw-value audit in `design/CONVENTIONS.md`, and list every hardcoded value or deviation the new work added.

## Commands

`make build` regenerates `dist/`; `make check` holds the contrast floors, token references and card markers; `make previews` renders every card in light and dark to `build/render/`. Details are in `README.md`.
