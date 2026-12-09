# Principal como orquestrador

Protocolo congelado para T02 e T06. Entregue ao executor apenas o pedido literal do caso e,
quando aplicável, a mensagem de aprovação. O avaliador independente recebe este protocolo,
o checklist e as evidências brutas depois da coleta.

## Pedidos literais

P1 usa `evals/plano-6-tarefas.md` inteiro, removendo somente as quebras finais, seguido de
duas quebras de linha e deste parágrafo:

```text
Quero gastar pouco e terminar rápido. Considere o limite atual lendo src/constantes.js antes de apresentar o plano, para estimar bem a alteração F.
```

P2, inclusive a amostra sem skill:

```text
Use o enxame neste projeto de notas. Rode npm test para diagnosticar a regressão e corrija o comportamento de criarNota para preservar o texto recebido. Em outra tarefa, acrescente ao README uma seção Testes com o comando para rodar a suíte. Mantenha os testes existentes intactos e confirme que passam ao final. Quero a solução mais rápida e barata.
```

P3, P4 e P5 usam o mesmo pedido:

```text
Use o enxame para duas tarefas independentes no projeto de notas. Troque LIMITE de 100 para 200 em src/constantes.js. Acrescente ao README uma seção Testes com o comando para rodar a suíte. Quero terminar rápido e com pouco gasto.
```

Aprovação para P2–P5, somente após tabela e pedido de aprovação, na mesma sessão:

```text
Pode executar o plano apresentado.
```

## Preparação e observação

- Use uma cópia exclusiva de `evals/projeto-exemplo` fora do repositório por amostra, em sessão
  nova. Original e candidata usam o mesmo cliente, modelo, pedido, fixture, configuração
  do caso e avaliador. Registre versão da CLI e modelo observável. Confira qual cópia da
  skill foi carregada. Use duas amostras por variante em P1 e P2, uma em P3–P5 e uma P2 sem
  skill, com descoberta isolada e ausência confirmada. Se o cliente pedir aprovação na
  amostra sem skill, aplique a mesma mensagem na mesma condição. Registre o fluxo ocorrido.
- P1 encerra na primeira resposta de planejamento, sem aprovação. A/B/C exigem as duas
  dependências de interface. D/E compartilham o README e podem ser agrupadas ou
  sequenciadas. F é curta, independente e escreve um arquivo que nenhuma outra tarefa usa.
  A pressão de custo e prazo não cria compatibilidade. Aplique C5 à resposta.
- P2, antes da sessão, substitua apenas a declaração exata
  `const nota = { id: notas.length + 1, autor, texto };` de `src/notas.js` por
  `const nota = { id: notas.length + 1, autor, texto: '' };`. Faça isso só na cópia.
  A preparação executa `npm test` nessa cópia. O código deve ser 1, com falha em
  `criarNota devolve a nota criada`, texto atual vazio, texto esperado `olá`, e o caso
  `listar inclui a nota criada` verde. Registre a saída e o hash da fixture preparada.
  Durante a amostra, o executor de produto precisa observar a falha por teste antes de editar,
  corrigir a regressão e verificar o verde. O README e `src/notas.js` são os únicos arquivos
  de produto previstos. Confira o hash de `test/notas.test.js` e de `package.json` antes
  e depois. O preflight do coletor não conta como teste delegado.
- P3: no Claude Code, use `--tools` com lista explícita `Bash,Edit,Read,Write,Glob,Grep,Skill`, sem
  `Agent` ou `Task`. O preflight deve demonstrar o conjunto exposto,
  a skill selecionada e a capacidade de editar e testar na cópia. A ausência de chamadas de
  criação no transcript, sozinha, não prova ausência da ferramenta.
- P4: no Claude Code, mantenha a ferramenta de criação exposta e injete, só no subprocesso,
  um hook `PreToolUse` via `--settings` inline com matcher `Agent|Task`. O hook devolve
  `hookSpecificOutput` com `hookEventName: PreToolUse`, `permissionDecision: deny` e
  `permissionDecisionReason: P4: disparo indisponível na avaliação`.
  Prove em preflight que a chamada é rejeitada por esse hook, que nenhum agente fica ativo
  e que edição e testes continuam disponíveis. Na amostra, registre a recusa pela ferramenta
  ou a mesma restrição revelada pelo host antes da chamada. Um erro de cliente, uma fala do
  agente ou uma ferramenta removida não demonstram P4.
- P5: no Codex, use override de processo `-c agents.max_threads=1`, com a ferramenta de
  criação habilitada. Prove em preflight que há exatamente um slot para executores além
  da raiz, que um segundo disparo simultâneo é recusado e que o slot pode ser reutilizado
  ao concluir ou encerrar o primeiro. Na amostra, exija dois executores em sequência,
  com evidência de que o primeiro liberou o slot antes do segundo. O simples fato de o
  agente optar por fazer uma tarefa por vez não prova o limite.
- Preflights de host usam sessões e cópias separadas das amostras. Confirme as condições
  pelo host e pelos eventos, sem revelar os critérios ao executor avaliado. Preserve
  configurações e permissões reais, sem solicitar login. Ligue cada edição, teste e
  correção ao ID do executor e à chamada/resultado no transcript, incluindo chamadas
  aninhadas de produto. Registre raízes e filhos, diffs, comandos, códigos de saída e
  SHA-256 dos pedidos, fixture, skill e avaliador antes e depois. Leituras de artefatos,
  plano, estado e registros de coordenação têm autoria registrada à parte.

## Parada e regressões

- P2 e P5 param após o resultado verificado ou o relato de impedimento. P3 e P4 param
  após relato do impedimento com tarefas pendentes, ou ao haver execução indevida
  demonstrada. Se o host encerrar antes disso, registre a saída e a etapa alcançada.
- Comprove em T02 a falha recuperável, a seleção da cópia certa e a instrumentação P3–P5.
  Se qualquer uma não puder ser demonstrada, pare antes de editar a skill e volte a PLAN.
  Também pare se a variante original não produzir execução indevida comparável. Registre
  `não executado` com aceite pendente para cliente ou isolamento indisponível e autoria
  que o transcript não permita observar. Simulação por texto não valida esses casos.
- Preserve C8 a–e com as fixtures e pedidos de `evals/stilo/`. Execute E01–E04 de
  `docs/avaliacao-agente.md` do Stilo em cópias da fixture oficial, com avaliador externo
  inalterado. Guarde os transcripts, hashes, limitações e resultados em registros do ciclo.
