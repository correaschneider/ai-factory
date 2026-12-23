---
hide:
  - navigation
  - toc
---

<div class="fx-hero" markdown>
<div markdown>
<div class="fx-tags"><span class="fx-tag fx-tag--dark">v1.7</span><span class="fx-tag">Plugin para Claude Code</span></div>

# Da ideia no roadmap ao código revisado, testado e publicado.

<p class="fx-hero__lead">Fábricas de agentes para Claude Code com o tracker do time no fluxo, agentes especializados em contexto isolado e pontos de parada onde um humano decide.</p>

<div class="fx-actions" markdown>
[/factory:start](factories/start.md){ .md-button .md-button--primary }
[/factory:demo](factories/demo.md){ .md-button }
[Como instalar →](getting-started.md)
</div>
</div>
<div class="fx-steps">
<strong>Primeiros 5 minutos</strong>
<ol><li><div>Instale pelo diretório de plugins<span>ou pelo marketplace <code>correaschneider/ai-factory</code> (<a href="https://code.claude.com/docs/en/discover-plugins">como</a>)</span></div></li><li><div><code>/factory:start</code><span>vê o que ela faz onde você está</span></div></li><li><div><code>/factory:demo</code><span>projeto de exemplo, sem configurar nada</span></div></li><li><div><code>/factory:init</code><span>quando for num projeto de verdade</span></div></li></ol>
</div>
</div>

## O fluxo

<div class="fx-legend"><span>ligado por padrão</span><span class="fx-legend__opt">opcional (desligado por padrão)</span></div>

<ol class="fx-flow" aria-label="Etapas do fluxo">
  <li class="fx-flow__start"><strong>Iniciativa</strong><span>sua ideia</span></li>
  <li><strong>Discovery</strong><span>entrevista</span></li>
  <li><strong>PO</strong><span>Stories</span></li>
  <li class="fx-flow__opt"><strong>UX/UI</strong><span>wireframes</span> <em class="fx-opt">opcional</em></li>
  <li class="fx-flow__opt"><strong>Arquiteto</strong><span>ADRs</span> <em class="fx-opt">opcional</em></li>
  <li><strong>DEV</strong><span>código</span></li>
  <li><strong>CR</strong><span>review</span></li>
  <li><strong>QA</strong><span>evidência</span></li>
  <li class="fx-flow__opt"><strong>DevOps</strong><span>deploy</span> <em class="fx-opt">opcional</em></li>
  <li class="fx-flow__done"><strong>Done</strong><span>publicado</span></li>
</ol>

Todo papel, exceto o developer, pode ser desligado no bloco `team` do config; a task sempre vai para o próximo
papel ligado.

## O que ela resolve

Pedir "implementa essa feature" para um agente funciona em tarefas pequenas. Em trabalho de verdade aparecem
os mesmos problemas: o agente pula a pesquisa, inventa nomes que não existem no código, esquece o tracker,
testa pouco e não deixa rastro do que decidiu.

A fábrica troca o pedido solto por um **processo**:

<div class="fx-cards" markdown>
<div class="fx-card" markdown><strong>Etapas com entrada e saída definidas</strong>

Cada etapa gera um artefato em Markdown (pesquisa, mapa do código, blueprint, plano técnico, relatórios) e só avança se esse artefato passar num *gate*.

</div>
<div class="fx-card" markdown><strong>Um papel por agente</strong>

Entrevistador, pesquisador, UX/UI, arquiteto, tech lead, developer, revisor, QA, DevOps: cada um roda no seu próprio contexto, com as ferramentas que o papel precisa e nada mais.

</div>
<div class="fx-card" markdown><strong>O tracker é parte do fluxo</strong>

Stories nascem no tracker, a task muda de status conforme o trabalho anda, comentários registram o que foi feito, bugs de QA viram issues ligadas à task.

</div>
<div class="fx-card" markdown><strong>Nada é específico de projeto</strong>

Stack, caminhos, branches, tracker e status vêm de um arquivo de configuração por repositório. A mesma fábrica serve projetos em Laravel, NestJS, Angular ou Next.js, com Jira, ClickUp, GitLab, GitHub ou um kanban em Markdown.

</div>
</div>

## As fábricas

| Comando | Entrada | O que entrega |
|---|---|---|
| [`/factory:start`](factories/start.md) | — | o que a fábrica faz neste projeto, o que está pronto e o próximo comando |
| [`/factory:demo`](factories/demo.md) | pasta (opcional) | projeto de exemplo + kanban em Markdown e a fábrica PO rodando, sem configurar nada |
| [`/factory:init`](factories/init.md) | caminho do projeto | `docs/factory.config.md` com stack, tracker e git detectados |
| [`/factory:po`](factories/po.md) | nome da iniciativa | triagem e profundidade (brief `lean` · plano `standard` · pesquisa `deep`), depois **Stories** no tracker |
| [`/factory:dev`](factories/dev.md) | id da task | plano técnico, código na branch, review, build validado e task em QA |
| [`/factory:qa`](factories/qa.md) | id da task | plano de testes, testes backend e E2E, execução com vídeo e **done** ou **bugs** |
| [`/factory:cr`](factories/cr.md) | id da task | review e auditoria de segurança dos MRs/PRs, **veredito humano**, comentários e status |
| [`/factory:discover`](factories/discover.md) | `--project` ou iniciativa | entrevista: a dor, o sucesso, o escopo, os pontos soltos e as **chaves e contas** necessárias, com como conseguir (ligado por padrão) |
| [`/factory:ux`](factories/ux.md) | iniciativa ou id da task | fluxos, estados de tela e **wireframes** num canvas de design; spec visual com `--ui` <span class="fx-opt">opcional</span> |
| [`/factory:arch`](factories/arch.md) | iniciativa ou id da task | componentes, contratos, modelo de dados e **ADRs**, com a sua aprovação <span class="fx-opt">opcional</span> |
| [`/factory:ops`](factories/ops.md) | `setup`, id da task ou `deploy <env>` | pipelines, Stories `ops` e **deploys**, `auto` ou com a sua aprovação por ambiente <span class="fx-opt">opcional</span> |

## Onde o humano entra

A fábrica automatiza o trabalho repetitivo, não as decisões:

<ol class="fx-stops" markdown>
<li markdown><span markdown="span">**Configuração:** o `/factory:init` sugere, mas só grava o que você confirma.</span></li>
<li markdown><span markdown="span">**Dúvida no meio do caminho:** qualquer agente que não tem certeza devolve `BLOCKED` com a pergunta, e o orquestrador pergunta a você em vez de chutar.</span></li>
<li markdown><span markdown="span">**Discovery:** a entrevista pergunta a você a dor e os critérios de sucesso antes de qualquer planejamento.</span></li>
<li markdown><span markdown="span">**Arquitetura:** com `team.architect.approval: human`, o desenho espera o seu OK antes do blueprint.</span></li>
<li markdown><span markdown="span">**Code review:** a fábrica CR recomenda, mas quem aprova ou reprova é você, com o motivo.</span></li>
<li markdown><span markdown="span">**Deploy:** ambientes marcados como `gated` só recebem deploy depois do seu sim.</span></li>
<li markdown><span markdown="span">**Prioridade:** a fábrica PO cria as stories no backlog; ordem de sprint é decisão do time.</span></li>
</ol>

## Próximos passos

- [Começando](getting-started.md): instalar, gerar o config e rodar a primeira iniciativa.
- [Conceitos](concepts.md): config, contrato, drivers, status lógicos e gates.
- [Referência de configuração](reference/config.md): todas as chaves do `factory.config.md`.
