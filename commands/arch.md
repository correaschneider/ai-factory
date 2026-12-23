---
description: Factory Architect — system design and ADRs for an initiative or a task, with human approval
argument-hint: <initiative | task-id> [--model role=value]
---
# Factory ARCH — Standalone Architect run (generic/config-driven)

Runs the Architect by hand: for an initiative (before or after the PO factory) or for a task that needs an
architecture decision. Same agent as the pipelines: `factory:arch-architect`.

## TARGET: $ARGUMENTS
Empty → ask for an initiative name or a task id.

## STEP 0 — Config and team
1. Read `docs/factory.config.md`. Missing → **STOP** ("Run `/factory:init`").
2. Resolve `TEAM` (`${CLAUDE_PLUGIN_ROOT}/CONTRACT.md` → "Team resolution"). `on(architect)` false → **STOP**
   ("the Architect is off; set `team.architect.enabled: true`").
3. Target: matches `config.issue.id_regex` → **task** (`tracker.fetch` through the tracker driver;
   `Folder = docs/initiatives/{kebab(parent) or id}/`); otherwise → **initiative** (`docs/initiatives/{kebab}/`). `mkdir -p`.
4. Models (`arch.architect`) and output language: as in the other factories.

## STEP 1 — Architect (agent `factory:arch-architect`, own context)
Prompt: `Initiative · Config · Folder · Depth (label or standard) · Reason: manual [· Task: <id + body>]`.
**Gate:** `architecture.md` with design, decisions and "Infra impact"; ADR files exist. `BLOCKED` → ask the human.

## STEP 2 — Approval (`team.architect.approval`)
- `human` → show the decisions table and open questions; ask **Approve / Ask for changes**. Approve → ADRs
  `proposed` → `accepted` (edit the Status line). Changes → re-run STEP 1 with the human's notes (max 2 rounds).
- `auto` → ADRs become `accepted`; say so in the report.

## STEP 3 — Report
Artifact, ADRs, infra impact (yes/no — "run `/factory:po` to turn it into Stories" when yes and the PO is on),
for a task: `tracker.comment(task, summary + link to architecture.md)`.

## RULES
- Only runs with `team.architect.enabled: true`. Never creates tracker items.
