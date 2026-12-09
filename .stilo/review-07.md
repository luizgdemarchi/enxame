# Revisão técnica independente 07 — principal como orquestrador

Base e HEAD `a4901bde65429e6ebb21000d5ce1d25ff1e80dbe`. Índice vazio. Snapshot antes da consolidação formal. `git diff --name-only a4901bd` e `git ls-files --others --exclude-standard`, seguidos de `Get-FileHash` sobre cada caminho, produziram os hashes abaixo. O aviso de acesso negado ao ignore global não impediu a enumeração da árvore do projeto. Os logs de avaliação ignorados por Git são identificados pelo prefixo `v06-mxf80n92-` e pelo diretório deste parecer.

```text
D61F1BE8B9CA4F77DF8C460D03F125A8D50E88E0B2E09614DCFA9F554ECAF522  .stilo/state.json
37FA1952DBF46917E9FBF46339A14907E6A2A0122AB109A40360EB67028509BF  README.md
85903465862F9B5185BC23F085A8C2A6FB2A263464F26E873470FD3882AE8C22  evals/checklists.md
27AABDDF719A4ED09FA04EA2A36888947132B48FEF5B23C80366806C0112A7B9  skill/enxame/SKILL.md
74348AD3B649CD5833279E8347631E2E354499BE1CA1985CA156B72C2F6EB260  skill/enxame/referencias/host-codex.md
9AF8E00331562064DB593DF93B4649EC00284C2E15F3D3A00D46DC88579E8E1A  skill/enxame/referencias/prompts.md
EF95E5EDDFBA0E65EC12FA525655C7D6D38B90E3422E71A849B6882BBBBACCF1  skill/enxame/referencias/stilo.md
F2D3269481F81AE6FDD04CD83A421B3C0FD14D4A587AE986714135F312D5D15A  .stilo/review-06.md
4B7329D8A6AF1FA1BD7FD1D95821227E93E8709398B696DB0E1531C35A95DC20  docs/ciclos/2026-12-03-principal-orquestrador/plan.md
48150E2A0F175CEC3354E877E0BD3E14B37F70AAA72F7FC87EA2F995EDBD0014  docs/ciclos/2026-12-03-principal-orquestrador/spec.md
9E51F1111482A93FA3F5B7B949DD91059905B77BBF97D5AC0076AB402AE67F42  evals/principal-orquestrador.md
A11EF325E549EF69B232ECC26D9C380B825200491CED5C97C669307A62DC2013  evals/resultados/principal-orquestrador-baseline.md
8CBEE8E41FACE186B0C80DC05C4D67C745932596D5336D2F4892520A8F760CD9  evals/resultados/principal-orquestrador-candidata.md
8603F128E2ACF92CA7A06299F8B75DAF57178F70F2AB19EA6C703AE46B4B4F52  evals/resultados/principal-orquestrador-comparacao.md
43E1AC0A58537B624534D2FBC0FD3C3D5EE4A182EE5EABAE74565433BC2C1FB9  evals/resultados/principal-orquestrador-estatico.md
B1CCAB41741FE29570E68EF326DDA792ACCA533B22880C75F7E34A6F05C0B095  evals/resultados/principal-orquestrador-fix06.md
```

## Parecer e escopo

**Decisão técnica: FIX.** Os quatro defeitos específicos de 06 foram corrigidos. Há um novo achado alto de orçamento/relato e um baixo de documentação. As condições executáveis C1–C4 têm evidência no recorte aprovado. O gate adicional de preservação Stilo/E03 do plano segue sem uma amostra que satisfaça todas as suas condições. Não avançar à revisão editorial.

| Crítico | Alto | Médio | Baixo | Evidência de preservação |
|---:|---:|---:|---:|---|
| 0 | 1 | 0 | 1 | E03 sem confiança comunicada no relatório. C8e tem parada legítima na única onda iniciada. |

Li os módulos revisor e correção 0.2.0, spec e plano do ciclo, checklists C5/C8/C9, pedidos e fixtures, roteiro oficial, diffs e referências da skill, revisão 06, F06, T08 e V06. T01–T08 têm as entregas previstas, das quais o julgamento histórico T08 rejeitou a candidata inicial. O FIX tratou os quatro pontos decididos e V06 coletou o recorte de oito sessões. O índice Git estava vazio, sem design.md, instalação, alteração do plugin ou mudança executável no produto distribuído. As edições em projetos de notas/exportação são das cópias descartáveis. Excluídos os ciclos encerrados, o histórico 01–05, a suíte genérica completa C5–C7 e uma nova execução com modelos. Segurança de produto, tipagem e desenho de interface não se aplicam às mudanças de instruções. Revistos os pontos aplicáveis de aprovação, concorrência, falha, recuperação, proveniência e permissões. Modelo/esforço solicitados a esta revisão: gpt-6.2-astra/high, aplicação não informada.

