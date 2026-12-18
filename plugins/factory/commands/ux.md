---
description: Factory UX/UI — flows, wireframes and (optionally) visual specs for an initiative or a task
argument-hint: <initiative | task-id> [--ui] [--model role=value]
---
# Factory UX — Standalone UX/UI run (generic/config-driven)

Runs the UX/UI role by hand, outside the PO and DEV pipelines: for an initiative (whole flow) or for a single task
(its screens). Same worker as the pipelines: `${CLAUDE_PLUGIN_ROOT}/workers/po-uxui.md`.

## TARGET: $ARGUMENTS
Empty → ask for an initiative name or a task id.

## STEP 0 — Config and team
1. Read `docs/factory.config.md`. Missing → **STOP** ("Run `/factory:init`").
2. Resolve `TEAM` (`${CLAUDE_PLUGIN_ROOT}/CONTRACT.md` → "Team resolution"). `on(ux_ui)` false → **STOP**
   ("UX/UI is off; set `team.ux_ui.enabled: true`").
3. Design driver = `team.ux_ui.design.driver` (default `claude-artifacts`); `${CLAUDE_PLUGIN_ROOT}/drivers/design/<name>.md`
   missing → **STOP**.
4. Target: matches `config.issue.id_regex` → **task** (`tracker.fetch`, through the tracker driver;
   `Folder = docs/initiatives/{kebab(parent) or id}/`); otherwise → **initiative** (`Folder = docs/initiatives/{kebab}/`).
   `mkdir -p`.
5. `Stage` = `ux+ui` when `--ui` is given or (`team.ux_ui.ui` is true and the target has visual impact — ask in one
   line when unsure); else `ux`. Depth = task label `depth:*` / triage depth / `standard`; `lean` → ask whether to
   run anyway as `standard` (UX/UI never runs in lean).
6. Models and output language: as in the other factories (`po.ux_ui` role).

## STEP 1 — Run the worker (sub-agent, own context)
```
Read and follow `${CLAUDE_PLUGIN_ROOT}/workers/po-uxui.md`. Initiative: <name> | Config: docs/factory.config.md | Plugin: ${CLAUDE_PLUGIN_ROOT} | Folder: <Folder> | Depth: <depth> | UI impact: <flow|visual> | Stage: <ux|ux+ui> | Design driver: <name>[ | Task: <id + body>]
```
**Gate:** `ux.md` with flows, screens, states and the board link (+ `ui.md` with UI). `BLOCKED` → ask the human.

## STEP 2 — Report
Artifacts, board link, screens new/changed, alerts. For a task: `tracker.comment(task, "Wireframes: <link>")` so the
DEV factory sees that the wireframe exists.

## RULES
- Only runs with `team.ux_ui.enabled: true`. Never in `lean` without the human's OK.
- Never writes code; never shares or publishes the board.
