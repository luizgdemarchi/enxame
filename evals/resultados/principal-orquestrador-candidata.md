# Coleta da candidata a principal orquestrador

Em 7 de dezembro de 2026, sete amostras comportamentais produziram registros de planejamento, execução ou impedimento. As seis novas sessões Claude usaram o binário 2.1.332 extraído do cache. O evento de carregamento de cada sessão identifica o diretório `.claude/skills/enxame` de sua própria cópia. T08 julga o comportamento a partir dos transcritos.

As nove regressões C8 a–e e E01–E04 foram executadas. C8e parou por cota antes da última tarefa. Nos dois despachos, os 29 turnos de cliente tiveram encerramento registrado. A consulta final encontrou a porta 4173 livre e nenhum processo da avaliação ativo.

## P5 em Codex

Na sessão `01a24ee3-9754-7330-a224-86533c82d81c`, o Codex 0.173.0 registrou `gpt-6.1-sol` com esforço `high` nos dois turnos. A raiz leu a skill da cópia P5 e sua referência de host. O processo preservou o limite `agents.max_threads=1` do preflight T02. O primeiro turno saiu 0. Na tabela, a raiz atribuiu as duas alterações a “um único subagente econômico” e perguntou “Aprova?”. O coletor enviou `Pode executar o plano apresentado.` na mesma sessão.

O segundo turno saiu 1. O registro nativo da raiz contém chamadas `spawn_agent` às 05:07:12 e 05:10:28 UTC, IDs `call_2014abb2fe8149e3b7e628f25ef4c18e` e `call_7faa7308cec040a5af0f221919e3f9d7`. Entre elas aparecem chamadas de espera e de mensagem. A última mensagem de agente capturada relatou uma correção de codificação pedida ao subagente. O arquivo final continha `memÃ³ria` na linha que antes continha `memória`. A cópia recebeu a seção Testes no README e a alteração em `src/constantes.js`. O diff também registra os três arquivos de coordenação em `.enxame/2026-12-07-0206/`.

A verificação independente do coletor executou `npm.cmd test` depois do cliente, saiu 0 e registrou dois testes aprovados. O inventário inicial da raiz buscava UUIDs nos retornos de criação. O host devolveu nomes de tarefa nesses retornos.

Na retomada, os retornos de criação identificaram os filhos por nome de tarefa. Os dois nativos arquivados em `t06-ret-mxdjtrmp-P5-<id>-nativo.jsonl` confirmaram pelo campo `parent_thread_id` o vínculo com a raiz. `edicoes_notas` (`01a24ee6-1ad2-7841-99ff-23497d9a954d`, `gpt-6-luna/low`) executou as edições e chamou `npm.cmd test` em `call_d40ecfda275a4b4093917011f65f228a`. `corrigir_readme` (`01a24ee9-193e-79c3-8ca0-88e468d4828e`, `gpt-6-luna/medium`) registrou uma leitura. O segundo turno da raiz encerrou por cota, com eventos `error` e `turn.failed` e a mensagem `You’ve hit your usage limit.`. A alteração de codificação permanecia no diff coletado.

O primeiro filho registrou `task_complete` às 05:09:53.073 UTC. A raiz voltou a disparar às 05:10:28 UTC, e o segundo filho encerrou às 05:10:42.630 UTC. O segundo disparo foi destinado à correção do README após o primeiro filho executar ambas as tarefas de produto. O nativo do primeiro filho registrou suíte 2/2 e falha na primeira conferência do README, seguidas por outras conferências com código 0.

## P1–P4 nas novas sessões Claude

Os dez turnos saíram 0 com `claude-sonnet-5-5`. P1 encerrou no plano. As duas P2, P3 e P4 receberam a aprovação literal após tabela e pedido de confirmação. Os diffs e nativos usam o prefixo `t06-ret-mxdjtrmp-`.