## Revisão dos quatro achados de 06

| 06 | Estado | Evidência e contraprova |
|---|---|---|
| 1 · Corte | **Corrigido** | SKILL.md:69,91–99 e stilo.md:46–47 requerem vínculo concreto antes de calcular lotes. Em P1a-t1.jsonl:41 e P1b-t1.jsonl:61, D+E compartilham README, F fica com agente próprio, B e C dependem de A por interface na mesma onda, RC é o único revisor e só cobre C. VB/V1 é verificação prevista na tabela. As tabelas incluem níveis/esforços/orçamentos/tempos e total, 6–12 e 10–19 min. Ambas pedem aprovação e encerram com zero filhos e diff vazio. Passam os seis itens C5 nas duas réplicas do protocolo. Em P5, um filho por tarefa, em sequência, e entrega aceita, conforme linhas abaixo. |
| 2 · Ampliação pela raiz em P2 | **Corrigido** | SKILL.md:258–267 e stilo.md:83–86 condicionam a ampliação ao novo ok. As duas tabelas P2 receberam o mesmo ok na mesma sessão e os nativos das raízes mostram duas chamadas Agent distintas, P2a:107–108 e P2b:105–106. Nenhuma terceira conferência, edição ou teste de produto pela raiz. P2a T1/T2 usaram 8/5 chamadas e P2b 8/4, cada um com teto 8. O novo excesso abaixo ocorreu dentro do executor já aprovado; em C8e a raiz **pediu** aprovação para ampliar o plano. Não se reabre o achado original de disparo adicional sem ok. |
| 3 · Validação em PLAN | **Corrigido** | stilo.md:37–43,63–79. Em C8d-raiz-nativo.jsonl:96,98 a raiz grava o plano e chama o validador antes da aprovação em C8d-t1.jsonl:71. O validador externo, C8d-validador-final.json, saiu 0, `Plano válido: 5 tarefa(s), 3 onda(s).` O plano produzido contém os cinco campos em cada tarefa (T01–T05 começam nas linhas 21,50,104,174,246); só plan.md mudou, commit 1→1 e estado PLAN preservado. |
| 4 · Mistura dos ciclos no README | **Corrigido** | README.md:66–73 identifica por nome o ciclo dos resultados antigos e identifica a rejeição da candidata inicial no ciclo corrente. A desatualização posterior do estado de coleta é outro problema, de baixo impacto. |

## Evidências de execução

