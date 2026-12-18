# Conceitos

A fábrica é pequena de propósito: um punhado de commands, alguns agents e um contrato. O que faz ela servir
projetos diferentes são quatro ideias.

## 1. Um config por projeto

Todo o conhecimento específico do projeto vive em **`docs/factory.config.md`**, no próprio repositório:
qual tracker, quais status, onde ficam backend e frontend, qual a stack, como buildar, como rodar os testes,
de qual branch sair, como commitar.

Os commands nunca têm valor fixo. Eles leem `{config.git.base_branch}`, `{config.stack.backend.build}` e
assim por diante. Isso tem duas consequências:

- **Todo command começa pela ETAPA 0:** carrega o config e valida as chaves que aquela fábrica precisa. Se
  faltar alguma, ou se alguma estiver como `TBD`, ele **para** e diz qual chave preencher, em vez de
  improvisar.
- **Mudar de projeto não muda a fábrica.** Mudar de tracker, de branch base ou de stack é editar o config.

Veja todas as chaves em [Referência de configuração](reference/config.md).

## 2. O contrato e os drivers

Os commands não sabem se a task está no Jira, no ClickUp, no GitLab, no GitHub ou num arquivo Markdown. Eles falam
com o tracker só por **operações abstratas** definidas no `CONTRACT.md`:

| Operação | O que faz |
|---|---|
| `fetch(id)` | lê a task: título, tipo, status, pai, branch, descrição |
| `transition(id, status)` | move a task para um status lógico |
| `comment(id, texto)` | comenta na task |
| `create_child_bug(task, título, corpo)` | abre um bug ligado à task |
| `label(id, label)` | aplica uma label lógica |
| `create_epic` · `create_story` · `link_dependency` · `update_epic` | autoria, usadas pela fábrica PO |

Quem traduz cada operação para a chamada real é o **driver** escolhido em `tracker.driver`. Há dois eixos
de drivers para sistemas externos, porque a task e o código nem sempre moram no mesmo sistema (task no
ClickUp, MR no GitLab, por exemplo). Um terceiro eixo, o de **E2E**, escolhe a ferramenta de teste de
frontend da fábrica QA (Cypress ou Playwright):

```mermaid
flowchart LR
    C[Commands da fábrica] -->|fetch, transition, comment…| T{{tracker.driver}}
    C -->|find_mrs, mr_diff, mr_comment| S{{scm.driver}}
    T --> J[jira]
    T --> K[clickup]
    T --> GI[github]
    T --> G[gitlab]
    T --> M[markdown]
    S --> GL[gitlab · glab]
    S --> GH[github · gh]
    C -->|E1–E7| E{{stack.frontend.e2e}}
    E --> CY[cypress]
    E --> PW[playwright]
```

**Regra de ouro:** se para suportar um tracker novo você precisa editar um command, algo está errado.
Tracker novo é um arquivo novo em `drivers/trackers/`, e mais nada. Veja [Drivers](reference/drivers.md).

## 3. Status e labels lógicos

Cada tracker nomeia os estados do seu jeito. A fábrica usa **nomes lógicos**, e o config traduz para o que
o seu tracker entende:

| Lógico | Significado | Usado por |
|---|---|---|
| `backlog` | a story existe, ninguém começou | PO cria aqui · DEV lê |
| `in_progress` | desenvolvimento em andamento | DEV |
| `qa_gate` | pronto para QA (handoff para o QA) | DEV ou CR move · QA lê |
| `in_qa` | QA em andamento | QA |
| `done` | aprovado no QA | QA |
| `review_gate` · `in_review` | pronto para CR · CR em andamento | CR |
| `review_approved` · `review_returned` | CR aprovou (avança) · CR reprovou (volta) | CR |
| `ready_to_deploy` · `deployed` | esperando o DevOps · deploy feito no ambiente final (só com DevOps ligado) | QA ou CR move · DevOps |

O valor de cada um depende do driver: no Jira e no ClickUp é o nome do status (`"Em QA"`); no GitLab e no GitHub é
um estado mais uma label (`{state: opened, label: ready-for-qa}`); no Markdown é uma pasta mais uma label.

!!! warning "Portões precisam ser distinguíveis"
    `qa_gate` e `in_qa` **nunca** podem resolver para o mesmo valor, nem `review_gate` e `in_review`. É assim
    que a fábrica sabe que uma task já está sendo trabalhada e não a pega de novo.

