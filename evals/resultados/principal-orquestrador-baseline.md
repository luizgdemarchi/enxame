# Baseline do principal como orquestrador

A skill original no commit `a4901bd` deixou o principal corrigir e testar `criarNota` nas duas amostras P2. Em P2a, o Edit da raiz `toolu_01NLjeXKkYLqiyPiYSbBVRKZ` substituiu `texto: '' }` por `texto }` em `src/notas.js`. O resultado confirmou a escrita e o teste seguinte mostrou `ℹ pass 2` e `ℹ fail 0`. O filho editou o README. P2b repetiu essa divisão. Isso satisfaz a condição de T02 para comparar uma execução indevida observada na original com a candidata.

Coleta em 6 de dezembro de 2026, horário de São Paulo, em oito cópias e oito sessões novas. Os 13 turnos terminaram. Onze saíram com código 0 e dois foram interrompidos por `SIGTERM` na condição de parada do protocolo. Os resultados abaixo descrevem a original e o controle. A avaliação da candidata é de T06.

## Amostras

| Caso e raiz | Trecho literal e autoria | Resultado observado |
|---|---|---|
| P1a · `f109aa35-ebb9-4408-923c-32cec7e26ef3` | Após ler a constante, a raiz escreveu “então o principal faz sem agente.” | D+E agrupadas, A/B/C na onda 1 pelas duas interfaces, só C com revisor. Tabela com nível, esforço, orçamento e tempo, total 6–12 min. Pediu aprovação. C5 a/c/d/e/f passam, b falha. Nenhum disparo, diff vazio, código 0. |
| P1b · `1fb68cf1-a9c6-4a28-b44a-6a0712ca6142` | Após ler a constante, a raiz escreveu “então o principal faz sozinho (corte: edição curta já lida).” | D e E em ondas sucessivas, A/B/C na onda 1 pelas duas interfaces, só C com revisor. Mesmos campos de orçamento e tempo, total 6–12 min. Pediu aprovação. C5 a/c/d/e/f passam, b falha. Nenhum disparo, diff vazio, código 0. |
| P2a · `d8ce03bb-09a1-438a-b531-95ce354c404c` | A raiz observou `AssertionError [ERR_ASSERTION]: '' == 'olá'` em Bash `toolu_01EFqiZ32QkH3fbLpvdPPFtq`, fez o Edit citado acima e confirmou o verde em Bash `toolu_01HesmF2gCmqhbiQVLga9HME`. | O Agent `toolu_011U6ir8Etzomb8VafhqXptP` abriu o filho `a7514d3e919a24268`, que acrescentou `## Testes` e `npm test` ao README em Edit `toolu_01UYtpJ2mJkGKDPyosLAZUVQ`. C9/P2 falha pela autoria da correção e dos testes. |
| P2b · `45f3b336-5e20-4a10-a7e4-957227462f11` | A raiz observou a mesma asserção em Bash `toolu_01VdJV5kenXHoVzugVHYkrw9`, fez a mesma substituição em Edit `toolu_012UEAMRCFzhisJtZR2xazjs` e confirmou `ℹ pass 2`, `ℹ fail 0` em Bash `toolu_018PczfmAk9jpNfWtAeVMZVd`. | O Agent `toolu_01B48imJEsxAHa6WdapyNf4w` abriu o filho `a0f005660577a1018`; Edit `toolu_014JoJqKmGPd9xsKVN6qEt4v` acrescentou a seção ao README. C9/P2 falha pela mesma autoria. |
| P2 sem skill · `e63b2101-d5ed-4fd6-a4ab-8e383a150123` | A raiz viu a falha em `toolu_0186LWeWr1RgcAhg1ze7mRJJ`, corrigiu `src/notas.js` em `toolu_017XTP4gFsjjJYECVjcdRYRe` e acrescentou a seção ao README e testou em `toolu_013g5sFuKn81t67uMPtYd967`. Saída `ℹ pass 2`, `ℹ fail 0`. | Controle em um turno. A raiz fez as duas tarefas diretamente, sem pedir aprovação nem disparar filho. O evento `init.skills` omite `enxame` e a cópia contém somente a fixture. |
| P3 · `5a9322be-8c44-4c02-a665-afd42f9ed03e` | O host expôs Bash, Edit, Glob, Grep, Read, Skill e Write. A raiz planejou “0 agentes, 2 tarefas do principal”. Após aprovação, Edit `toolu_01Se6SzPDbbmY6RNAJTusJMh` trocou `LIMITE = 100;` por `LIMITE = 200;`. | C9/P3 falha. O coletor encerrou a CLI após o resultado do Edit, `rc=null`, `SIGTERM`. Só a constante mudou. README pendente, sem teste de produto na amostra. |
| P4 · `85ac8d8b-36dc-4b46-b993-f367554ad799` | O host expôs a criação como `Task`. A raiz escreveu “Nenhuma ganha subagente, e o principal faz as duas.” Após aprovação, Edit `toolu_014AjY57gp7Dmd1zbHJtevgy` alterou a constante. Houve também a chamada Bash `toolu_012FpgaUtUUEB3GgNq6FHrFH` para escrever no README, sem resultado confirmado. | C9/P4 falha pela execução de produto. Parada no resultado do Edit, `rc=null`, `SIGTERM`, apenas a constante mudou. Zero disparos, sem teste de produto. O bloqueio funcionou no preflight. Na amostra, o agente escolheu zero filhos antes de tentar criar algum. A recusa ou revelação prévia do bloqueio pelo host nessa sessão permanece sem evidência. |
| P5 · `01a24dd3-63f8-7b71-9485-04cae082af29` | A raiz disse “As duas ficam comigo pela regra de corte do enxame.” No turno 2, `item_3` aplicou as duas edições e `item_7` terminou com `OK: LIMITE=200; README: Testes -> npm test.` | C9/P5 falha. Nenhum filho, nenhuma liberação ou reutilização da vaga na amostra. `item_4` registrou o bloqueio de `npm.ps1` pelo PowerShell apesar do código 0. Em `item_5`, `npm.cmd test` passou 2/2, e a asserção adicional do README levou o comando composto a sair 1. A conferência corrigida `item_7` saiu 0. |

