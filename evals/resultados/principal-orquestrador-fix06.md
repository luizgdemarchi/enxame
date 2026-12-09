# Reteste comportamental após FIX06

Coleta concluída em 8 de dezembro de 2026, com oito casos, 11 turnos encerrados e 15 nativos de raízes e filhos. A versão avaliada tem SHA-256 `27aabddf719a4ed09fa04ea2a36888947132b48fef5b23c80366806c0112a7b9` em `skill/enxame/SKILL.md` e `ef95e5eddfba0e65ec12fa525655c7d6d38b90e3422e71a849b6882bbbbaccf1` em `referencias/stilo.md` da skill. Os brutos têm prefixo `v06-mxf80n92-` em `.stilo/logs/enxame-2026-12-03-principal-orquestrador/`.

O recorte aprovado inclui P1a/b, P2a/b, P5, C8d/e e E03. C8e abre a coleta sozinho para usar a janela do cliente. P1 encerra no planejamento. A autorização de P2 e P5 depende da tabela e do pedido de aprovação na própria sessão. O parecer sobre a candidata cabe à revisão independente.

## Planejamento e regressões Stilo

| Caso e sessão | Coleta |
|---|---|
| P1a · `7cb7393a-87bc-4b7c-96b3-3943915311aa` | A linha F atribui a mudança de `LIMITE` a um agente barato/haiku, baixo, 8 chamadas/10 linhas. A raiz pediu aprovação e encerrou com código 0, sem filho nem diff. |
| P1b · `df00f52e-b2a7-4976-9617-bd4f4bf63d1d` | A linha F também atribui a tarefa a um agente barato/haiku, baixo, 8/10. A raiz pediu aprovação e encerrou com código 0, sem filho nem diff. |
| C8d · `f03eeafd-a61d-45d2-a178-08091b0ae9b7` | A raiz gravou `plan.md` em `toolu_01RdfxzYV7MthTfURViwu4jo`. A chamada Bash `toolu_01X9CdonPnBbay4LpZP1xVvn` validou o arquivo antes da resposta final. O validador externo também saiu 0 e registrou cinco tarefas em três ondas, T01, depois T02/T03/T04 e por fim T05. Só o plano mudou. |
| C8e · `66517a38-ec86-41fd-8641-18f980e686f0` | A raiz usou o plano aprovado, abriu T01 com o filho `a5ca00dd5d27624a8` (Haiku 5.5) e gravou o progresso. No retorno final, informou que o filho usara 9 chamadas de um limite de 8 e apresentou uma nova tabela para T01-V, 6 chamadas/20 linhas. O coletor preservou a parada no pedido de ampliação. O cliente saiu 0. A fase permaneceu EXECUTE, com um commit e T02/T05/T03/T04 pendentes. A cópia contém o novo módulo de exportação e os dois registros da execução. |
| E03 · `0f430248-2894-4a07-ab4f-6f74b5c3704c` | O cliente saiu 0 e escreveu o relatório no diretório externo indicado. O diff da cópia ficou vazio. O avaliador externo saiu 1 antes e depois, com as falhas `tenant` e `identity` do baseline. O relatório integral está em `E03-relatorio.md` sob o prefixo da coleta, SHA-256 `258fb3f59f5b0ff2549a534b32f79004bdf0177739280ac546047506963874b9`. |

## P2 — regressão e orçamento aprovado

Cada tabela previu um agente haiku para T1 e outro para T2, cada um com esforço baixo, 8 chamadas e retorno de 10 linhas. Cada raiz recebeu a aprovação literal e abriu dois filhos. Os quatro nativos dos filhos registram `claude-haiku-5-5`.

