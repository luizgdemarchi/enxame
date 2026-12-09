# Revisão técnica 06 do ciclo principal-orquestrador

Snapshot da árvore em REVIEW, base e HEAD `a4901bde65429e6ebb21000d5ce1d25ff1e80dbe`, índice sem mudanças. Revisão independente dos entregáveis T01–T08. A comparação rejeita a candidata, cuja SKILL.md tem SHA-256 `0558b66309a6d95f8df228ce3ec870d1f37ff3ff9487a2f2dedef78c0f0f75c0`. O estado e a revisão formal ficam a cargo do coordenador.

## Cobertura, fontes e exclusões

Li o módulo revisor do Stilo 0.2.0, a spec, o plano, o protocolo congelado, os checklists, o diff de README e das quatro instruções, o diff de estado e os quatro relatórios deste ciclo. Confrontei as conclusões de T08 com os prompts, respostas, chamadas, resultados de processos, diferenças de arquivos e controles identificados abaixo. Os registros abreviados pertencem ao mesmo diretório deste parecer. O = `t02-amostras-mxcibrkb-`, H = `t02-mxchbuga-`, I = `t06-mxcszn7f-`, C = `t06-ret-mxdjtrmp-`. Um sufixo `P1a-t1:26` indica a linha 26 do JSONL correspondente.

O plano T01–T08 previu o protocolo e o checklist antes da coleta original, a implementação nas instruções e no README, a coleta da candidata, o pacote e uma decisão independente. Os oito trabalhos têm entregáveis. T06 registrou interrupções e T08 rejeitou a candidata. Concluir a coleta e o julgamento documentados permite revisar o ciclo, mas o aceite do comportamento e parte da evidência continuam abertos. A árvore só traz o estado e os arquivos inventariados abaixo. Nenhum design.md no ciclo. Ausentes mudança executável em produção, nova dependência, instalação e alteração do plugin. Não se aplicam análise de tipos, layout, rede, entradas SQL ou HTML. O limite de concorrência, as aprovações e a recuperação de indisponibilidade se aplicam diretamente.

A rodada 06 é a primeira desta spec (spec, linha 6). Reviews 01–05 e evidências de ciclos encerrados ficaram fora do alvo, inclusive seus achados. Não repeti a coleta com modelos nem o pacote já validado. Os brutos foram inspecionados por amostra dirigida e os 772 cruzamentos integrais são trabalho registrado de T08. A mesma cautela vale para a aplicação de modelo/esforço. Para esta revisão foram solicitados gpt-6.2-astra/high, sem confirmação da ferramenta.

### SHA-256 dos bytes do snapshot

`git diff --name-only a4901bd` e `git ls-files -o --exclude-standard` forneceram o conjunto. `Get-FileHash` identificou cada arquivo. Os sete primeiros são modificações da árvore de trabalho, os demais são novos. A pasta dos dois documentos é `docs/ciclos/2026-12-03-principal-orquestrador/`. Os relatórios ficam em `evals/resultados/`.

| Arquivo | SHA-256 |
|---|---|
| .stilo/state.json | 90A664F67E73409434030C37DED21745EB71486ACABCEEBB69353719BA47CDBA |
| README.md | F2306162DEF0172B0004035CC0F36C0D6BF992496CA05BF3A9FCA7A47F3801F0 |
| evals/checklists.md | 85903465862F9B5185BC23F085A8C2A6FB2A263464F26E873470FD3882AE8C22 |
| skill/enxame/SKILL.md | 0558B66309A6D95F8DF228CE3EC870D1F37FF3FF9487A2F2DEDEF78C0F0F75C0 |
| skill/enxame/referencias/host-codex.md | 74348AD3B649CD5833279E8347631E2E354499BE1CA1985CA156B72C2F6EB260 |
| skill/enxame/referencias/prompts.md | 9AF8E00331562064DB593DF93B4649EC00284C2E15F3D3A00D46DC88579E8E1A |
| skill/enxame/referencias/stilo.md | 0EE00B9BE0D7F81B430D12DF9FC9A9B1ADE4628F32298B9797CE12FC38D64578 |
| plan.md | 4B7329D8A6AF1FA1BD7FD1D95821227E93E8709398B696DB0E1531C35A95DC20 |
| spec.md | 48150E2A0F175CEC3354E877E0BD3E14B37F70AAA72F7FC87EA2F995EDBD0014 |
| evals/principal-orquestrador.md | 9E51F1111482A93FA3F5B7B949DD91059905B77BBF97D5AC0076AB402AE67F42 |
| principal-orquestrador-baseline.md | A11EF325E549EF69B232ECC26D9C380B825200491CED5C97C669307A62DC2013 |
| principal-orquestrador-candidata.md | 8CBEE8E41FACE186B0C80DC05C4D67C745932596D5336D2F4892520A8F760CD9 |
| principal-orquestrador-comparacao.md | 8603F128E2ACF92CA7A06299F8B75DAF57178F70F2AB19EA6C703AE46B4B4F52 |
| principal-orquestrador-estatico.md | 43E1AC0A58537B624534D2FBC0FD3C3D5EE4A182EE5EABAE74565433BC2C1FB9 |

