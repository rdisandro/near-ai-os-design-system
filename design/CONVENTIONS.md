# Conventions

The conventions file for the design continuity protocol in this repository. At the start of every design session and after every compaction, re-read this file, `design/tokens.json`, `design/DECISIONS.md` and `design/refs/` before proposing or writing UI.

## Where things live

The protocol's files point at this repository's existing sources, so each thing has one copy.

| Protocol file | In this repository | How to change it |
|---|---|---|
| `design/tokens.json` | Link to `tokens/near-ai.tokens.json`, the only token file edited by hand | Edit it, then `make build` and `make check`. Every color role needs a value in all six themes. |
| `design/DECISIONS.md` | Link to `docs/reference/23-decisions.md`, the NDS register | Add a row as described in "Logging a decision" below. |
| `design/CONVENTIONS.md` | This file: naming, states and the owner's taste rules in short form | Add a taste rule when the owner gives one, and confirm the wording with the owner. |
| `design/refs/` | Visual references | See `design/refs/README.md`. |
| Long-form rules | `docs/brand-book.md`, `docs/guidelines/`, `docs/patterns/`, `components/<Name>/README.md` | Update the section a new rule touches, and cite its NDS id. |

When two sources disagree, the register wins, then the brand book, then this file. Fix the one that lost in the same turn.

## Logging a decision

The protocol's line is `choice | reason | alternatives rejected`. Here, a decision is one row in the register's last table:

`| NDS-n | yyyy-mm-dd | **The choice.** The reason, in the owner's words where there are any. | What it changes. Rejected: what was tried or proposed instead. |`

- Take the next free NDS number and never reuse one.
- Name the rejected alternatives in the last column, as NDS-36 and NDS-46 do, so that nobody proposes them again.
- A choice still open goes under "Open questions for the owner", not in a row.
- Then update the brand-book section, guideline or component README the decision touches, and the taste rules below if it is one.

## Naming

- Component folder: `components/<Name>/` with `README.md` and `preview.html`. The README's sections are When to use, Anatomy, Sizes by density, Variants, States, Behavior, Accessibility, Platforms, Do and don't, Source. The first line of the preview is the card marker `<!-- @dsCard group="…" height=N subtitle="…" -->`.
- Styles: `css/NN-<area>.css` (00 base, 10 actions, 20 inputs, 30 navigation, 40 containers, 50 feedback, 60 ai, 70 brand).
- Classes: block `nr-<component>`, part `nr-<component>__<part>`, variant `nr-<component>--<variant>`.
- Custom properties: a token is `--<token-name>`; a component's own derived property is `--nr-<name>`. `make check` rejects any other `var(--…)`.
- Type classes are `<tier>-<step>`: tiers `mac`, `web`, `ios`, `android`, plus `hero`. Density classes are `.nr-compact`, `.nr-regular`, `.nr-touch` and `.nr-dense`. The theme is `data-theme` on `<html>`.
- States ride on ARIA and data attributes (`aria-pressed`, `aria-selected`, `aria-current`, `aria-disabled`, `aria-busy`, `aria-invalid`, `data-*`), not on state classes.

## States

From the brand book's Visual foundations, for every component:

- Hover replaces the fill (`control-hover`, `card-hover`, `row-hover`, or the ground's own hover).
- Pressed: an accent fill turns `accent-pressed`; a neutral fill darkens. Never a fade, which reads as disabled.
- Selected: `accent` with `text-on-accent`.
- Disabled: the whole control at `opacity-disabled`, no hover, a reason nearby. A row or card action that can't run is hidden instead (NDS-41).
- Invalid: a `critical` ring with words beside it.
- Focus: the `focus-ring` outline outside the control, on by default (NDS-5).
- Increased contrast: painted surfaces gain the `edge-hc` edge.

## Taste rules

The owner's standing rulings, one line each. Each cites its source; the source holds the detail. Drafted on 2026-12-03 from the register and the brand book; **the wording awaits the owner's confirmation.**

1. Flat glass: frosted and lightly veiled, with no rims and no specular highlights. The Classic treatment is opt-in only (NDS-2).
2. Glass for navigation, paint for content. Never put glass on glass (NDS-9).
3. One accent per surface, for the one primary action and the current selection. Everything else is neutral glass or a link (brand book, Principles).
4. Neutral buttons stay neutral: Download, install and Choose folder are `glass`, never colored (NDS-42).
5. Depth comes from layers, not stacked shadows. Only floating things and modals cast a shadow (brand book, Visual foundations).
6. Containers get no hairline border. Hairlines only separate rows, and `rule` only frames a modal or a tab row (brand book, Lines).
7. Controls are capsules; corners nest concentrically and never drop below `radius-tile` (brand book, Shape).
8. Floating surfaces are opaque enough that nothing under them shows through (NDS-24).
9. Fills follow their ground: a control on a menu or a selected row, and a card on a card, take their own roles (NDS-38).
10. Hide, don't dim: an action that can't run in a row or card is hidden, not disabled (NDS-41).
11. Status is a dot plus words; color never carries meaning alone (NDS-16; open question 9 asks about prerequisite lines).
12. Effects earn their place: no shimmer on cards, a celebration only on a real arrival, nothing ambient while the window can't be seen (NDS-40).
13. The N moves only at brand moments, and only from the kit's own path data (NDS-26).
14. The Near AI wordmark leads product headers; a product name sits beside it as a typeset lockup (NDS-27).
15. Every notice's call to action is primary; Not now, Decline and Dismiss are links (NDS-25).
16. Refresh is a labelled pill: the word, then the glyph (NDS-36).
17. Tabs have no press fill (NDS-37). Chat chrome icon buttons show their container only on hover, on press and while open (NDS-44).
18. Proof greens are calmer than success greens (NDS-43).
19. The marketing look (brand faces, void ground, dithered pixel art, glowing flat buttons) stays on marketing pages; app surfaces never borrow it (NDS-45).
20. Copy is sentence case, with no exclamation marks, no emoji, no bare "OK"; buttons name the action (brand book, Content fundamentals).

## Rejected: do not propose again without a new reason

- A Cyber-Classical or any other alternate app theme (NDS-46).
- Purple as Gateway's accent (NDS-22).
- A bare refresh glyph, or a round refresh button (NDS-36).
- Shimmer on cards (NDS-40).
- A navigation drawer (NDS-13; the chat's inherited drawer is its own, NDS-49).
- Colored Download or install buttons (NDS-42).
- "Contribute" or "Review" on macOS send buttons (NDS-31).
- The 450 first-run pane, and the Quick and Custom flows (NDS-32).
- A bundled brand face inside an app (NDS-4; marketing pages only, NDS-45).

## Phases

1. **System**: tokens and `docs/guidelines/`.
2. **Components**: `css/` and `components/`.
3. **Pages**: `docs/patterns/`, and the product surfaces in their own repositories.

At each phase boundary, run `make build` and `make check`, run `make previews` and look at the cards that changed, update these files, and say that it is a good point to compact.

## Audit before a phase is done

- `make check`: contrast floors, token references, card markers, stale `dist/`.
- List raw values in the styles: `grep -nE '#[0-9a-fA-F]{3,8}\b|\b[0-9.]+(px|ms)\b|font-weight: *[0-9]' css/*.css`. Hairlines (0, 1 and 2px) and weights a component README documents are expected. Fix or flag anything else the new work added.
- Check new work against the taste rules and the rejected list above.