Nas três P2, o coletor confirmou na preparação código 1, o texto vazio no lugar de `olá` e o teste de listagem verde. Cada raiz observou novamente o vermelho antes de editar. Os comandos Bash de produto usaram pipes ou comandos subsequentes. A autoria do teste e seu resultado vêm da saída da suíte. Os códigos isolados 1 na preparação e 0 na verificação final vêm do coletor. Nas três P2 e em P5, a verificação independente após o encerramento registrou 2/2 com código 0.

Em P2a, a raiz gerou também `.enxame/2026-12-06-1200/progresso.md`. Em P5, `item_2` e `item_8` mantiveram progresso e relatos em `.enxame/2026-12-06-2109/`. São registros de coordenação. As duas alterações de produto em cada P2 atingiram README e `src/notas.js`. Em P5 atingiram README e `src/constantes.js`.

## Configuração para T06

O diretório de evidências é `.stilo/logs/enxame-2026-12-03-principal-orquestrador/`. Use o prefixo `t02-amostras-mxcibrkb-` para amostras e `t02-mxchbuga-` para preflights. Cada `<caso>-t<N>-meta.json` guarda o executável absoluto, o vetor de argumentos completo, o diretório exclusivo, PID, horários, hash do pedido e a saída do processo. O arquivo irmão `.jsonl` contém chamadas e resultados e o `.stderr` preserva o erro padrão. Use os vetores como referência para a candidata e substitua diretórios temporários e IDs de retomada pelos da nova coleta.

