# /factory:po

Transforma uma **iniciativa do roadmap** em **Epic + Stories prontas no tracker**, com uma especificação
detalhada o bastante para a fábrica DEV implementar sem pesquisar de novo.

```text
/factory:po <iniciativa> [--depth lean|standard|deep] [--model papel=valor]
```

Exemplo: `/factory:po Integração com gateway de pagamento`. Sem argumento, a fábrica pergunta qual
iniciativa processar. Tudo o que ela produz vai para `docs/initiatives/<iniciativa-em-kebab-case>/`.

## Antes da triagem: Discovery

Com o Discovery ligado (o padrão), o PO primeiro garante que a iniciativa está entendida: quando o texto não diz a dor,
o sinal de sucesso e o escopo, ele [entrevista você](discover.md) em rodadas curtas e grava `discovery.md`, com as
chaves e contas que o trabalho vai precisar. A triagem, o brief e o blueprint leem esse arquivo.

## Profundidade: quanta documentação a iniciativa merece

Nem todo pedido merece estudo de mercado. Antes de qualquer agente, o orquestrador faz uma **triagem** curta:

1. **Procura trabalho que já existe** no tracker (`search`), aberto e fechado, para nunca criar duplicata.
2. **Confere os bloqueios declarados**: se uma story existente diz que está bloqueada por uma pasta que ainda não
   entrou, ele olha a branch base agora e avisa quando o bloqueio já não vale.
3. **Sugere uma profundidade** com dois ou três motivos, e você confirma (ou passa `--depth` para escolher).

| Profundidade | Quando | O que produz |
|---|---|---|
| `lean` | remoção, renomeação, config, texto, SQL de manutenção, bug com causa conhecida | um `brief.md` (~80 linhas): a dor, **onde mexer com `arquivo:linha`**, critérios de aceite, riscos, 1 a 3 Stories |
| `standard` | mudança numa área que já existe, com solução conhecida | `codemap.md` + `blueprint.md` enxutos (~300 linhas juntos), sem pesquisa de mercado |
| `deep` | capacidade nova, solução em aberto, referências de mercado e UX importam | o pipeline completo abaixo: pesquisa, code map, blueprint |

Dinheiro, autenticação, dado pessoal, mudança irreversível de dado e integração nova nunca ficam abaixo de
`standard`. Uma decisão de negócio em aberto (fórmula de KPI, regra de processo) não aumenta a profundidade: vira
pergunta com recomendação. A profundidade vai em cada issue como a label `depth:<valor>`, e a fábrica DEV herda.
Um brief `lean` que descobre que a solução não está decidida devolve `ESCALATE`, e a fábrica pergunta antes de
aprofundar.

Em qualquer profundidade, **1 Story = 1 PR revisável**: a mudança não é fatiada por camada, e as decisões comuns do
Epic são escritas uma vez, no Epic, sem cópia em cada Story. Iniciativa `lean` com uma Story só não tem Epic.

## Pipeline (`deep`)

As quatro etapas rodam **em sequência**, cada uma num agente isolado, com um gate no fim:

```mermaid
flowchart LR
    R[1 · Researcher<br/>research.md] --> M[2 · Code Map<br/>codemap.md]
    M --> B[3 · Blueprint<br/>blueprint.md]
    B --> T[4 · Tasks<br/>Epic + Stories]
    T --> H([handoff para a DEV])
```

Pesquisa e mapa poderiam rodar em paralelo, mas a sequência é proposital: o mapa do código fica melhor
quando já sabe o que o mercado faz.

### 1. Researcher: o que o mercado faz

Investiga como outros produtos resolvem o problema. **Foco em produto, nunca em arquitetura**.

- Lê o contexto de produto do config: `product.domain`, `product.personas`, `product.competitors` e
  `product.compliance`.
- Pesquisa na web pelo menos **três concorrentes**: os listados, ou descobertos a partir do domínio.
- Levanta boas práticas, anti-patterns, benchmarks com números reais e os cuidados de cada regime de
  compliance (LGPD, por exemplo).
- Separa **MVP (80/20)** de **escopo completo**.

**Gate:** `research.md` com tabela comparativa, recomendação de MVP e, se houver compliance, o check.
Não achou um benchmark? O relatório diz que não achou; a regra é não inventar dado.

### 2. Code Map: o que já existe

Cruza a iniciativa com o **CodeBase** do projeto (`docs_map.codebase`), lendo os **mapas e a documentação
antes de abrir código-fonte**. Se precisar abrir um arquivo, registra qual e por quê.

