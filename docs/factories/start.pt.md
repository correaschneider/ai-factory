# /factory:start

Pede para a fábrica **se apresentar para o projeto em que você está**: o que cada fábrica faz, quais estão
prontas aqui e o único comando a rodar em seguida.

```text
/factory:start
```

Só lê: nenhum arquivo é escrito, nada muda no tracker, nenhum build ou container roda.

## O que ela responde

| Estado do projeto | Resposta |
|---|---|
| Sem `docs/factory.config.md` | o que as fábricas PO, DEV, QA e CR fazem e por onde começar: `/factory:demo` (projeto de exemplo, uns 2 minutos) ou `/factory:init` (configurar este projeto) |
| Com config | o time (papéis ligados e desligados), quais fábricas estão prontas e, nas que não estão, as chaves de config que faltam; stories esperando no backlog ou no QA, quando o tracker pode ser listado; iniciativas recentes; **um** próximo comando |

O próximo comando segue uma ordem fixa: preencher o que trava uma fábrica → QA, CR ou DevOps para a story que espera
por eles (só papéis ligados) → DEV para a story no backlog → PO para uma iniciativa nova (ou DEV numa task criada à mão
quando o PO está desligado).

## Quando rodar

Logo depois de instalar o plugin, e sempre que abrir um projeto e quiser saber em que pé ele está. O plugin não
se apresenta sozinho: ele não roda nada sozinho, então o `/factory:start` é a porta de entrada.
