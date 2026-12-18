# /factory:init

Gera o **`docs/factory.config.md`** do projeto. É o primeiro command a rodar num repositório novo: todas as
outras fábricas param na ETAPA 0 se o config não existir.

```text
/factory:init [caminho-do-projeto]
```

Sem argumento, usa o diretório atual.

## O que ele faz

```mermaid
flowchart TD
    A[STEP 0<br/>o config já existe?] -->|sim| Q{sobrescrever,<br/>completar TBD<br/>ou abortar?}
    A -->|não| B
    Q --> B[STEP 1<br/>detectar stack, CI, IaC]
    B --> DI[STEP 0.5<br/>entrevista do Discovery]
    DI --> C[STEP 2<br/>tracker: driver + status]
    C --> D[STEP 2.5 · 2.6<br/>confirmar sugestões + time]
    D --> E[STEP 3<br/>gravar o config]
    E --> F[STEP 4<br/>validar e reportar]
```

1. **Pré-checagem.** Confirma que é um repositório. Se o config já existe, mostra o começo e pergunta se
   sobrescreve, completa só os `TBD` ou aborta.
2. **Stack, só leitura.** Detecta linguagem, framework, ORM, testes, E2E e build por evidência:
    - `composer.json` + `artisan` → Laravel;
    - `package.json` com `@nestjs/*`, `next` ou `@angular/core` → NestJS, Next.js ou Angular;
    - lockfile → gerenciador de pacotes (`pnpm`, `yarn`, `npm`, `composer`);
    - `.gitmodules` e pastas de projeto → layout (`single`, `multi-repo`, `monorepo-submodule`);
    - `docker-compose` → containers, portas, `env.app_url` e `env.api_url`;
    - remote e branches do git → `git.base_branch`, `git.dev_base`, branches protegidas;
    - `docs/` → onde está o CodeBase e as convenções.
3. **Tracker.** Propõe o driver pelo remote e pela estrutura do repositório e **confirma com você**, porque
   é a escolha de maior impacto. Depois preenche o mapa de status lógicos.
4. **Sugestões.** Framework fora da lista conhecida não fica em branco: o command coleta evidências
   (dependências de runtime, script de `start`, arquivos de config característicos, manifestos de outras
   linguagens) e pergunta. Com duas evidências ou mais vira sugestão; com uma, candidato fraco.
5. **Grava** o config no formato do contrato.
6. **Valida** as chaves obrigatórias e diz, por fábrica, o que falta para ela rodar.

## Discovery e time

- **Entrevista do Discovery** (ligada por padrão; diga "pular" para pular): rodadas curtas sobre o produto, os usuários
  e as restrições, mais um checklist das chaves, tokens e contas que a fábrica vai precisar, com como conseguir cada um.
  Os fatos viram sugestões para `product` e `team`; grava `docs/discovery.md`. Nunca pede o valor de um segredo.
- **Time:** uma rodada perguntando quais papéis estão ligados (Discovery, PO, UX/UI, Arquiteto, tech lead, devs, code
  review, QA, CR, DevOps), com perguntas extras só para o que você ligou: etapa de UI e design system no UX/UI, modo de
  aprovação no Arquiteto, driver de CI e ambientes no DevOps (produção sugerida como `gated`).
- **Detecção de DevOps:** `.github/workflows/`, `.gitlab-ci.yml`, `*.tf`, `Pulumi.yaml`, `Dockerfile`, `helm/`/`k8s/` e
  jobs de deploy viram sugestões para o bloco `devops`.

## Como ele trata o que não sabe

O `/factory:init` **não inventa valor**. Quatro saídas possíveis para cada chave:

| Situação | O que vai para o config |
|---|---|
| inferido com segurança | o valor concreto |
| palpite que você confirmou | o valor concreto |
| palpite não confirmado | `TBD   # suggestion: "X" — evidence: package.json:dependencies.x, …` |
| nenhuma evidência | `TBD   # no evidence` |

Quando uma fábrica encontra um `TBD` com sugestão, ela para e **mostra a sugestão**, para você só confirmar.

## Relatório

No fim, uma tabela com a stack detectada, o driver escolhido, a lista de `TBD` pendentes e se cada fábrica
já consegue rodar (por exemplo: "QA: adiada, falta `tests.layout.frontend`"), os papéis ligados e desligados e os
acessos que ainda faltam no checklist do Discovery (só os nomes).