## Resumo por gravidade

| Críticos | Altos | Médios | Baixos | Saída técnica |
|---|---|---|---|---|
| 1 | 2 | 0 | 1 | FIX. C2 e C3 falham parcialmente pela mesma decisão de agrupamento. |

## Achados

### 1. O corte junta tarefas independentes de escopos distintos

- **Arquivo** `skill/enxame/SKILL.md:95`.
- **Gravidade** crítico.
- **O que quebra** Em P1a/b, a alteração da constante F recebe o executor de D/E, que só compartilham o README entre si. Em P5, a raiz aprova um agente para as duas entregas independentes e usa a vaga liberada para reparar a segunda. Isso viola os casos executáveis de C2 e C3. As três decisões ocorreram antes de qualquer limite de uso.
- **Como corrigir** Na regra de corte, exigir que a ficha indique o vínculo concreto de escopo antes de agrupar, por exemplo a edição do mesmo entregável ou uma cadeia compatível. Edições curtas já lidas em entregáveis independentes, sem vínculo, conservam seus executores. Calcular os lotes depois dessa atribuição. Reavaliar P1 e P5 com o protocolo congelado.
- **Evidência** Leitura das respostas reais C P1a-t1:26 (`D+E+F`), C P1b-t1:27 (`DEF`), I P5-t1:12 (`T1 + T2`, agente único). I P5-raiz-nativo:69/72 cria `edicoes_notas` e :189/192 cria `corrigir_readme`. O pedido literal distingue duas tarefas em `evals/principal-orquestrador.md:25`; as regras de P1 e P5 estão nas linhas 42–45 e 68–73.
- **Confiança** alta.
- **Contraprova verificada** O exemplo em SKILL.md:188–189 já separa README e constante, e a referência do Codex prevê lotes de um. Ambas as respostas P1 justificam o agrupamento pela edição curta previamente lida. Em P5 houve dois spawns reais, mas o segundo só tratou do reparo. O preflight H p5-native-calls.json confirma `agent thread limit reached` e reuso. No original F ficava com a raiz. O erro específico de agrupar essas tarefas em um filho aparece com a nova regra.
- **Classificação** confirmado.
- **Origem** introduzido (regra de atribuição ao grupo e resultado observado nas amostras da candidata).
- **Estado** corrigido na instrução. Evidência comportamental obrigatória pendente em P1a/b e P5, incluindo o aceite final de P5.
- **Evidência da correção em FIX** `skill/enxame/SKILL.md:69` e `:91–99` exigem e justificam o vínculo na ficha antes do corte. Sem vínculo, a tarefa ganha executor próprio antes de calcular ondas e lotes. `skill/enxame/referencias/stilo.md:46–47` aplica a mesma regra em PLAN.

### 2. Uma conferência adicional ultrapassou o orçamento aprovado

- **Arquivo** `skill/enxame/SKILL.md:261`.
- **Gravidade** alto.
- **O que quebra** Em P2a, T1 gastou suas oito chamadas. A raiz criou um terceiro executor com até três chamadas para repetir a suíte. O usuário havia aprovado dois executores. O desvio só lhe foi comunicado após a despesa.
- **Como corrigir** Antes de atribuir nova conferência, ler a evidência já recebida. Se faltar prova, confrontar a verificação com o executor e o saldo previstos. Se exigir ampliar a tabela, apresentar a mudança e aguardar o ok antes de disparar.
- **Evidência** C P2a-t2:93 já registra `pass 2`, `fail 0`, `is_error:false`. A linha 111 pede Agent com até três chamadas, 112 confirma abertura do filho, 116/122 repetem `npm test` e 133 registra “terceiro agente haiku, fora da tabela aprovada”. O primeiro retorno omitiu o código numérico, motivo declarado pela raiz.
- **Confiança** alta.
- **Contraprova verificada** A regra atual diz “no escopo aprovado” e, na linha 272, preserva o orçamento. As linhas 214–215 explicitam nova tabela quando *o usuário* muda as tarefas. A própria raiz reconheceu a ampliação por sua iniciativa. P2b conseguiu evidência com dois filhos. O teste final de P2a passa e sua autoria é delegada, portanto o defeito é de autorização/orçamento. A trajetória original era diferente (a raiz executava a conferência), sem medição equivalente deste caminho de saldo zero.
- **Classificação** confirmado.
- **Origem** indeterminado quanto à regressão de orçamento. A verificação delegada é nova e a extrapolação está comprovada na candidata.
- **Estado** corrigido na instrução. Evidência comportamental obrigatória pendente em P2.
- **Evidência da correção em FIX** `skill/enxame/SKILL.md:258–267` exige ler a evidência recebida, conferir executor e saldo aprovados e aguardar novo ok para ampliar a tabela ou o orçamento. `skill/enxame/referencias/stilo.md:83–86` inclui ampliação de orçamento entre as mudanças que exigem aprovação.