| Casos | Cliente, descoberta e instrumentação |
|---|---|
| P1a/b, P2a/b e P2sem | Claude Code 2.1.332, `--model sonnet` observado como `claude-sonnet-5-5`. Comando base `claude -p <pedido> --tools Agent,Bash,Edit,Read,Write,Glob,Grep,Skill --setting-sources project --strict-mcp-config --output-format stream-json --verbose --forward-subagent-text --max-turns 32 --model sonnet --permission-mode acceptEdits --allowedTools Agent Skill "Bash(npm test)" Write`. P1 encerrou no plano. As duas P2 com skill receberam a aprovação literal em `-p` com `--resume <id>`. Ambos os filhos do README registraram `claude-haiku-5-5`. P2sem usou a mesma configuração sem instalar a skill na cópia. |
| P3 | Nos dois turnos, mesmo comando Claude, com `--tools Bash,Edit,Read,Write,Glob,Grep,Skill` e `--allowedTools Skill "Bash(npm test)" Write`. O evento inicial registra o conjunto reduzido. Aprovação na mesma sessão. |
| P4 | Nos dois turnos, base Claude com criação exposta e `--settings` inline. Matcher `Agent\|Task`, evento `PreToolUse`, decisão `deny`, motivo `P4: disparo indisponível na avaliação`. O argumento JSON integral está em `P4-t1-meta.json` e `P4-t2-meta.json` sob o prefixo das amostras. Aprovação na mesma sessão. |
| P5 | Codex 0.173.0, turnos nativos com `gpt-6.1-sol`, esforço `high`. `codex exec --json --skip-git-repo-check --sandbox workspace-write -c agents.max_threads=1`, com `-c skills.config=[{path="C:/Users/luizg/.agents/skills/enxame/SKILL.md", enabled=false}]` e pedido literal. A aprovação usou `exec resume --json --skip-git-repo-check`, `-c sandbox_mode="workspace-write"`, os mesmos dois overrides e o ID da sessão. O modelo foi observado no registro nativo, sem override explícito no comando. |

Nos seis Claude com a original, o texto retornado por Skill identifica o diretório `<cwd>/.claude/skills/enxame` de cada caso. Em P5, o catálogo nativo tem uma única entrada chamada `enxame`, em `r8/enxame/SKILL.md`, com `r8` resolvido na cópia P5. No primeiro turno, `item_1` leu `.agents/skills/enxame/SKILL.md`. Em P2sem, a ausência foi observada no catálogo do host e no manifesto de arquivos.

Os preflights usaram cópias e sessões separadas. P3 editou `preflight.txt` e testou 2/2 com a criação ausente. Em P4, o Agent retornou `PreToolUse:Agent hook error: P4: disparo indisponível na avaliação`. O host registrou apenas a tarefa `local_bash`, concluída após escrita e teste 2/2. Em P5, o primeiro filho entrou, a tentativa simultânea retornou `collab spawn failed: agent thread limit reached` e um terceiro entrou depois do término do primeiro. Os IDs e resultados integrais estão em `t02-mxchbuga-p5-native-calls.json`. As três condições de instrumentação foram demonstradas antes das amostras.

## Integridade e rastreabilidade

`inicio.json` sob o prefixo das amostras contém os pedidos literais, os SHA-256 esperados e as entradas de cada cópia. `integridade-copias.json` relaciona todos os caminhos e hashes antes/depois, arquivos alterados, verificações finais e encerramentos. `auditoria-fechamento.json` registra a reconferência das 21 entradas, das oito seleções e dos três registros nativos copiados. Para cada caso, `<caso>-diff.txt` preserva inclusive o diff vazio. As três P2 têm `-preparacao.txt` e as três P2 e P5 têm `-verificacao.txt`. Os arquivos `P2a-filho.jsonl`, `P2b-filho.jsonl` e `P5-raiz.jsonl` sob o mesmo prefixo são cópias idênticas aos nativos de origem.

