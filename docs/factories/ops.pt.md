# /factory:ops

<span class="fx-opt">papel opcional · desligado por padrão</span>

Papel opcional **DevOps** (`team.devops.enabled: true` + o bloco `devops`): cria e executa pipelines e faz deploy.
As ferramentas são configuráveis: o driver de CI (`github-actions`, `gitlab-ci`) faz as chamadas reais.

```text
/factory:ops setup
/factory:ops <task-id>
/factory:ops deploy <env> [task-id]
```

| Modo | O que faz |
|---|---|
| `setup` | cria ou estende pipelines de build, teste e deploy numa branch, commita e abre MR conforme `dev.commit.push` |
| `<task-id>` | implementa uma Story `ops` (pipeline, container, IaC, monitoramento) e entrega como a fábrica DEV |
| `deploy <env>` | roda o deploy de `<env>`; ambiente `gated` espera seu sim; `final: true` move a task para `deployed` |

## Gatilhos
O QA (task em `ready_to_deploy`) e o CR (aprovado, quando é o último papel) fazem deploy de todo ambiente cujo
`trigger` é `qa_done` ou `cr_approved`: `auto` na hora, `gated` depois do seu sim. Se produção exige aprovação é
configurável por projeto e por ambiente.

## Segurança
Segredos só por nome. Sem `push --force`, sem commit em branch protegida, sem `apply`/`destroy` fora do pipeline de
CI. Deploy que falha é diagnosticado; a correção vai num MR, nunca num novo deploy por conta própria.
