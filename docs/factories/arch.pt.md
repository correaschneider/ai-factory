# /factory:arch

<span class="fx-opt">papel opcional · desligado por padrão</span>

Papel opcional **Arquiteto** (`team.architect.enabled: true`): componentes, contratos, modelo de dados, integrações,
requisitos não funcionais e **ADRs**. Não escreve código e não cria tasks.

```text
/factory:arch <iniciativa | task-id> [--model papel=valor]
```

## Quando roda

| Quem aciona | Quando |
|---|---|
| `/factory:po` | antes do blueprint, a partir de `team.architect.from_depth`, ou em qualquer nível quando a triagem vê sinal de arquitetura (serviço novo, banco, integração, mudança de contrato) |
| `/factory:dev` | o tech lead escala com `ESCALATE: architecture:` |
| você | `/factory:arch` |

Todo ponto que aciona confere antes se o papel está ligado. Com `approval: human`, o pipeline para esperando seu OK no
desenho; ADRs aprovados passam de `proposed` para `accepted`.

## Saída
`architecture.md` e `docs/adr/NNN-*.md`. A seção **Impacto de infra** lista o que o DevOps vai precisar; o PO decide
quais linhas viram Stories com a label `ops`.