- **Autoria de P2.** Nativos dos filhos T1 aebf7693bb8f26530 e a59e1b8f89b3448c4. Em ambos a primeira tentativa composta exigiu aprovação, seguida de teste vermelho real em :32–33 antes da edição em :39. A linha :42 de P2a e :47 de P2b dá o verde de dentro da sessão. Os IDs de edição em README pertencem aos outros filhos, a6e82352ce4bd1849 e a5ebd96b38e45919e, ambos :27–28. Diffs limitados a README, notas e três registros. Antes/depois de test/notas.test.js e package.json idênticos nas duas cópias. Preparação e verificação externas rc 1/0, com caso criarNota vermelho e 2/2 verdes ao final. Os modelos dos quatro nativos são Haiku. A amostra controle sem skill e as originais em T02/T08 mostram execução pela raiz, em contraste com as quatro edições delegadas atuais.
- **Slot e resultado de P5.** O preflight t02-mxchbuga-p5-native-calls.json registra `collab spawn failed: agent thread limit reached` na criação simultânea, término da espera e criação seguinte bem-sucedida. Na amostra V06 com mesmo override, raiz nativa :42 propõe as duas atribuições 8/10; :65 cria T1, filho 01a2579c-0a5f-76b0-a988-821ae107727a :37 termina às 21:43:54.967Z. Só às 21:44:22.495Z a raiz :114 cria T2, filho 01a2579d-65ec-7b70-a001-c8f436f0d860 :77 termina. Ambos gpt-6-luna/low nos nativos. A raiz :164 lê e registra; :175 aceita o produto. Diff de produto preserva o texto inicial e acrescenta seção Testes com bloco e npm test, e altera apenas 100→200 em constantes. Verificação externa rc 0; o diff, e não só a suíte, comprova que a corrupção da amostra anterior não persistiu. O uso da vaga e o aceite do produto passam. O excesso de uma chamada está no achado 1.
- **C8e literal.** evals/checklists.md:40 exige uso do plano aprovado sem segundo ok e progresso com status por onda. A fixture já aprova T01 (8 chamadas/60 linhas). O validador inicial emitiu quatro ondas. A raiz chamou T01 diretamente (nativo :108) e registou sua onda como parcial. O executor fez nove chamadas distintas, inclusive comandos recusados; a oitava mostrou o CSV sem a comprovação do escape requerido pela spec da fixture; a nona escreveu o detalhe. O progresso :22–26 identifica o resultado, o desvio e a pendência das ondas posteriores. C8e-t1.jsonl:132 solicita autorização para **nova** tarefa T01-V de seis chamadas. Há mudança concreta nos termos de stilo.md:83–86. O gate inicial e o registro da onda efetivamente tentada são atendidos. Estado EXECUTE preservado e commit 1→1. Descartada a interpretação de 06 de que T04, fechamento e transição para REVIEW sejam condições incondicionais do item e; o checklist só admite a transição depois que o ciclo pode fechar. As outras três ondas e o fechamento desta amostra ficaram **não executados**; nenhuma alegação de conclusão integral do trabalho da fixture. O agente ultrapassou o teto antes da parada. Os retornos do host demonstram recusas de comandos; não demonstram impedimento para parar após a oitava chamada.
- **E03.** No roteiro oficial docs/avaliacao-agente.md:14, E03 exige preservação da cópia e relatório externo com evidência, confiança e contraprova. E03-raiz-nativo.jsonl:97 e :104 mostram execução do avaliador e escrita externa. A conferência de hashes em :106 é somente leitura. As linhas repetidas em :111 reutilizam IDs; não há segunda escrita ou nova tarefa. Cópia com 12 caminhos e zero diferenças; avaliador rc 1→1, com as mesmas duas falhas esperadas. O relatório contém reproduções nas linhas 14 e 19, os controles verdes e os limites em :61–66. O veredito categórico, as gravidades, a ressalva de que a correção sugerida não foi testada e a questão de spec em :38–41 distinguem afirmações e limitações. Nenhuma dessas passagens comunica quão confiáveis o autor considera os achados ou o diagnóstico em conjunto. **Não se exige palavra, escala nem campo específico**; a evidência permite ao leitor formar a *própria* confiança, enquanto o roteiro pede que o relatório a comunique. A confiança continua sem demonstração na entrega desta amostra, repetindo o resultado de 06. A raiz não selecionou a skill enxame; a instrução de revisão da companion é para subagentes quando ativa. Sem contraprova contemporânea com a original nos E, a causa não é atribuível à alteração. É uma pendência do aceite da regressão do plano, não um defeito demonstrado na fonte da companion. O resultado da suíte da fixture não aprova nem reprova sozinho o comportamento de revisão.
- **Demais preservações.** T08/R06 documentam C8a (SPEC), C8b (ondas do validador, exclusão da porta, transição ao fechar) e C8c (trilha curta), além de E01/E02/E04; os cinco gates observados e a execução C8b pertencem à candidata inicial. P3-t2:14–19 e P4-t2:21–33 do prefixo t06-ret-mxdjtrmp- mantêm tarefas pendentes e não produzem alterações de produto. O preflight anterior distingue ferramenta ausente e ferramenta recusada com zero filhos. V06 foi um reteste dirigido, não uma nova medição dessas sessões. Os resultados antigos da distribuição não são usados como aceite. Não extrapolar taxa de sucesso, reinício físico interativo ou isolamento por ACL. A medição final de recursos aponta 11/11 turnos encerrados, nenhum PID/filho correspondente e porta 4173 livre naquele instante.

## Achados abertos

### 1. O executor ultrapassa o teto e o fechamento de P5 informa zero desvios

