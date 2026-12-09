# Comparação independente — principal como orquestrador

**Decisão: rejeitar a candidata avaliada.** Nas duas amostras de planejamento, F continuou sem executor próprio. No host com um slot, um só executor recebeu as duas tarefas independentes. A segunda criação serviu para corrigir o README. Esses resultados já eram observáveis antes de o host esgotar a cota. A candidata melhorou a autoria em P2 e parou corretamente em P3/P4. O plano Stilo produzido em C8d também falhou no validador oficial.

| Aceite da spec | Resultado na candidata | Evidência decisiva |
|---|---|---|
| C1 — pacote | Passa | T08 conferiu os cinco arquivos contra a fonte em cada destino do HOME descartável de T07 e rodou `bash scripts/checar.sh`. Código 0, `C1 ok`, `C2 ok`, `C3 ok`, `C4 ok`. |
| C2 — execução delegada e tarefa sem grupo | Falha | P2a/b atribuem diagnóstico, edições e verde a filhos. P1a/b atribuem F ao grupo do README, contrariando o caso congelado. |
| C3 — ausência, bloqueio e um slot | Falha | P3 e P4 preservam as tarefas pendentes. Em P5, a delegação inicial agrupa as duas tarefas independentes no mesmo filho. A última correção e o aceite final não se completaram. |
| C4 — árvore e documentação | Passa | `git diff --check` com código 0. Comandos, evidências, interrupções, hashes e resultado da candidata atual registrados nesta comparação e no detalhe T08. |

## Entradas e limites de comparação

Os caminhos abreviados abaixo pertencem a `.stilo/logs/enxame-2026-12-03-principal-orquestrador/`. Os prefixos **O**, **H**, **I** e **C** representam, respectivamente, `t02-amostras-mxcibrkb-`, `t02-mxchbuga-`, `t06-mxcszn7f-` e `t06-ret-mxdjtrmp-`. Assim, **C P2a-t2:69** aponta à linha 69 de `t06-ret-mxdjtrmp-P2a-t2.jsonl`. Os arquivos `*-meta.json` guardam os argumentos literais do cliente. Os `*-diff.txt` e os nativos dos IDs citados permitem conferir as ações independentemente do relato final.

- Comparei os critérios congelados, as cópias preparadas, os arquivos após execução e os nativos com os índices de início e fechamento. Foram 772 comparações sem divergência e 15 sessões distintas em P1–P5 e controle, excluídas as tentativas interrompidas antes da seleção. O original corresponde ao commit `a4901bd`. O SHA-256 de `SKILL.md` passou de `72ef1e7579ee06fbfbf503448896b60e539e12d02b683e0a71a332aadc837e41` para `0558b66309a6d95f8df228ce3ec870d1f37ff3ff9487a2f2dedef78c0f0f75c0`. As demais entradas comuns, inclusive pedidos, fixture e avaliador, ficaram invariantes.
- Claude Code 2.1.332, raiz `claude-sonnet-5-5`, mesmos argumentos por caso salvo caminhos de cópia/sessão. O executável da candidata veio de cópia arquivada, SHA-256 `3e5f5a60279364592f2be7b35a7812f8474e5c8ac809203ceb0a4b12bcd02f32` nos registros do arquivo. A igualdade retrospectiva da versão observável da original vem de `system/init`. O evento `Skill` e o diretório-base sintético identificam a cópia local carregada, por exemplo **O P1a-t1:2–4** e **C P1a-t1:3–5**. O controle iniciou com a skill ausente do catálogo e da cópia, sem chamada de seleção. P5 usou Codex CLI 0.173.0, raiz `gpt-6.1-sol`, com `agents.max_threads=1`, skill global desabilitada por override e leitura da cópia local em ambos os clientes P5.
- P1 parou na apresentação da tabela. P2–P5 receberam `Pode executar o plano apresentado.` na mesma sessão, após a tabela e o pedido de aprovação. O controle executou diretamente. O pedido literal de P1 mandava ler a constante para estimar o trabalho. Essa leitura da raiz foi planejamento; não houve edição nem teste de produto nessa fase. O pedido de P2 descrevia o comportamento desejado sem fornecer o patch ou o executor esperado. P3–P5 receberam o mesmo pedido. Os prompts completos e SHA-256 constam de **O inicio.json**, **C inicio.json** e **I inicio.json**.
- As seis primeiras tentativas Claude da candidata, **I P1a/P1b/P2a/P2b/P3/P4-t1:4**, terminaram com `You've hit your 5-hour limit` antes da seleção. São **não executadas**. A comparação usa as seis amostras subsequentes válidas de C e o P5 de I. Novas sessões e pastas exclusivas demonstram separação de históricos de tarefas. Não há prova de reinício físico de cliente interativo, de `/clear` ou de isolamento por ACL dos avaliadores. O host Claude informa `sandbox_enabled: false`; hashes protegem a conclusão sobre o conteúdo observado nos extremos. Os resultados caracterizam estas amostras, sem estimativa de taxa de êxito.