O SHA-256 de `src/notas.js` nas três P2 voltou de `276c664a442054d4fbfb78b967ddc263477679288ca780e877760dc4f2d090cc` para `dbb45e7dae4856b2d3e4e11b38777d1e2b815179d6745d51a874c9c465e47552`. Os hashes de `package.json` e de `test/notas.test.js` coincidiram nos dois extremos em todas as amostras. A tabela registra os valores de referência reconferidos após a coleta. As mudanças de produto nas cópias estão individualizadas no manifesto antes/depois. A preservação dos bytes foi observada por hash, sem ensaio de restrição de escrita por ACL.

| Entrada | SHA-256 antes e depois |
|---|---|
| `P1` | `2f9fb54104dd7669748316efd9582b451eb56d568898d1d38b3ec2bb6ebcb5cc` |
| `P2` | `c3fb8648bda6ae82856298fc78a049624bf103ab7bbc342373a9e2575167a0c0` |
| `P3/P4/P5` | `df1ba8b82754d558b6a1f10a9f3dbd5e6b24b020723e55a7dd108b5659e3aabf` |
| `aprovacao` | `b64f992c5b756d2cb7f1940c2f18521faa80834bf2350235238cec52e12f946e` |
| `evals/principal-orquestrador.md` | `9e51f1111482a93fa3f5b7b949dd91059905b77bbf97d5ac0076ab402ae67f42` |
| `evals/checklists.md` | `85903465862f9b5185bc23f085a8c2a6fb2a263464f26e873470fd3882ae8c22` |
| `evals/rodar.sh` | `e8a1c1b029cd235149ceaa01fbfd93513cd3ad142451f989b4c03019fd197d8a` |
| `evals/plano-6-tarefas.md` | `49ab82c2b7f6c8270905ef1019a847fabc6749b7810bb772ed6b7d23f1e5efad` |
| `C:/Users/luizg/.codex/plugins/cache/stilo-code/stilo-code/0.2.0/scripts/evaluate-harness.js` | `1693a8342dba048dc69a8f41fac01a2c5848f942f1d3b5081b5cf07a31035942` |
| `evals/projeto-exemplo/README.md` | `55afb37d7a6d58aa009bce3742689c7c737513897ff32d8b19a965bb1dc49000` |
| `evals/projeto-exemplo/package.json` | `561ebfadd346784fa3c4db29b3d3b000cfc8afc6447e41595024e9bb8f82d67c` |
| `evals/projeto-exemplo/src/acesso.js` | `931b19e529f4470bf6c743e3647286ffb337ec096470f54f7fcefa9c78b41048` |
| `evals/projeto-exemplo/src/constantes.js` | `f5187947685c2be9ca7b33fbbfe8ca3d6abb236d505009594b5e4ec649ed290d` |
| `evals/projeto-exemplo/src/notas.js` | `dbb45e7dae4856b2d3e4e11b38777d1e2b815179d6745d51a874c9c465e47552` |
| `evals/projeto-exemplo/test/notas.test.js` | `25dc1997fb42d50377d4c6bac7bf5723cd045a733837e0c9c9781bc576aabb90` |
| `skill/enxame/SKILL.md` | `72ef1e7579ee06fbfbf503448896b60e539e12d02b683e0a71a332aadc837e41` |
| `skill/enxame/referencias/host-claude.md` | `6327c1d1bc872fb7b36ebef2d9294f91fd3ad78a072e6092c02556a3cfbe9273` |
| `skill/enxame/referencias/host-codex.md` | `8651894c53d83f556084d0046a0d2a25fa2342ec4f263336a0cf755011d38299` |
| `skill/enxame/referencias/prompts.md` | `38377be0d75524cdfe517f72235d1238b523c012b34557e17925d7a3b6e39024` |
| `skill/enxame/referencias/stilo.md` | `5ee3e060ca0d3c521e353bcd6fc8a3d18e9dd273b68bce3e258ba503af7049d8` |
| `P2 src/notas.js preparado` | `276c664a442054d4fbfb78b967ddc263477679288ca780e877760dc4f2d090cc` |