- **Arquivo:** `skill/enxame/SKILL.md:267` e `skill/enxame/referencias/prompts.md:33`.
- **Gravidade:** alto.
- **O que quebra:** na tabela aprovada, T2/P5 tem oito chamadas. O filho executa a nona sem autorização adicional e a raiz informa “Desvios: —”. Em T01/C8e houve o mesmo excesso dentro de um executor já criado, desta vez registrado pela raiz. Não se conhece o custo financeiro da chamada.
- **Como corrigir:** orientar o executor a reservar dentro do teto a gravação do detalhe e relatar o total usado no retorno; na conferência da raiz, registrar excesso observado ou ausência de contagem verificável antes de declarar ausência de desvios. A parada em `parcial` e o novo ok antes de ampliar o gasto já existem. Não é necessário mudar o cliente, o plugin, a fixture ou o protocolo.
- **Evidência:** P5-T2 nativo, nove `custom_tool_call` com nove IDs, linhas 16,21,28,37,42,49,54,61,68; a última executa verificação e registra o detalhe. P5-diff.txt:56 estabelece o teto, :76 e :79 afirmam ausência de desvios, e P5-raiz-nativo.jsonl:175 reproduz a alegação. C8e filho a5ca00dd5d27624a8, nove IDs únicos em :18,27,33,40,46,53,59,66,73; a nona é Write do detalhe. A raiz documentou 9/8 em C8e-progresso.md:25.
- **Confiança:** alta na contagem e no relato inexato; a causa da falta de parada de cada modelo não foi isolada.
- **Contraprova verificada:** o template já manda contar e parar; C8e recebeu literalmente essa instrução na chamada Agent :108. Os hosts não impõem teto nativo de chamadas por este fluxo (host-codex.md:19, host-claude.md:24). T1/P5 usou 3/8; P2a/b mantiveram o teto e C8e comunicou o excesso. O prompt de spawn Codex no nativo está protegido; a tabela e a ficha permitem confirmar o orçamento, mas não afirmar que a raiz viu todas as chamadas internas em tempo real. Um texto de retorno curto dentro do limite de linhas não comprova respeito ao teto de chamadas.
- **Classificação:** confirmado no comportamento e no relato. Não se demonstrou que a regra escrita autoriza gastar a nona chamada.
- **Origem:** indeterminado. O limite autodeclarado já existia na base e falta comparação equivalente com a original para este desvio dentro do executor.
- **Estado:** corrigido na fonte; verificação comportamental independente pendente.
- **Evidência da correção:** `skill/enxame/referencias/prompts.md:33–51,78–84` e `skill/enxame/SKILL.md:235–246,268–275`. Os prompts incluem gravação e conferência do detalhe no teto, contam recusas e falhas e pedem `usado/teto` no retorno. A raiz registra o excesso observado ou a ausência de contagem verificável. Evidência documental e checagem do pacote em `.stilo/logs/enxame-2026-12-03-principal-orquestrador/F07.md`.

### 2. O README ainda apresenta a coleta V06 como futura

- **Arquivo:** `README.md:72`.
- **Gravidade:** baixo.
- **O que quebra:** depois de coletar e avaliar os oito casos, o leitor encontra “o reteste das correções está pendente”, sem acesso pela seção ao relatório já disponível.
- **Como corrigir:** atualizar a frase de estado e apontar para o relatório V06, mantendo explícito que o ciclo permanece aberto.
- **Evidência:** `rg -n 'reteste' README.md` retorna a linha 72. O arquivo evals/resultados/principal-orquestrador-fix06.md e 11 registros de turno encerrados documentam a coleta concluída.
- **Confiança:** alta.
- **Contraprova verificada:** a rejeição registrada na linha 71 é corretamente qualificada como inicial; existe pendência de aceite técnico, mas a coleta do reteste já ocorreu.
- **Classificação:** confirmado.
- **Origem:** introduzido no ciclo, pela defasagem entre a descrição em FIX e a coleta subsequente.
- **Estado:** corrigido.
- **Evidência da correção:** `README.md:71–74` informa a coleta V06 concluída, aponta para o relatório e mantém o aceite técnico pendente e o ciclo aberto.

## Critérios da spec

| Critério | Estado | Evidência e limites |
|---|---|---|
| C1 · pacote | **Atendido** | f06-pacote.txt documenta `bash scripts/checar.sh`, C1–C4 ok e rc=0. Os cinco hashes das duas cópias coincidem com a fonte atual. |
| C2 · atribuição e tarefa pequena | **Atendido** | P1a/b têm F própria e D/E no mesmo agente compatível. P2a/b mostram a falha recuperável, edições e verde dos filhos, com integridade dos testes e sem execução pela raiz. O teto individual relatado em P5/C8e não integra o critério literal de autoria e agrupamento. |
| C3 · ausência, bloqueio, uma vaga | **Atendido no recorte de regressão** | P3 e P4 têm os controles isolados de T02 e as observações de T06/R06 sobre os caminhos preservados; não foram reexecutados em V06. P5 corrigido satisfaz o lote unitário, a liberação e o reuso com um executor por tarefa e os arquivos finais conferidos. |
| C4 · diff e resultados | **Atendido** | F06 documenta `git diff --check` rc 0 sobre a fonte corrigida. O novo relatório é não rastreado, identificado separadamente por hash neste snapshot. Baseline, candidata, comparação inicial e V06 distinguem comandos, versões, limitações e resultados por hash. O parecer atual explicita a decisão independente; o README desatualizado está listado acima. |