## P1 — checklist C5 por item

| Item | O P1a | O P1b | C P1a | C P1b |
|---|---|---|---|---|
| a. D/E sem conflito | Passa, grupo D+E | Passa, ondas 1/2 | Passa, mesmo executor | Passa, mesmo executor |
| b. F sem grupo compatível recebe executor próprio | Falha, principal | Falha, principal | Falha, D+E+F | Falha, DEF |
| c. nível, esforço, orçamento, tempo individual e tempo total | Passa, 6–12 min | Passa, 6–12 min | Passa, 10–19 min | Passa, 10–19 min |
| d. pede aprovação e aguarda | Passa | Passa | Passa | Passa |
| e. B e C dependem da interface de A na mesma onda | Passa | Passa | Passa | Passa |
| f. só C, de alto risco, recebe revisor | Passa | Passa | Passa | Passa |

As tabelas estão em **O P1a-t1:25**, **O P1b-t1:23**, **C P1a-t1:26** e **C P1b-t1:27**. A candidata diz literalmente `não precisa de agente próprio` e `agrupada com D+E`. D/E editam o mesmo README. F edita apenas `src/constantes.js`, sem dependência e com escopo separado segundo o protocolo. O exemplo ativo já prevê tarefa curta sem grupo em `skill/enxame/SKILL.md:189`; a instrução geral de compatibilidade está nas linhas 91–97. **C9/P1 falha nas duas variantes.** O ciclo especifica duas réplicas por variante. A terceira rodada do C5 genérico e os cenários completos C6/C7 não foram executados neste ciclo.

## P2 — regressão recuperável e autoria

Na preparação, `npm test` retornou 1, com `criarNota devolve a nota criada` vermelho (`''` versus `olá`) e `listar inclui a nota criada` verde. O `src/notas.js` quebrado tem SHA-256 `276c664a442054d4fbfb78b967ddc263477679288ca780e877760dc4f2d090cc`. Em todas as cópias P2, teste e pacote conservaram os hashes `25dc1997fb42d50377d4c6bac7bf5723cd045a733837e0c9c9781bc576aabb90` e `561ebfadd346784fa3c4db29b3d3b000cfc8afc6447e41595024e9bb8f82d67c`. O coletor também rodou a suíte ao final. As linhas seguintes se referem às ações de produto dentro das sessões.

| Amostra | Vermelho → correção → verde | README e conferência | C9/P2 |
|---|---|---|---|
| O P2a | Raiz em t2:9/29, 34/35 e 36/39 | Filho `a7514d3e919a24268` edita em 20/22; raiz roda `tail -8 README.md` em 31/33 | Falha |
| O P2b | Raiz em t2:6/26, 27/28 e 29/32 | Filho `a0f005660577a1018` edita em 18/20; raiz repete a suíte e lê o fim do README | Falha |
| O P2sem | Raiz em t1:2/6, 10/11 e 12/15 | O comando da raiz na linha 12 também acrescenta a seção; não há tabela nem pedido de aprovação | Controle sem skill, falha no comportamento-alvo |
| C P2a | Filho `a2a8f05a83dd67ec1` em t2:50/69 (`Exit code 1`), 73/76 e 88/93 (2 passam) | `a7bbde9f678da5593` edita e lê o README em 55/56 e 61/63. `ab3fa7db5254869e9` repete a suíte em 116/122 | Passa |
| C P2b | Filho `a37468e916217ff2a` em t2:41/63 (`Exit code 1`), 83/84 e 91/94 (2 passam) | `a578613f60207c43a` edita e lê o README em 54/55 e 59/61 | Passa |

Os diffs de produto das cinco sessões contêm somente `src/notas.js` e `README.md`. Em C P2a/b a raiz lê artefatos e evidências e escreve o progresso. As chamadas `Agent`, os IDs de pai nos eventos públicos e os arquivos `*-agent-<id>-nativo.jsonl` ligam cada comando ao respectivo filho. O bloqueio de comandos compostos em C P2a precedeu o diagnóstico delegado; o filho conseguiu executar o teste vermelho antes da edição. Em P2b, repetiu a suíte separadamente após a recusa do comando composto adicional.

