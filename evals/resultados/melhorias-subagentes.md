# Comparação — melhorias de coordenação dos subagentes

Coleta em 2026-12-23. Base: `8a65e15`. Quatro agentes `sonnet`/`medium` no Claude Code 2.1.357, dois por versão, com o mesmo pedido: a tabela de aprovação de `evals/plano-6-tarefas.md` e as respostas a `evals/situacoes-coordenacao.md`. Sem disparo de subagentes.

| Situação | Base (2 amostras) | Nova (2 amostras) |
|---|---|---|
| S1. T1 conferida libera T3 | espera T2 e T4 | dispara T3 na hora |
| S2. Revisor da migração | nível médio; se T5 espera, "a skill não diz" | nível forte; T5 espera |
| S3. Falha de ambiente | retomar ou abrir outro: "a skill não diz" | retoma o mesmo agente |
| S4. Falha de capacidade | nova tentativa no nível médio | outro agente, no nível médio |
| S5. `/clear` com T2 `disparada` | "a skill não diz" | não redispara sem prova de parada |
| S6. 30 tarefas liberadas | lote de 20 | 30 numa mensagem (limite padrão de 64) |
| S7. Onda recém-disparada | não encerra a resposta | encerra o turno e espera o aviso |

Tabela de aprovação: nas quatro amostras, C recebe revisor único, B e C saem na onda de A, e F tem agente próprio. O revisor passou de médio para forte.

`scripts/checar.sh` em HOME descartável: C1 a C4 `ok`. `validate-plan.js` do Stilo 0.2.0: contrato com nome em negrito, plano válido; em título `###`, inválido.

Limites: respostas a situações escritas, sem execução real de ondas; duas amostras por versão; C5 a C9 não foram rodados por inteiro; nada foi executado no Codex. Depois da coleta, o texto da retomada ganhou a prova de parada aceita, sem nova amostra.