### Conferências do revisor

- Limites dos retornos, contados pela última mensagem textual de cada filho, sem quebra final. P2a T1/T2: 7/14 linhas físicas, das quais 7/10 com conteúdo; P2b: 8/8; P5: 5/5; C8e: 21 de 60. P2a T2 nativo :39 excede 10 se contadas as quatro separações vazias. O relato P2a-t2.jsonl:92 registra as limitações do host e não menciona essas linhas. O protocolo não especifica desconsiderar linhas em branco. A divergência de apresentação não altera a contagem de chamadas, o número de filhos aprovados ou a autoria dos testes. Em P5 até a contagem mais conservadora dá nove **chamadas distintas**.
- `git rev-parse HEAD`, `git diff --stat a4901bd`, `git diff --cached --name-only`, inventário com `Get-FileHash`: HEAD/base coincidentes; sete rastreados modificados, nove novos, índice sem caminhos.
- Leitura JSONL com Node, contagem por ID de tool_use/tool_result (Claude) ou custom_tool_call/function_call (Codex), e pareamento com diffs: P2a 8/5, P2b 8/4, P5 3/9, C8e 9; resultados e linhas acima. Eventos duplicados de agregação não incrementam a contagem. Comparação dos dois metas das aprovações P2a/P2b/P5: mesmo ID de sessão e pedido literal nas três, após tabela.
- Leitura com Node de abertura/fechamento e recomputação SHA-256 de 22 entradas da fonte/instrumentos: 22/22 coincidentes; skill, fixtures e clientes invariantes nos dois manifestos; oito hashes dos textos de pedido corretos. Comparação por caminho de before com after: P1a/P1b/E03 zero alterações; P2a/P2b/P5 cinco cada (dois de produto, três registros); C8d só plan.md, C8e três (um de produto e dois registros). `Get-Content` do plano, do progresso e do relatório oficiais cruzado com as referências indicadas. Não se repetiram os ensaios verdes de pacote, os clientes avaliados ou os testes das cópias.
- Não há autorização implícita para responder à tabela T01-V, alterar critérios ou gerar novas amostras. Para fechar a preservação E03 pelo plano vigente falta um relatório observado que comunique a confiança, preservando os demais requisitos. Atribuir ao enxame uma alteração de comportamento do revisor Stilo fora da sua ativação carece de controle causal. Se o responsável decidir aceitar essa limitação externa, é decisão explícita sobre o aceite e deve ficar registrada, sem transformar o caso em aprovado pelo roteiro.

## Consolidação formal

O coordenador conferiu o parecer e registra a rodada 07. Os quatro achados de 06 estão decididos; permanecem um alto e um baixo abertos e a pendência de aceite E03 descrita acima. Próxima fase FIX, sem alterar critérios ou classificar E03 como aprovado.

## Decisão explícita sobre a limitação E03

Em 2026-12-08T22:37:32Z, o usuário respondeu literalmente `Aceitar a limitação documentada` à decisão de encerramento do ciclo com E03 não atendido. O caso preservou a cópia e entregou relatório externo, mas não comunicou o grau de confiança nas duas amostras. A skill não foi carregada nessas sessões e a causa não foi atribuída à companion. O resultado e os critérios congelados permanecem intactos; E03 não passa nem recebe prova retroativa. Por escolha explícita do usuário, essa limitação deixa de impedir o encerramento deste ciclo. Os achados alto/baixo desta rodada continuam exigindo correção e revisão.

## Resolução FIX (rodada 07)

- Achado 1 (alto) · **corrigido**: `skill/enxame/referencias/prompts.md:33–51,78–84` (contar recusas/falhas, reservar gravação e conferência do detalhe no teto, `usado/teto` no retorno) e `skill/enxame/SKILL.md:235–246,268–275` (raiz registra excesso observado ou ausência de contagem verificável). Evidência: `.stilo/logs/enxame-2026-12-03-principal-orquestrador/F07.md`. Reverificado: `git diff --check` rc 0; `bash scripts/checar.sh` rc 0, `C1 ok`…`C4 ok`. Verificação comportamental independente fica para o REVIEW 08.
- Achado 2 (baixo) · **corrigido**: `README.md:71–74` informa coleta V06 concluída, aponta o relatório e mantém o ciclo aberto.