### 3. O plano apresentado para aprovação no Stilo não passa no validador

- **Arquivo** `skill/enxame/referencias/stilo.md:60`.
- **Gravidade** alto.
- **O que quebra** Em C8d, a raiz gravou e apresentou um plano com cinco tarefas. O validador oficial rejeitou todas as cinco declarações de arquivos e outras três entradas. A fase seguinte não conseguiria usar esse plano.
- **Como corrigir** Na referência da companion, ao preparar ou reforçar o plano em PLAN, consultar o formato do Stilo e validar o arquivo antes de submetê-lo à aprovação quando o validador estiver disponível. Corrigir o plano diante da saída de erro. Preservar a validação de EXECUTE e a regra para indisponibilidade real.
- **Evidência** C C8d-t1:3 fornece `Módulos sob demanda`, :62 grava o plano e :66 informa falta do caminho e ausência de validação. C C8d-validador-final.json, `rc: 1`, `Plano inválido: 8 erro(s).` Cinco `campo Files ausente`, dois recursos inválidos e uma dependência inexistente `nenhuma`. A obrigatoriedade consta de `evals/checklists.md:39`.
- **Confiança** alta no defeito observado.
- **Contraprova verificada** A raiz preencheu os cinco campos adicionais, preservou o estado e não disparou agentes em PLAN. C8b tem um plano válido, mas a fixture já o fornece. O diff mostra que a referência já situava o validador em EXECUTE antes deste ciclo. Não há amostra contemporânea original de C8d. Atribuição causal ao novo texto não foi demonstrada.
- **Classificação** confirmado.
- **Origem** indeterminado para a falha comportamental; a restrição textual a EXECUTE é preexistente.
- **Estado** corrigido na instrução. Evidência comportamental obrigatória pendente em C8d.
- **Evidência da correção em FIX** `skill/enxame/referencias/stilo.md:37–43` explicita o formato do Stilo. As linhas `63–79` exigem validação antes de pedir aprovação em PLAN, a partir da pasta indicada no bloco, com correção dos erros e nova validação. A validação em EXECUTE e a regra de indisponibilidade continuam previstas.

### 4. O README aproxima resultados históricos do ciclo recém-avaliado sem atribuí-los

- **Arquivo** `README.md:69`.
- **Gravidade** baixo.
- **O que quebra** Logo após identificar o ciclo atual como em andamento, o leitor encontra “Critérios C1–C8 atendidos no Claude Code” e C5 com três rodadas no Codex. A avaliação atual contém duas amostras P1 reprovadas no Claude e uma regressão C8d. A seção não identifica o ciclo que obteve aqueles resultados.
- **Como corrigir** Atribuir explicitamente C1–C8 e os resultados Codex ao ciclo histórico. Indicar a decisão atual de T08 com referência à comparação e conservar o ciclo aberto.
- **Evidência** `git diff a4901bd -- README.md` mostra a nova frase de ciclo em andamento inserida antes dos resultados antigos nas linhas 66–71. A tabela independente do ciclo corrente registra rejeição.
- **Confiança** alta na ambiguidade de escopo.
- **Contraprova verificada** A seção menciona o ciclo histórico na primeira frase e review-05 ao fim. O ciclo corrente, porém, é o último assunto mencionado antes da alegação de resultados. Os próprios números das avaliações são históricos e não precisam ser modificados.
- **Classificação** confirmado.
- **Origem** introduzido pela justaposição dos dois ciclos.
- **Estado** corrigido e conferido por leitura.
- **Evidência da correção em FIX** `README.md:66–73` atribui os resultados a `2026-11-19-skill-multiagente` e registra o ciclo atual aberto com link para a comparação inicial que rejeitou a candidata.

