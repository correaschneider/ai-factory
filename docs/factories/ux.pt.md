# /factory:ux

<span class="fx-opt">papel opcional · desligado por padrão</span>

Papel opcional **UX/UI** (`team.ux_ui.enabled: true`). O **UX** desenha fluxos, telas, estados e wireframes low-fi;
o **UI** (opcional, `team.ux_ui.ui`) acrescenta a spec visual: tokens, componentes e pranchas por tela.

```text
/factory:ux <iniciativa | task-id> [--ui] [--model papel=valor]
```

## Quando roda

| Quem aciona | Quando |
|---|---|
| `/factory:po` | depois do Code Map, a partir de `team.ux_ui.from_depth`, quando a triagem marca impacto de UI. Nunca no `lean`. |
| `/factory:dev` | a task cria tela ou muda fluxo e ainda não tem wireframe |
| você | `/factory:ux`, para uma iniciativa ou uma task |

Com o UX/UI ligado, ele faz os wireframes. Desligado, o PO desenha wireframes low-fi no blueprint (só `standard` e
`deep`).

## Saída
`ux.md` (fluxos em Mermaid, telas, estados, heurísticas), `ui.md` com a etapa de UI e um **board de design**:
por padrão um canvas de design dos Artifacts do claude.ai (driver `claude-artifacts`), privado para você. Sem esse
conector, as pranchas vão para `wireframes.md`. O link do board vai nas Stories como `Wireframes: <link>`.