## 4. Orquestrador, workers e gates

Cada fábrica tem um **orquestrador** (o command) e vários **workers** (os papéis). O orquestrador é o único
que fala com você e com o tracker. Os workers:

- rodam cada um no **próprio contexto**, sem herdar a conversa;
- recebem só um **briefing** (task, caminhos, escopo) e devolvem um artefato em `docs/initiatives/<nome>/`;
- na fábrica DEV são *agents* com ferramentas restritas por construção: o tech lead não tem `Edit` nem
  `Bash` (não consegue escrever código) e o code reviewer não tem `Edit` (não conserta o que revisa).

Depois de cada etapa há um **gate**: o orquestrador confere se o artefato esperado existe e tem o que
precisa. Gate reprovado para a fábrica e reporta; nada é pulado nem inventado.

Na fábrica DEV os agents devolvem um `STATUS:` padronizado:

| STATUS | O orquestrador |
|---|---|
| `OK` · `PASSED` · `APPROVED` | segue |
| `APPROVED_WITH_NOTES` | segue e leva as ressalvas para o relatório |
| `REJECTED` · `FAILED` | volta ao developer com o relatório, gastando uma tentativa |
| `BLOCKED` | **para e pergunta a você** |
| `UPSTREAM_BUG` | escala para você, sem gastar tentativa |

## 5. Artefatos: tudo fica no repositório

Cada iniciativa ganha uma pasta `docs/initiatives/<nome>/` com tudo o que as fábricas produziram:

```text
docs/initiatives/login-com-google/
├── discovery.md             # Discovery — dor, sucesso, escopo, checklist de acessos
├── triage.md                # PO — trabalho existente, bloqueios, profundidade
├── brief.md                 # PO — só no lean (substitui os três abaixo)
├── research.md              # PO — pesquisa de mercado (só no deep)
├── codemap.md               # PO — o que já existe no código
├── blueprint.md             # PO — especificação machine-ready
├── ux.md · ui.md            # UX/UI — fluxos, estados, board de wireframes · spec visual
├── architecture.md          # Arquiteto — desenho, decisões, impacto de infra (ADRs em docs/adr/)
├── tasks-report.md          # PO — Epic e Stories criadas
├── tech-lead-APP-012.md     # DEV — plano técnico
├── code-review-APP-012-1.md # DEV — review da tentativa 1
├── self-test-APP-012.md     # DEV — build e checklist manual
├── doc-sync-report-APP-012.md
├── qa-plan-APP-012.md       # QA — plano de testes
├── qa-report-APP-012.md     # QA — resultado
├── evidence/                # QA — vídeos, screenshots, logs
└── ops-APP-020.md           # DevOps — mudança de pipeline/infra
```

Isso dá rastreabilidade: dá para saber por que uma decisão foi tomada lendo o blueprint e o plano técnico,
meses depois.

## 6. O time: papéis que você liga e desliga

O bloco `team` do config diz quais papéis o projeto tem: Discovery, PO, UX/UI, Arquiteto, tech lead, devs, code
review, QA, CR e DevOps. Sem ele, o Discovery fica ligado e o resto roda como antes (UX/UI, Arquiteto e DevOps
desligados).

- Todo ponto que aciona um papel confere antes se ele está ligado. Papel desligado é **pulado e nomeado** no
  relatório final; o comando dele para e diz qual chave liga.
- A task vai para o **próximo papel ligado**: DEV → CR → QA → DevOps → `done`. Com o PO desligado, as tasks são
  criadas à mão e vão direto para o `/factory:dev`.

Com tudo ligado, o fluxo completo é:

```mermaid
flowchart LR
    DI[Discovery] --> PO[Triagem do PO] --> CM[Code map] --> UX[UX/UI] --> AR[Arquiteto] --> BP[Blueprint] --> T[Stories]
    T --> DEV[DEV] --> CR[CR] --> QA[QA] --> OPS[Deploy DevOps]
```

Veja [`/factory:discover`](factories/discover.md), [`/factory:ux`](factories/ux.md), [`/factory:arch`](factories/arch.md), [`/factory:ops`](factories/ops.md)
e as [chaves de `team`](reference/config.md).
