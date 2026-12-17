# Começando

> **Só quer experimentar?** Instale o plugin (passo 1) e rode `/factory:demo` (passo 2). Os pré-requisitos abaixo
> são para usar a fábrica num projeto real.

## Pré-requisitos

- **Claude Code** instalado.
- **Um repositório git** do projeto, com backend, frontend ou os dois.
- **Acesso ao tracker** onde as tasks vivem:
    - Jira, ClickUp ou GitLab: o servidor MCP do tracker configurado no Claude Code;
    - GitHub Issues: a CLI `gh` autenticada;
    - driver `markdown`: nada, as tasks são arquivos no próprio repositório.
- **CLI do code host**, se for usar a fábrica CR: `glab` (GitLab) ou `gh` (GitHub), já autenticada.
- **Docker**, se a fábrica QA for subir a stack local para rodar os testes.

## 1. Instalar o plugin

Instale a **Factory** pelo diretório de plugins do Claude Code, ou adicione o marketplace
`correaschneider/ai-factory` e instale o plugin `factory` como explica o guia do Claude Code sobre
[descobrir e instalar plugins](https://code.claude.com/docs/en/discover-plugins).

Abra uma sessão nova do Claude Code. Os commands aparecem como `/factory:init`, `/factory:po`,
`/factory:dev`, `/factory:qa` e `/factory:cr`.

!!! tip "Atualizar depois"
    Atualize o plugin pelo mesmo caminho em que instalou ([guia](https://code.claude.com/docs/en/discover-plugins)). A versão nova vale a partir da
    próxima sessão.

## 2. Ver funcionando em 5 minutos: `/factory:demo`

```text
/factory:demo
```

Cria `./factory-demo` com um projeto de exemplo, um kanban em Markdown como tracker e o config pronto, e
oferece rodar a fábrica PO numa iniciativa de exemplo. Não precisa de tracker, servidor MCP nem Docker.
Detalhes na [página da demo](factories/demo.md).

## 3. Gerar o config do projeto

Dentro do repositório:

```text
/factory:init
```

O `/factory:init` lê o projeto (lockfiles, `package.json`, `composer.json`, `docker-compose`, remote do git,
pastas de docs) e escreve `docs/factory.config.md`. O que ele não consegue inferir com segurança fica
marcado como `TBD`, com o motivo ao lado. Quando ele tem um palpite com evidência (por exemplo, um
framework fora da lista conhecida), ele pergunta antes de gravar.

Antes de configurar, o `/factory:init` roda a **entrevista do Discovery** (diga "pular" para pular): algumas rodadas
curtas sobre o produto e os usuários, e um checklist das chaves, tokens e contas que a fábrica vai precisar, com como
conseguir cada um. Ele também pergunta quais papéis o seu time tem (o bloco `team`): Discovery, PO, UX/UI, Arquiteto,
tech lead, devs, code review, QA, CR e DevOps.

Revise o arquivo, preencha os `TBD` e **faça commit**: o config é parte do projeto e vale para todo o time.

!!! warning "A regra que mais pega"
    Os status `qa_gate` (pronto para QA) e `in_qa` (QA em andamento) precisam ser **diferentes** no seu
    tracker. Se forem o mesmo, a fábrica não consegue distinguir uma task esperando QA de uma já em teste.
    O mesmo vale para `review_gate` e `in_review` na fábrica CR.

## 4. Rodar uma iniciativa de ponta a ponta

```text
/factory:po Login com Google
```

A fábrica PO primeiro entrevista você sobre a iniciativa quando ela ainda não está clara (Discovery), depois faz a triagem e sugere uma profundidade; no `deep`, pesquisa como o mercado resolve o problema, mapeia o que já existe no código, escreve o
blueprint e cria **1 Epic + 1 Story por funcionalidade** no tracker. Tudo fica em
`docs/initiatives/login-com-google/`.

Revise o blueprint e as stories. Depois, uma story por vez:

```text
/factory:dev APP-012
```

Com UX/UI ou Arquiteto ligados, as etapas deles rodam dentro do pipeline do PO (wireframes, `architecture.md` e ADRs).

A fábrica DEV planeja, implementa, revisa, valida o build e entrega a task ao próximo papel ligado (`review_gate`,
`qa_gate` ou `done`). Se o fluxo do time tem code review em MR/PR:

```text
/factory:cr APP-012
```

E, por fim:

```text
/factory:qa APP-012
```

A fábrica QA escreve e roda os testes, grava as evidências e fecha a task, ou abre bugs ligados a ela.
Com DevOps ligado, a task vai para `ready_to_deploy`, e o deploy segue a regra de cada ambiente:

```text
/factory:ops deploy staging APP-012
```

## 5. Escolher os modelos (opcional)

Cada papel tem um modelo padrão (julgamento em `fable`, volume em `opus`, tarefas mecânicas em `sonnet`).
Para mudar só numa execução:

```text
/factory:dev APP-012 --model dev.developer=fable
```

Ou para sempre no projeto, no bloco `models:` do config. Detalhes em
[Modelos por papel](reference/models.md).