Entrega:

- o que já existe relacionado (entidades, services, jobs, páginas, rotas, com caminho);
- **gap analysis** por funcionalidade: ✅ já existe · 🟡 parcial · ❌ criar do zero · ⚠️ conflita;
- dependências, migrations necessárias, áreas afetadas, riscos técnicos e ordem sugerida.

**Gate:** mapeou o existente, os gaps, as dependências e os riscos.

### 3. Blueprint: a especificação machine-ready

O blueprint **não é para humano interpretar**: é para o tech lead consumir sem ambiguidade. Para cada
funcionalidade do MVP:

| Seção | Conteúdo |
|---|---|
| Contexto atual | o que existe no código, com os nomes reais do code map |
| Backend | persistência (campos, tipos, índices), services com assinatura e tipos, endpoints com rota, validação e **autorização** |
| Frontend | rota e guard, componentes, serviço de dados, tipos, menu por papel |
| Error handling | status HTTP e códigos de erro no formato do projeto |
| Critérios de aceite | checkboxes **testáveis**: caminho feliz, validações, permissões por persona, casos de borda |
| Compliance e observabilidade | consentimento, retenção, auditoria, quando o domínio pede |

O vocabulário (migration, controller, entidade, caso de uso…) vem de `config.stack`, então o blueprint de
um projeto Laravel e o de um NestJS falam a língua de cada um. O que não está claro vira **pergunta**, não
suposição.

**Gate:** cada funcionalidade tem backend, frontend, error handling, critérios testáveis e complexidade
(P/M/G, ou S/M/L com `language: en`).

### 4. Tasks: Epic e Stories no tracker

Usa as operações de autoria do contrato, então funciona igual em Jira, ClickUp, GitLab, GitHub ou Markdown:

1. cria o **Epic** com resumo, escopo MVP e ponteiros para os três artefatos;
2. cria **uma Story por funcionalidade do MVP**, com o **bloco completo do blueprint no corpo** (sem
   resumir: é isso que a DEV vai ler);
3. liga as dependências **nos dois sentidos** e confere que não há ciclo;
4. atualiza o Epic com a tabela das Stories;
5. grava `tasks-report.md` com os IDs criados.

**Gate:** Epic e Stories criados, ligados e listados no relatório.

## Papéis opcionais dentro do pipeline

| Etapa | Roda quando | Saída |
|---|---|---|
| [UX/UI](ux.md) | depois do Code Map, `team.ux_ui.enabled`, profundidade ≥ `from_depth` (nunca `lean`) e a triagem marca impacto de UI | `ux.md` (+ `ui.md`), board de wireframes |
| [Arquiteto](arch.md) | antes do Blueprint, `team.architect.enabled`, profundidade ≥ `from_depth` **ou** sinal de arquitetura na triagem | `architecture.md`, ADRs; espera seu OK quando `approval: human` |
| Wireframes pelo PO | UX/UI desligado, `standard`/`deep`, impacto de UI | seção "Wireframes" no blueprint e um board |

A triagem agora também informa o **impacto de UI** (`none`, `flow`, `visual`) e o **sinal de arquitetura**. Cada etapa
confere se o papel está ligado; papel desligado é pulado e nomeado no relatório. As necessidades de infra listadas
pelo Arquiteto são **propostas** como Stories com a label `ops` e só são criadas depois que você confirma.

## O que a fábrica PO não faz

- **Não prioriza sprint.** As stories nascem no backlog; ordem é decisão do time.
- **Não cria story para a Fase 2.** O escopo completo fica descrito no Epic, só como referência.
- **Não decide arquitetura interna.** Camadas, padrões e divisão de código são do tech lead, na DEV; o desenho do
  sistema é do Arquiteto, quando esse papel está ligado.

## Config que ela exige

`product.domain`, `product.personas`, `docs_map.codebase`, `stack.backend`, `stack.frontend` e as chaves de
autoria do driver (`tracker.project_path` no GitLab; `board_path`, `epic_folder`, `story_folder` e
`issue.id_format` no Markdown).

## Modelos padrão

| Papel | Modelo |
|---|---|
| `po.researcher` · `po.codemap` | `opus` |
| `po.blueprint` · `po.brief` | `fable` |
| `po.tasks` | `sonnet` |
| `po.ux_ui` · `arch.architect` | `fable` |