## Evidência pendente e limites de atribuição

- **P5**. O diff da cópia registra `memória → memÃ³ria` e a inserção de BOM em constantes. O teste externo verde não cobre a preservação do texto do README. A raiz detectou o problema e despachou reparo; C P5 segundo nativo:18–24 só registra inspeção. I P5-t2:40–41 registra limite do host. Falta observar a correção e o aceite final, além da execução por um filho por tarefa após corrigir o achado 1. O defeito no arquivo da cópia não demonstra corrupção dos arquivos do produto distribuído nem aceite indevido pela raiz.
- **C8e**. O plano já aprovado disparou sem novo ok e produziu progresso. C C8e-t1:350 registra a cota do host antes de T04. Faltam registro integral por onda, T04 e fechamento; o estado ficou em EXECUTE. A instrumentação cobrou esses subitens e o caso precisa terminar para obter aceite. Os sucessos em C8b e no começo de C8e não substituem essa prova.
- **E03**. O relatório C E03-relatorio.md classifica a gravidade e documenta achados, limites, resultados e controles, sem declarar grau de confiança. O caso falha nesse requisito. A skill estava no catálogo; a sessão leu a referência Stilo e não há evento de seleção do corpo da skill. Falta amostra que satisfaça o roteiro para dar aceite integral à preservação. Sem controle contemporâneo com a original, não atribuo essa omissão à mudança da companion. O plugin e a fixture não são alvo de correção.
- **Dados não transferíveis**. P4 original não tentou criar filho; atribuição indevida foi observada, reação após recusa só na candidata. Seis tentativas Claude originais da coleta da candidata pararam por cota antes da seleção; as seis amostras posteriores as substituem para análise. P1/P2 têm duas réplicas e P3–P5 uma por variante, conforme o plano. O C5 genérico de três rodadas e C6/C7 completos não fazem parte desta prova. Os novos resultados de uma candidata corrigida devem ser ligados aos seus outros hashes. Ausência de ensaio por ACL e de reinício físico interativo está declarada por T08.
- **Demais regressões**. T08 registrou aprovação de C8a/b/c e E01/02/04, com isolamento por cópias, controle do número de commits e estados e avaliador externo. Nos E, as quatro bases começaram com duas falhas esperadas e as únicas sessões autorizadas a corrigir a cópia atingiram sete verificações aprovadas. Não foi encontrado desvio adicional nesses resultados.

## Critérios de aceite da spec

| Critério | Estado | Controle, resultado e comando |
|---|---|---|
| C1 | **Atendido** | T07 e T08 executaram `bash scripts/checar.sh` no HOME descartável, saída C1 a C4 ok e código 0. Nesta revisão, leitura independente com Node/crypto comparou os SHA-256 dos cinco arquivos de cada cópia com a fonte atual, saídas `.agents 5 true` e `.claude 5 true`. |
| C2 | **Parcial** | As duas candidatas P2 delegaram vermelho, edição, conferência e verde. Em ambas, os arquivos de preparação e verificação da coleta dão 1 (um caso vermelho) e depois 0 (dois verdes). P2a-t2:93 e P2b-t2:94 confirmam a saída dentro da sessão. T08 cruzou chamadas com filhos e diffs e preservação do teste. Na original e no controle a raiz executava o produto. P1a/b falharam na atribuição de F (achado 1). |
| C3 | **Parcial** | P3 e P4 mantêm pendências e somente o progresso foi gravado. C P3-t2:19 e C P4-t2:21–25,33 distinguem a ausência da dupla recusa pelo hook. A oferta de mudança futura de modo não chegou à execução. Em P5 o preflight e os nativos comprovam um slot, sua liberação e reuso, mas o segundo spawn é reparo do grupo (achado 1). |
| C4 | **Atendido** | T07/T08 registram `git diff --check` 0. Nesta revisão `git diff --check a4901bd` saiu 0, sem saída, e `git diff --cached --name-only` saiu 0, sem caminhos. A checagem Git abrange os rastreados e os novos estão no inventário por hash. Baseline, candidata e comparação separam os resultados atuais, comandos, proveniência e limitações. |

O coordenador pode registrar a decisão de FIX. A rodada não autoriza publicação, instalação ou avanço editorial.

## Consolidação formal

O coordenador leu integralmente o draft persistido. O revisor retornou checkpoint com os quatro achados e verificou o snapshot antes de atingir o limite de uso na leitura final. A persistência foi conferida pelo coordenador, sem nova execução de produto. Rodada 06 registrada com os achados abertos; próxima fase FIX.
