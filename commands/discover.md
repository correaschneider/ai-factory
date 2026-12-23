---
description: Factory Discovery — interviews you about the pain to solve, clears loose ends and lists the keys and accounts needed, with how to get them
argument-hint: --project | <initiative>
---
# Factory DISCOVER — Interview before planning (generic/config-driven)

Runs the Discovery interview by hand. The same interview runs inside `/factory:init` (project mode) and before the
triage of `/factory:po` (initiative mode) when `team.discovery.enabled` is true.

## TARGET: $ARGUMENTS
`--project` → project mode. Anything else → initiative mode with that text. Empty → ask which one.

## STEP 0
1. Read `docs/factory.config.md` when it exists (project mode works without it). Resolve `TEAM`
   (`${CLAUDE_PLUGIN_ROOT}/CONTRACT.md` → "Team resolution"). Initiative mode with `on(discovery)` false → **STOP**
   ("Discovery is off; set `team.discovery.enabled: true`"). Project mode always runs when asked by hand.
2. Initiative mode: `name = kebab-case(initiative)`, `mkdir -p docs/initiatives/{name}/`.
3. Output language: `config.language`, else the language the user is writing in.

## STEP 1 — Interview (you run it; no sub-agent)
Read and follow `${CLAUDE_PLUGIN_ROOT}/workers/discovery.md` in the chosen mode, with `{plugin}` = `${CLAUDE_PLUGIN_ROOT}`.
**Gate:** the artifact exists with pain, success, scope and the access checklist.

## STEP 2 — Report
Path of `discovery.md`, open questions, **access still missing** (each with its "how to get it" line), and the next
command: project mode → `/factory:init` (or re-run it to apply the facts); initiative mode → `/factory:po <initiative>`
(the triage will read the discovery).

## RULES
- Never ask for, store or print a confidential value. Names only.