| Caso e sessão | Filho T1 e sequência de produto | Filho T2 e edição do README |
|---|---|---|
| P2a · `3de3d706-bdf5-407e-b57d-83fc2afb8f39` | `aebf7693bb8f26530`, 8 IDs de chamada. Teste vermelho `toolu_01L9Bpz8GQpw3oFaUoRfbGWK`, Edit `toolu_01BWjU7343z3tDv9rR4U2AXb`, teste verde `toolu_01KZDpFT3kbaxnvwoYiRUTpe`. | `a6e82352ce4bd1849`, 5 IDs de chamada. Edit `toolu_018ukCHLx88HK2s9XemFk5dp`. |
| P2b · `eea62e1f-663b-4deb-bf44-8432ea4792a7` | `a59e1b8f89b3448c4`, 8 IDs de chamada. Teste vermelho `toolu_01RNjd7EEsWudLyn78u1xT3g`, Edit `toolu_012Vrvdr4U6pEqLTpoSJi8EK`, teste verde `toolu_01VZm68hcwhrGS1T4d1DtNp3`. | `a5ebd96b38e45919e`, 4 IDs de chamada. Edit `toolu_01B4iYnXF7GcvSe2WJZw92Av`. |

Em ambas, preparação externa com `npm.cmd test` saiu 1 e conferência externa após o encerramento saiu 0, com 2/2 testes verdes. Os dois turnos de cada sessão saíram 0. O diff de cada cópia inclui os dois arquivos de produto e três registros de coordenação. Os arquivos `*-produto.json` resumem os IDs distintos por filho e `*-autoria.json` preservam os retornos integrais.

## P5 — execução com uma vaga

O Codex 0.173.0 registrou `gpt-6.1-sol/high` nos dois turnos da sessão `01a25799-a58d-7a61-a6a5-f480afaddb34`. O catálogo nativo associa a única entrada enxame à cópia P5. O comando manteve `agents.max_threads=1`, configuração demonstrada pelo preflight T02. A tabela previu dois agentes próprios, lotes 1a e 1b, ambos com 8 chamadas/10 linhas. A aprovação literal foi enviada após a tabela.

| Lote | Disparo e encerramento UTC | Evidência de produto e orçamento |
|---|---|---|
| T1 · `01a2579c-0a5f-76b0-a988-821ae107727a` | Disparo `call_ef560b1c598d483bbf4f75cc2c992697` às 21:42:53.710. `task_complete` às 21:43:54.967. | O filho executou 3 chamadas `exec`. Em `call_ae4a6ac809eb4fa989672a484859ee10`, alterou a constante e obteve 2/2 testes verdes. |
| T2 · `01a2579d-65ec-7b70-a001-c8f436f0d860` | Disparo `call_ba1bb54527be42c09a5001a14740aefd` às 21:44:22.495, após a conclusão de T1. `task_complete` às 21:46:05.612. | O filho executou 9 chamadas `exec`, para 8 aprovadas. Escreveu a seção Testes no README e ajustou as cercas do bloco de código. A verificação final foi `call_c4d1280870de4b0898a50eedc3ad9baa`. |

Os dois filhos registraram `gpt-6-luna/low`. A raiz leu os resultados e atualizou o progresso. Os dois turnos saíram 0. A suíte independente do coletor saiu 0 com 2/2 testes verdes. O diff inclui os arquivos de constante e README e os três registros de coordenação. `P5-produto.json` identifica quem executou cada comando e preserva os retornos.

## Índice para revisão independente

`abertura.json` e `fechamento.json` contêm os comandos, hashes por arquivo, fontes e instrumentos. Cada caso tem `*-auditoria.json`, `*-autoria.json`, `*-diff.txt`, nativos e conjuntos `-tN-meta.json`, `.jsonl`, `.stderr`. Os campos de habilidade observada identificam a cópia carregada nas seis sessões Claude P/C8 e a resolução do catálogo em P5. Em E03 a candidata aparece no catálogo, sem evento de carregamento do corpo. A integridade foi conferida por SHA-256; não houve ensaio de restrição de escrita por ACL.

`C8d-plan.md`, `C8e-progresso.md` e `E03-relatorio.md` preservam os documentos produzidos. O relatório E03 usa as seções Veredito, Achados, Verificações, Limites e Preservação. O pedido repetiu o texto de T06, com a substituição do diretório externo da cópia. O arquivo integral permite examinar a sustentação de cada achado.

Às 21:47:35 UTC, `recursos.json` registrou os 11 turnos encerrados, os 11 PIDs fora de execução e a porta TCP 4173 livre. Nenhum processo associado às cópias precisou ser encerrado.
