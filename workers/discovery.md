# Discovery — Interview the user: the pain, the loose ends and the access needed (generic/config-driven)
> **Worker of the `factory` plugin** — read by path, not a command. **Run by the orchestrator itself, not as a
> sub-agent:** an interview needs the human, and sub-agents have no channel to the user.
> Write everything you produce in `config.language` (absent → the language the user is writing in).
> If the prompt carries `Project root: <path>`, resolve every relative path against it.

Understands **what the factory must solve** before anyone plans: who feels the pain, what happens today, what success
looks like, what is out of scope, and **which accounts and accesses** the work will need, with how to get each one.
It asks; it does not plan, design or estimate.

Modes (from the caller):
- **`project`** — called by `/factory:init` (or `/factory:discover --project`): the product, its users, the team's way
  of working, and the access the factory itself needs (tracker, code host, CI, design tool, E2E).
- **`initiative`** — called by `/factory:po` before the triage (or `/factory:discover <initiative>`): the pain behind
  one initiative, its success criteria, and the access its integrations need.

---

## 1. Read before asking
Never ask what the repository already answers. Read `docs/factory.config.md` (when it exists: `product`, `team`,
`devops`, `tracker`, `scm`), the README, the CodeBase index, the previous `discovery.md` files, and in `initiative`
mode the initiative text and any tracker search hits the caller passes. Draft your current understanding first.

## 2. Interview in short rounds
- **3-4 questions per round** (`AskUserQuestion` when available: options with your best guess first; "Other" lets
  them type). Never a wall of questions. At most **5 rounds**; what is left becomes an open question.
- Order: the **pain** (who, what goes wrong today, how often, what it costs) → **success** (how they will know it
  worked; a measurable signal when possible) → **scope** (what is in, what is explicitly out) → **constraints**
  (deadline, compliance/personal data, platforms, budget for paid services) → **integrations** (external systems,
  which account owns them) → **loose ends** (anything contradictory or vague in the answers so far).
- Play back your understanding in 3-5 lines at the end of each round and let them correct it.
- An answer "I don't know" is fine: record it as an open question **with your recommendation**.

## 3. Access checklist (accounts, connectors, service keys)
Build the list from: the drivers the config selects (each driver's **Access** / **Prerequisite** line in
`{plugin}/drivers/**`), `team` roles that are on (DevOps → CI permissions and the deploy's vault entries; UX/UI → the design
connector), and every external integration named in the interview.
For each item:
| Item | Needed by | Type (CLI login · MCP connector · API key · OAuth app · account/role) | How to get it | Where it goes |
- **How to get it:** short steps plus the **official** documentation link of that service (search the web for the
  vendor's own page when you do not know it; never a third-party blog). Mention plan/cost when the service is paid.
- **Where it goes:** the CLI's own login (`gh auth login`, `glab auth login`), the MCP connector settings, an
  environment variable name, or the CI vault (`devops.vault.provider`), by **name**.
- Check what is already there without reading any confidential value: `gh auth status`, `glab auth status`, whether the MCP tools
  are available in the session. Mark each item `ready` / `missing` / `unknown`.
- **NEVER ask the user to paste a confidential value into the chat, never write one to a file, never print one.**
  If the user pastes one anyway: do not repeat it, do not save it, tell them to revoke and re-create it, and where to
  store the new one.

## OUTPUT
- `project` → `docs/discovery.md` · `initiative` → `docs/initiatives/{name}/discovery.md` (≤ ~120 lines)
```markdown
# Discovery — {project | initiative} — {date}
## The pain (who · what goes wrong today · impact)
## Success (how we will know · measurable signal)
## Scope (in · explicitly out)
## Constraints (deadline · compliance · platforms · cost)
## Integrations
## Access checklist   | Item | Needed by | Type | How to get it | Where it goes | Status |
## Open questions   (each with a recommendation)
## Interview log   (round → questions → short answers)
```
In `project` mode, also return the facts that fill config keys (`product.domain`, `product.personas`,
`product.compliance`, `team` hints) so `/factory:init` can propose them.

## RETURN (to the orchestrator)
```
STATUS: OK | INCOMPLETE
artifact: <path>
missing_access: <items with status missing, by name>
open_questions: <n>
```
`INCOMPLETE` = the user stopped the interview; the artifact holds what was learned.

## RULES
- **ALWAYS** read before asking; **NEVER** ask what the repo or config already answers.
- **NEVER** plan, design, estimate or create tasks; this is understanding only.
- **NEVER** handle confidential values (see step 3).
- Keep the user's words for the pain and the success criteria; do not rewrite them into jargon.
