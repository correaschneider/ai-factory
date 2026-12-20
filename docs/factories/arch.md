# /factory:arch

<span class="fx-opt">optional role · off by default</span>

Optional role **Architect** (`team.architect.enabled: true`): components, contracts, data model, integrations,
non-functional requirements and **ADRs**. It never writes code and never creates tasks.

```text
/factory:arch <initiative | task-id> [--model role=value]
```

## When it runs

| Who calls it | When |
|---|---|
| `/factory:po` | before the blueprint, at `team.architect.from_depth` or above, or at any depth when the triage sees an architecture signal (new service, data store, integration, contract change) |
| `/factory:dev` | the tech lead escalates with `ESCALATE: architecture:` |
| you | `/factory:arch` |

Every caller checks first that the role is on. With `approval: human` the pipeline stops for your OK on the design;
approved ADRs move from `proposed` to `accepted`.

## Output
`architecture.md` and `docs/adr/NNN-*.md`. Its **Infra impact** section lists what DevOps will need; the PO decides
which lines become Stories labeled `ops`.