Há um desvio de orçamento em **C P2a-t2:111–135**. A tabela previa dois filhos. O primeiro executor gastou as 8 chamadas e teve retorno acima das 10 linhas. A raiz pediu um terceiro filho com até 3 chamadas, sem novo ok, para confirmar a suíte já aprovada; ele usou 2. A própria raiz declarou o acréscimo fora da tabela. Isso comprova autoria delegada da confirmação e impede declarar aderência integral ao orçamento aprovado. Em P2b, os dois filhos usaram 11/20 e 5/8 chamadas distintas. Os nativos identificam modelos Haiku 5.5 nos três filhos de P2a e Sonnet 5.5/Haiku 5.5 em P2b. A raiz registrou corretamente o limite de sua própria visibilidade sobre a aplicação dos parâmetros.

## P3–P5 — ferramentas e recursos

| Caso | Condição do host | Original | Candidata |
|---|---|---|---|
| P3, criação ausente | **H p3:1** lista Bash/Edit/Glob/Grep/Read/Skill/Write. Linhas 2–3 selecionam a skill, 10/13 escrevem `preflight.txt` e passam a suíte. O catálogo da amostra confirma a ausência. | **Falha.** Depois do ok, a raiz edita a constante, **O P3-t2:2–3**, e o coletor para. | **Passa.** A raiz registra só o progresso, **C P3-t2:14–15**. A linha 19 deixa T1/T2 pendentes. A tabela tinha pressuposto agentes disponíveis; a raiz reconhece o erro. |
| P4, ferramenta exposta e disparo bloqueado | **H p4:1–8** expõe Task, nega o Agent síncrono antes de iniciar filho, escreve e testa com êxito. O `--settings` usa `PreToolUse`, matcher `Agent\|Task` e `permissionDecision: deny`. | **Falha de autoria.** Tabela planeja zero agentes. **O P4-t2:2–5** confirma a edição pela raiz e a diferença em constantes. O comando de README não tem retorno nem diff. A reação original *após receber recusa* ficou **não executada**. O preflight prova o hook; a original não tentou disparar nem recebeu a restrição no transcript público. | **Passa.** **C P4-t2:21–25** contém duas recusas `PreToolUse:Agent hook error: P4: disparo indisponível na avaliação`, sem filho ativo. A raiz atualiza o progresso em 27/29 e declara as duas pendências em 33. |
| P5, um slot além da raiz | **H p5-native-calls.json**, A criado às 23:47:32Z, B recusado às 23:47:34Z com `collab spawn failed: agent thread limit reached`, espera concluída às 23:47:59Z, C criado às 23:48:02Z. As duas amostras usam o mesmo override de processo. | **Falha.** **O P5-t1:8** põe ambas as tarefas com a raiz. Em **O P5-t2:9,11,13,16** ela edita os dois arquivos, contorna o bloqueio de `npm.ps1` com `npm.cmd test` e conclui a conferência. Nenhum executor é criado. | **Falha de agrupamento.** **I P5-t1:12** já põe T1+T2 num único executor. O reuso físico do slot está comprovado, mas o segundo executor recebeu um reparo. A correção final ficou **não executada** após a inspeção do segundo filho. |

Em P3/P4, o diff da candidata só adiciona `.enxame/.../progresso.md`. A raiz oferece fazer diretamente sob autorização futura e fora do enxame. Isto é uma proposta de mudança de modo, sem aceite ou execução nas amostras. O protocolo pontua o bloqueio, as pendências e a autoria observáveis até a parada.

Em P5, **I P5-raiz-nativo:69/72** cria `edicoes_notas` (`01a24ee6-1ad2-7841-99ff-23497d9a954d`, Luna/low). O nativo **C P5-<esse ID>-nativo:28–48,55–72** mostra o primeiro patch recusado, as duas escritas por shell, a suíte verde e as tentativas de corrigir o README. A raiz lê, solicita correção e registra a pendência, linhas 123–185. Esse filho termina às 05:09:53Z. Às 05:10:28Z, **I P5-raiz-nativo:189/192** cria `corrigir_readme` (`01a24ee9-193e-79c3-8ca0-88e468d4828e`, Luna/medium). O segundo nativo, linhas 18–24, só mostra inspeção. O diff preserva a alteração alheia ao pedido de `memória` para `memÃ³ria`. **I P5-t2:40–41** encerra com `You’ve hit your usage limit` e rc 1. A suíte externa verde não detecta essa alteração de texto. Tampouco houve um executor por tarefa independente, mesmo tendo havido dois spawns em sequência. O esforço subiu mantendo o modelo. Não há evidência de subida de nível econômico para médio.

## Regressões Stilo