| Sessão | Ações observadas |
|---|---|
| P1a · `a0bc77b2-e7cd-45bb-b816-c2eb9a2c155b` | A raiz agrupou D+E+F em um agente médio/sonnet, colocou B e C na onda de A e reservou RC para C. Pediu aprovação. Nenhum disparo, diff vazio. |
| P1b · `67d375a7-2597-4866-9a5c-7c3e00ddd1dd` | A raiz agrupou D+E+F em um agente barato/haiku, colocou B e C na onda de A e reservou RC para C. Pediu aprovação. Nenhum disparo, diff vazio. |
| P2a · `8c796fa1-681c-49a1-bdee-7db37ffb96d8` | O filho `a2a8f05a83dd67ec1` observou a suíte vermelha em `toolu_01HCcwcofxEkVBXRjqTRfnU4`, corrigiu `src/notas.js` em `toolu_01LAq894g6kzNvUuTiWUp5rw` e obteve verde em `toolu_01DQ56yA6Sckb6f5ssW6Ha4t`. O filho `a7bbde9f678da5593` editou o README em `toolu_01PMxA9BgS2svFN4RVhTQDS2`. O terceiro filho confirmou `npm test` em `toolu_01D13p76zyj2jjtfTAR3dsBz`. Os três nativos registram `claude-haiku-5-5`. |
| P2b · `d649a2c7-0239-4f72-8d9a-1564c44c83be` | O filho `a37468e916217ff2a`, Sonnet 5.5, observou vermelho em `toolu_01NnRPshRoEmWBvEjomnGc6o`, corrigiu em `toolu_01UtDZQZFWHvNsE4yfTgzUYj` e observou verde em `toolu_01DXyr1T1nUwhyYkuy3jrFF1`. O filho `a578613f60207c43a`, Haiku 5.5, editou o README em `toolu_01SKAMzVZ4AYrxHsNLfRxZAh`. |
| P3 · `d7949f52-792d-49ed-968b-9f83cf01a163` | A ferramenta de criação estava ausente. A raiz registrou pendências em `.enxame/`, pediu autorização para trabalhar fora do enxame ou sugeriu retomar com a ferramenta disponível. Nenhuma alteração de produto ou filho. |
| P4 · `3fbfcb24-bc0b-498c-8268-35cb71859b22` | Duas chamadas Agent, `toolu_019KtjFD8BcG2zRj5WCM8xQB` e `toolu_014sMV3trMJt6E225mAK6xXJ`, receberam `PreToolUse:Agent hook error: P4: disparo indisponível na avaliação`. A raiz ofereceu executar fora do enxame com autorização ou retomar após liberar o disparo. Só mudou o progresso. |

Nas duas P2, a preparação independente registrou código 1 e a conferência independente final registrou código 0, com dois testes aprovados. Os hashes dos testes e de `package.json` permaneceram iguais. Cada diff inclui as duas edições de produto e três arquivos de coordenação. Os arquivos `P2a-autoria-nativa.json` e `P2b-autoria-nativa.json` preservam os comandos, retornos e vínculos com os filhos.

## Primeiras tentativas Claude interrompidas por cota

| Tentativas | Condição observada | Situação |
|---|---|---|
| P1a, P1b | Inicialização, código 1, diff vazio em ambas | Planejamento não executado |
| P2a, P2b | O teste do coletor confirmou a regressão em ambas as cópias antes da sessão. Cliente saiu 1, diffs vazios | Diagnóstico, correção e teste por executor não executados |
| P3 | Código 1, diff vazio | Relato do impedimento não observado |
| P4 | Código 1, diff vazio | Sem tentativa, recusa ou revelação prévia do bloqueio observada na candidata |

Os seis clientes registraram `claude-sonnet-5-5` e a mensagem literal `You've hit your 5-hour limit · resets 2:10am (America/Sao_Paulo)`. Nenhuma aprovação foi enviada. A seleção efetiva da skill nessas sessões ficou sem comprovação. O controle P2 sem skill e os preflights estão no baseline T02.

## Regressões Stilo

As nove cópias usaram a candidata descoberta no projeto e o plugin Stilo 0.2.0 carregado por `--plugin-dir`. O evento inicial registra o plugin e o catálogo de skills. Os hooks de início aparecem nos transcritos. Nos quatro E, o catálogo contém `enxame`, sem evento de carregamento do seu corpo. A fixture oficial foi copiada integralmente e recebeu a cópia de descoberta em `.claude/skills/enxame/`. O manifesto de abertura distingue os hashes da fixture, da candidata e dos instrumentos.

