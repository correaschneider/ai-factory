# /factory:discover

Role **Discovery** — **on by default** (`team.discovery.enabled: false` turns it off). It interviews you before
anyone plans: the pain, who feels it, what success looks like, what is out of scope, constraints and integrations.
It clears loose ends and lists the **keys, tokens and accounts** the work will need, with how to get each one.

```text
/factory:discover --project
/factory:discover <initiative>
```

| Mode | Runs in | Output |
|---|---|---|
| project | `/factory:init` (say "skip" to skip) or by hand | `docs/discovery.md`; its facts become suggestions for `product` and `team` |
| initiative | before the `/factory:po` triage, or by hand | `docs/initiatives/<name>/discovery.md`, read by the triage, brief and blueprint |

In initiative mode it is skipped (and named) when the initiative already states the pain, the success signal and the
scope (`team.discovery.skip_when_clear`, default `true`).

## Short rounds
Three or four questions at a time, with a playback of what it understood after each round; at most five rounds.
"I don't know" becomes an open question with a recommendation.

## Access checklist
From the drivers you use, the roles that are on and the integrations you named: each item with what needs it, how to
get it (steps and the vendor's official link), where it goes (CLI login, MCP connector, environment variable or CI
secret, by name) and whether it is ready. **It never asks you to paste a secret in the chat** and never writes one.
