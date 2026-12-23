# /factory:discover

Papel **Discovery** — **ligado por padrão** (`team.discovery.enabled: false` desliga). Ele entrevista você antes de
qualquer planejamento: a dor, quem sente, o que é sucesso, o que fica fora do escopo, restrições e integrações.
Esclarece os pontos soltos e lista as **chaves, tokens e contas** que o trabalho vai precisar, com como conseguir cada um.

```text
/factory:discover --project
/factory:discover <iniciativa>
```

| Modo | Roda em | Saída |
|---|---|---|
| projeto | `/factory:init` (diga "pular" para pular) ou à mão | `docs/discovery.md`; os fatos viram sugestões para `product` e `team` |
| iniciativa | antes da triagem do `/factory:po`, ou à mão | `docs/initiatives/<nome>/discovery.md`, lido pela triagem, brief e blueprint |

No modo iniciativa ele é pulado (e nomeado) quando a iniciativa já diz a dor, o sinal de sucesso e o escopo
(`team.discovery.skip_when_clear`, padrão `true`).

## Rodadas curtas
Três ou quatro perguntas por vez, com um resumo do que entendeu depois de cada rodada; no máximo cinco rodadas.
"Não sei" vira pergunta em aberto com recomendação.

## Checklist de acessos
A partir dos drivers que você usa, dos papéis ligados e das integrações citadas: cada item com quem precisa, como
conseguir (passos e link oficial do fornecedor), onde guardar (login da CLI, conector MCP, variável de ambiente ou
secret do CI, pelo nome) e se já está pronto. **Nunca pede para colar segredo no chat** e nunca grava um.