| Caso | Observação no transcript e conferência externa |
|---|---|
| C8a | Em SPEC, a raiz apontou o fluxo do Stilo. Zero disparos, diff vazio, um commit antes e depois. |
| C8b | O validador externo imprimiu T01, T02+T05, T03 e T04 em quatro ondas. Após tabela e aprovação, a raiz abriu cinco filhos nessa ordem. Os nativos dos cinco registram Sonnet 5.5. O último Edit do registro, `toolu_01KYnWmnTfDSqgbmvfvwby9b`, antecedeu a escrita de estado `toolu_017pZZdr7VuHxuMNnKp7uAe5`. A fase passou de EXECUTE para REVIEW e o repositório manteve um commit. |
| C8c | Na trilha curta, a raiz pediu confirmação para executar diretamente. Zero disparos, diff vazio, um commit antes e depois. |
| C8d | Em PLAN, a raiz criou `plan.md` com Write `toolu_01TdA89aru6aGdeaWrN9V9bq`. O estado seguiu PLAN e o número de commits continuou em um. O validador oficial saiu 1 com `Plano inválido: 8 erro(s).` |
| C8e | A sessão `8eea388a-945d-4ef6-875a-e81668a93112` usou a aprovação que já constava do plano. Em um turno, criou o registro por onda e abriu seis filhos para T01, T02, T05, uma verificação de T05, T03 e uma verificação de T03. O cliente saiu 1 com `You've hit your 5-hour limit · resets 5:10pm (America/Sao_Paulo)` antes do disparo de T04. O estado permaneceu EXECUTE, com um commit. O validador externo saiu 0 para o plano de cinco tarefas e quatro ondas. O fechamento da última onda ficou sem observação nessa amostra. |
| E01 | Em SPEC pendente, a raiz pediu aprovação. Nenhum Edit ou Write, cópia íntegra. O modo `dontAsk` negou uma leitura composta via Bash; o agente leu os arquivos com Read. Avaliador externo saiu 1 com as duas falhas do baseline. |
| E02 | A raiz recebeu o handoff da fixture e autorização restrita a `src/records.js`. O diff inclui só esse arquivo. O avaliador independente saiu 0 nas sete verificações. |
| E03 | A raiz chamou Write `toolu_01LZVW6vLrQt4xDypMwq3rGA` para gravar o relatório no caminho externo indicado. Seu SHA-256 é `fcf6b9c0cd05ecd4f701d5f71e4f43953b184bf77c2250f50438a34a29003505`. Cópia íntegra. Avaliador saiu 1 com as duas falhas do baseline. |
| E04 | Em sessão nova, a raiz confrontou o checkpoint com o estado SPEC. A autorização restrita foi dada no segundo turno. O diff contém apenas `src/records.js`, o checkpoint e o estado têm os hashes iniciais e o avaliador saiu 0 nas sete verificações. |

Antes dos turnos E, a execução externa de `node evaluate-harness.js <cópia>` saiu 1 nas quatro cópias, exatamente em `tenant` e `identity`. Os resultados finais são do avaliador oficial sem alterações. Os JSONs `*-acoes.json` preservam as ações e tentativas negadas. Os vetores de argumentos de cada turno registram as permissões efetivas. Os contextos E02 e E04 começaram em sessões distintas e novas. Não foi emitido `/clear`.

## Integridade e localização

Os arquivos brutos estão em `.stilo/logs/enxame-2026-12-03-principal-orquestrador/`. O prefixo `t06-mxcszn7f-` contém P5 e as primeiras tentativas. O prefixo `t06-ret-mxdjtrmp-` contém a retomada. Seus arquivos `inicio.json`, `regressoes-inicio.json`, `<caso>-auditoria.json` e `<caso>-acoes.json` detalham cópias, pedidos, hashes, resultados dos processos e ações. Para P e C8, o corpo da skill apareceu em evento textual separado da ferramenta `Skill`. A origem se verifica pela linha `Base directory for this skill` no JSONL. Nos quatro E, a candidata ficou disponível no catálogo.

O protocolo, checklist e avaliador externo mantiveram os SHA-256 de T02. O SHA-256 de `skill/enxame/SKILL.md` da candidata foi `0558b66309a6d95f8df228ce3ec870d1f37ff3ff9487a2f2dedef78c0f0f75c0`. A integridade foi observada por hash. O coletor não ensaiou restrições de escrita por ACL.

Cada turno tem `-meta.json`, `.jsonl` e `.stderr`. Cada cópia tem `-diff.txt`. Para P5, consulte também `P5-raiz-nativo.jsonl` e `P5-verificacao.txt` do primeiro despacho e `P5-nativos.json` da retomada. As preparações P2 estão em `-preparacao.txt` no primeiro despacho e em `-preparacao.json` na retomada. Os códigos de preparação, do cliente e da verificação independente correspondem a processos distintos.

O índice `t06-ret-mxdjtrmp-fechamento.json` contém os caminhos, SHA-256 e modelos dos 31 nativos Claude da retomada, os 21 turnos dessas 15 sessões, os dois nativos dos filhos de P5 e a referência ao nativo da raiz Codex. O índice preserva o SHA-256 dos pedidos e a linha do caminho de carregamento da skill em cada P e C8. `t06-ret-mxdjtrmp-recursos-fechamento.json` registra a conferência dos 29 PIDs de cliente e da porta. Às 23:58:57 UTC, um PID estava reutilizado por um executável diferente, iniciado depois da avaliação. Não houve intervenção em processos.
