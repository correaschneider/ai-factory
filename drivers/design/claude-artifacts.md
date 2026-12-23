# Design Driver — claude.ai Artifacts (design canvas)

**Selected when:** `config.team.ux_ui.design.driver` is `claude-artifacts`, or the key is absent (default).
**Used by:** the UX/UI worker and, when UX/UI is off, the PO blueprint (wireframes section).
**Prerequisite (access):** the claude.ai Artifacts connector available in the session (its tools are named
`*claude-artifacts*`). The board is created **private to the user**; sharing it is the user's decision.

## Config keys
- `team.ux_ui.design.driver` (this driver) · `team.ux_ui.design_system` (optional: tokens and components to reuse
  in visual frames) · `language` (labels on the boards).

## Capabilities
| Op | How |
|---|---|
| D1 `create_board(initiative, title)` | read the connector's guide for **design** first (it names the design canvas type to start from), then create **one** artifact from that type, titled `{title}` (e.g. `Wireframes — {initiative}`). Return its URL as `board_ref`. Reuse the board when `docs/initiatives/{name}/` already records one (`design-board.md`). |
| D2 `add_frame(board_ref, screen, spec)` | add one board (frame) per screen, side by side, named `{screen}`. **Low-fi** (wireframe): grey boxes, real labels, every state the spec lists (empty, loading, error, success) as separate frames or variants. **Visual** (UI): use `design_system` tokens/components when given. Update the frame when it already exists; never duplicate. |
| D3 `link_board(board_ref)` | the URL, written into `ux.md`/`blueprint.md` and the Story bodies as `Wireframes: <url>`. |

Write `docs/initiatives/{name}/design-board.md` (≤ 10 lines): board URL, frames created/updated, date.

## Fallback (connector unavailable or refused)
Do not stop the pipeline for it. Write the same frames as low-fi ASCII (one fenced block per screen and state)
in `docs/initiatives/{name}/wireframes.md`, link that file instead, and return `alerts: design driver fallback —
claude-artifacts unavailable` so the orchestrator names it in the final report.

## Rules
- One board per initiative; one frame per screen/state. Names match the screen names used in the blueprint.
- Content is spec, not production UI: no real customer data, no confidential values.
- Never share or publish the board; never change who can see it.
