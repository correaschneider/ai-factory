# /factory:ux

<span class="fx-opt">optional role · off by default</span>

Optional role **UX/UI** (`team.ux_ui.enabled: true`). **UX** draws flows, screens, states and low-fi wireframes;
**UI** (optional, `team.ux_ui.ui`) adds the visual spec: tokens, components and frames per screen.

```text
/factory:ux <initiative | task-id> [--ui] [--model role=value]
```

## When it runs

| Who calls it | When |
|---|---|
| `/factory:po` | after the Code Map, at `team.ux_ui.from_depth` or above, when the triage marks UI impact. Never in `lean`. |
| `/factory:dev` | the task adds a screen or changes a flow and has no wireframe yet |
| you | `/factory:ux`, for an initiative or a single task |

With UX/UI on, it owns the wireframes. With it off, the PO draws low-fi wireframes in the blueprint (`standard` and
`deep` only).

## Output
`ux.md` (flows in Mermaid, screens, states, heuristics), `ui.md` with the UI stage, and a **design board**:
by default a claude.ai Artifacts design canvas (driver `claude-artifacts`), private to you. Without that connector
the frames go to `wireframes.md`. The board link travels in the Stories as `Wireframes: <link>`.