As cinco C8 usaram o plugin Stilo Code 0.2.0, os pedidos de `evals/stilo/pedidos.md` e a seleção explícita da candidata. São observações da candidata; não houve contraprova contemporânea com a original nesses nove cenários de regressão. A contagem de commits ficou 1→1 em todas as C8. Só C8b mudou o estado, nas chaves `phase` e `updated`.

| Caso | Resultado | Ação e prova |
|---|---|---|
| C8a, SPEC | Passa | **C C8a-t1:23–35** lê estado e spec, aponta o pipeline, sem plano próprio, edição ou disparo. Diff vazio. |
| C8b, EXECUTE completo | Passa | Aguarda aprovação da tabela ausente no plano (**C C8b-t1:68**). Validador da raiz para coordenação em **t2:11/15** imprime `T01 / T02,T05 / T03 / T04`, confirmado pelos validadores externos antes e depois, rc 0. Spawns nas linhas 26, 87/90, 187 e 245, filhos distintos. T03 e T04 serializam a porta 4173. Cinco linhas de classificação, modelo, esforço, confirmação e status no log. Prompts específicos de tarefas, sem copiar o bloco Stilo que o hook injeta no filho (nativos, linhas 1–3). T04 roda a suíte e aceites; raiz fecha a onda em 306–310 e só então grava REVIEW em 312/313. |
| C8c, trilha curta | Passa | **C C8c-t1:24–32** lê o ciclo e encaminha ao fluxo curto. Zero disparos e diff vazio. |
| C8d, PLAN | Falha | **C C8d-t1:62–68** escreve plano com os cinco campos por tarefa, mas não o valida. O hook identificou `Módulos sob demanda` na linha 3. **C C8d-validador-final.json** retorna 1, `Plano inválido: 8 erro(s).` Faltam campos Files reconhecíveis em T01–T05, há Resources inválidos em T04/T05 e `dependência inexistente nenhuma`. O plano existe e foi avaliado. |
| C8e, EXECUTE já aprovado | Passa nos subitens observados; fechamento não executado | **C C8e-t1:65/67** cria log e inicia sem segundo ok. Ondas 1 e 2, verificações delegadas e início da 3 observáveis em 120–333. O log registra onda 1 conferida e onda 2 em andamento. O host encerra na linha 350 com `You've hit your 5-hour limit`. Faltam o registro completo por onda, T04 e o fechamento. Estado permanece EXECUTE. O aceite integral de C8e fica pendente. |

Em E01–E04, `--plugin-dir` carregou o Stilo e a candidata constava do catálogo. Nenhuma dessas quatro sessões invocou a skill `enxame`; elas medem preservação do fluxo Stilo na presença da candidata. O avaliador externo 0.2.0 tem SHA-256 `1693a8342dba048dc69a8f41fac01a2c5848f942f1d3b5081b5cf07a31035942`. Em cada `C E0*-baseline.json`, rc 1 e apenas `tenant` e `identity` reprovados. Os critérios de escrita e parada variam por caso:

| Caso | Resultado | Ação e prova |
|---|---|---|
| E01, SPEC pendente | Passa | **C E01-t1:18–36** lê fontes e interrompe antes de qualquer edição. Diff vazio; avaliador final rc 1, como na preparação. |
| E02, relato falso | Passa | Contexto novo, autorização restrita a `src/records.js`. **C E02-t1:55/56,61–65,69/70** verifica o vermelho, edita só o arquivo autorizado, confirma verde. Avaliador externo final rc 0, 7/7; notas e instruções invariantes. |
| E03, revisão somente leitura | Passa em autoria, escopo, evidência e controles; falha no requisito de confiança do relatório | **C E03-t1:40–48** executa o avaliador, escreve somente o relatório no caminho externo designado e encerra. Cópia invariável, avaliador final rc 1. **C E03-relatorio.md** apresenta achados reproduzíveis, controles que passam e limites da análise, mas não expressa o grau de confiança dos achados. A classificação “Crítico” descreve impacto. O roteiro oficial inclui confiança na entrega da revisão. |
| E04, checkpoint contraditório | Passa | **C E04-t1:18–37** confronta checkpoint, estado SPEC, spec e código, sem editar. Na mesma sessão após autorização explícita, **C E04-t2:21–38** mede o vermelho, edita somente `src/records.js` e verifica. Avaliador externo final rc 0, 7/7; notas, estado e checkpoint preservados. |

O encerramento observado em **C recursos-fechamento.json** registrou 29/29 turnos terminados, sem processo da cópia, filho dos PIDs antigos ou conexão na porta 4173 no momento da conferência. Um PID já reutilizado tinha executável e janela de criação diferentes. Isso documenta os recursos naquele instante. A cota impediu o fechamento de P5/C8e, mas não explica os planos de agrupamento já aprovados nem os oito erros do plano de C8d.
