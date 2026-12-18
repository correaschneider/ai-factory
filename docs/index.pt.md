# Factory

**Fábricas de agentes para Claude Code** que levam uma ideia do roadmap até código revisado e testado,
passando pelo tracker de tarefas do time. Cada fábrica é uma linha de montagem com etapas fixas, agentes
especializados em contexto isolado e **pontos de parada onde um humano decide**.

!!! tip "Primeiros 5 minutos"
    Instale a **Factory** pelo diretório de plugins do Claude Code, ou pelo marketplace
    `correaschneider/ai-factory` ([como instalar plugins](https://code.claude.com/docs/en/discover-plugins)). Depois, numa sessão nova do Claude Code:
    `/factory:start` para ver o que ela faz onde você está, ou `/factory:demo`. Ela monta um projeto de exemplo e roda a
    fábrica PO nele, sem configurar nada. Quando quiser num projeto de verdade: `/factory:init`.

```mermaid
flowchart LR
    I([Iniciativa]) --> DS[/factory:discover/]
    DS -->|discovery.md| PO[/factory:po/]
    PO -.->|opcional| UX[/factory:ux/]
    PO -.->|opcional| AR[/factory:arch/]
    PO -->|Epic + Stories no tracker| DEV[/factory:dev/]
    DEV -.->|MR/PR aberto| CR[/factory:cr/]
    DEV -->|próximo papel ligado| QA[/factory:qa/]
    CR -->|aprovado| QA
    CR -->|reprovado| DEV
    QA -->|tudo passou| OPS[/factory:ops/]
    QA -->|falhas| B([Bugs ligados à task])
    OPS -->|deploy feito| D([Done])
```

Todo papel, exceto o developer, pode ser desligado no bloco `team` do config; a task sempre vai para o próximo
papel ligado.

## O que ela resolve

Pedir "implementa essa feature" para um agente funciona em tarefas pequenas. Em trabalho de verdade aparecem
os mesmos problemas: o agente pula a pesquisa, inventa nomes que não existem no código, esquece o tracker,
testa pouco e não deixa rastro do que decidiu.

A fábrica troca o pedido solto por um **processo**:

- **Etapas com entrada e saída definidas.** Cada etapa gera um artefato em Markdown (pesquisa, mapa do
  código, blueprint, plano técnico, relatórios) e só avança se esse artefato passar num *gate*.
- **Um papel por agente.** Entrevistador, pesquisador, UX/UI, arquiteto, tech lead, developer, revisor, QA, DevOps: cada
  um roda no seu próprio contexto, com as ferramentas que o papel precisa e nada mais.
- **O tracker é parte do fluxo.** Stories nascem no tracker, a task muda de status conforme o trabalho
  anda, comentários registram o que foi feito, bugs de QA viram issues ligadas à task.
- **Nada é específico de projeto.** Stack, caminhos, branches, tracker e status vêm de um arquivo de
  configuração por repositório. A mesma fábrica serve projetos em Laravel, NestJS, Angular ou Next.js,
  com Jira, ClickUp, GitLab, GitHub ou um kanban em Markdown.

## As fábricas

| Command | Entrada | O que entrega |
|---|---|---|
| [`/factory:start`](factories/start.md) | — | o que a fábrica faz neste projeto, o que está pronto e o próximo comando |
| [`/factory:demo`](factories/demo.md) | pasta (opcional) | projeto de exemplo + kanban em Markdown e a fábrica PO rodando, sem configurar nada |
| [`/factory:init`](factories/init.md) | caminho do projeto | `docs/factory.config.md` com stack, tracker e git detectados |
| [`/factory:po`](factories/po.md) | nome da iniciativa | triagem e profundidade (brief `lean` · plano `standard` · pesquisa `deep`), depois **Stories** no tracker |
| [`/factory:dev`](factories/dev.md) | id da task | plano técnico, código na branch, review, build validado e task em QA |
| [`/factory:qa`](factories/qa.md) | id da task | plano de testes, testes backend e E2E, execução com vídeo e **done** ou **bugs** |
| [`/factory:cr`](factories/cr.md) | id da task | review e auditoria de segurança dos MRs/PRs, **veredito humano**, comentários e status |
| [`/factory:discover`](factories/discover.md) | `--project` ou iniciativa | entrevista: a dor, o sucesso, o escopo, os pontos soltos e as **chaves e contas** necessárias, com como conseguir (ligado por padrão) |
| [`/factory:ux`](factories/ux.md) | iniciativa ou id da task | fluxos, estados de tela e **wireframes** num canvas de design; spec visual com `--ui` (papel opcional) |
| [`/factory:arch`](factories/arch.md) | iniciativa ou id da task | componentes, contratos, modelo de dados e **ADRs**, com a sua aprovação (papel opcional) |
| [`/factory:ops`](factories/ops.md) | `setup`, id da task ou `deploy <env>` | pipelines, Stories `ops` e **deploys**, `auto` ou com a sua aprovação por ambiente (papel opcional) |

## Onde o humano entra

A fábrica automatiza o trabalho repetitivo, não as decisões:

- **Configuração:** o `/factory:init` sugere, mas só grava o que você confirma.
- **Dúvida no meio do caminho:** qualquer agente que não tem certeza devolve `BLOCKED` com a pergunta, e o
  orquestrador pergunta a você em vez de chutar.
- **Discovery:** a entrevista pergunta a você a dor e os critérios de sucesso antes de qualquer planejamento.
- **Arquitetura:** com `team.architect.approval: human`, o desenho espera o seu OK antes do blueprint.
- **Code review:** a fábrica CR recomenda, mas quem aprova ou reprova é você, com o motivo.
- **Deploy:** ambientes marcados como `gated` só recebem deploy depois do seu sim.
- **Prioridade:** a fábrica PO cria as stories no backlog; ordem de sprint é decisão do time.

## Próximos passos

- [Começando](getting-started.md): instalar, gerar o config e rodar a primeira iniciativa.
- [Conceitos](concepts.md): config, contrato, drivers, status lógicos e gates.
- [Referência de configuração](reference/config.md): todas as chaves do `factory.config.md`.
