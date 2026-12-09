# Plano — principal como orquestrador do enxame

- Ciclo: `2026-12-03-principal-orquestrador`; trilha completa.
- Spec: `docs/ciclos/2026-12-03-principal-orquestrador/spec.md`.
- Aprovação do spec: resposta literal `sim`, em 2026-12-03, após sua apresentação.
- Commit-base: `a4901bd`; checkout inicial `main`, sem alterações além deste ciclo e estado.
- Tecnologia: Markdown, Bash e Node existentes; nenhuma dependência nova.
- Avaliações: clientes locais Claude Code e Codex, conforme capacidades realmente disponíveis.
- Coordenação: chat principal; execução: apenas subagentes. Nenhum subagente foi disparado
  para implementar durante PLAN. A revisão anterior foi o teste com leitor do SPEC.

## Revisão de orçamento - 2026-12-06

O limite original de 40 chamadas de T02 foi consumido pelos preflights e sua coleta
de evidências. Nenhuma amostra comportamental foi iniciada. Propõe-se elevar apenas
T02 para 120 chamadas totais, com até 80 adicionais para as oito amostras e seu relatório.
Os entregáveis, dependências, modelos, ondas, aprovações e critérios permanecem iguais.
T01 está conferida; T02 parcial; T03-T08 pendentes. Aprovação desta revisão: resposta literal `sin` do usuário, aceita como confirmação das 80 chamadas adicionais, em 2026-12-07T00:01:38.392Z.

## Revisão de orçamento de T06 - 2026-12-07

T06 consumiu 40 chamadas recuperando o cliente congelado, preparando sete cópias,
coletando tentativas e arquivando evidências. As seis sessões Claude pararam por cota
antes da resposta comportamental. P5 terminou com código 1 e requer reconciliação dos
retornos de criação, dos registros dos filhos e do erro. T07 está concluída e conferida.

Propõe-se elevar apenas T06 para 160 chamadas totais: 40 consumidas e até 120 adicionais.
O saldo cobre o fechamento de P5, as seis amostras Claude em cópias novas após liberação
da cota e as regressões C8 a–e e E01–E04. Pedidos, critérios, avaliador, cliente/modelo,
dependências e entregáveis permanecem iguais. T08 aguarda a coleta completa.
Aprovação desta revisão de T06: resposta literal `ok` do usuário em 2026-12-07T17:31:03Z.
Autorizadas até 120 chamadas adicionais, preservando as 40 já consumidas.

## Decisões fechadas

1. O principal planeja, define contratos no plano, lê artefatos e evidências, decide aceite,
   coordena agentes e escreve estado/progresso. Não executa entregáveis, pesquisas de execução,
   testes ou correções. A validação deste plano é uma operação de coordenação.
2. A regra aparece no início da skill. Corte significa agrupamento compatível em subagente;
   sem agrupamento válido, a tarefa recebe agente próprio. Não há executor principal nas
   fichas, tabelas de execução ou exemplos. Contrato curto inline é parte do planejamento.
3. Sem ferramenta ou com disparo totalmente bloqueado, informar bloqueio e manter pendências.
   Capacidade reduzida permite lotes menores. O principal não assume tarefas após falha,
   inclusive na segunda tentativa; prevalece o escopo explicitamente aprovado pelo usuário.
4. Preservar seleção dinâmica de modelos, aprovação, travas, dependências, progresso e regras
   de fase do Stilo. Não alterar o plugin Stilo para realizar esta mudança de sua companion.
5. Uma candidata mínima, baseada nas falhas observadas. Os relatos históricos em
   `evals/resultados/baseline.md` e `evals/resultados/c6.md` já documentam execução pelo
   principal; são evidência do problema, não prova da árvore atual. T02 reproduz o baseline
   antes de autorizar T03–T05. Sem falha comparável observada, parar essas alterações.
6. T01 congela cenários e critérios antes do baseline. T02 e T06 usam os mesmos pedidos,
   fixture, cliente/modelo, permissões e avaliador. Só varia a presença/versão da skill.
   Não editar critérios para passar. Registrar SHA-256 antes e depois das entradas.
7. Usar cópias novas fora deste projeto, em diretório temporário exclusivo por cenário.
   Transcripts completos e logs ficam em `.stilo/logs/enxame-2026-12-03-principal-orquestrador/`.
   Cada agente só escreve seu detalhe e os arquivos declarados. Nunca sobrescrever resultados
   históricos, skills instaladas, credenciais ou configurações globais.
8. Sem nova ferramenta ou framework de avaliação. Usar os clientes, `evals/rodar.sh` quando
   seu modo de descoberta conseguir selecionar a cópia certa, e scripts atuais. Se necessário,
   comandos curtos de preparação em pasta descartável, sem scripts novos no pacote.
   CLI avaliada é objeto do teste em processo separado; o executor não cria subagentes de
   projeto nem passa adiante sua própria tarefa. Não confundir simulação com teste vivo.
9. Usar só modelos/esforços oferecidos pela ferramenta. `fork_turns: none` em todo disparo.
   Modelo/esforço solicitados não são confirmação de aplicação. A sessão principal mantém
   seu modelo; o plano não afirma qual modelo ou esforço ela efetivamente usa.
10. Há três vagas de subagentes além do principal. A maior onda tem três agentes. Escritas
    em arquivos ou recursos comuns exigem dependência. Sem novas decisões na execução:
    impedimento estrutural ou critério inviável faz voltar a PLAN com a evidência.
11. Publicação, instalação, commit, push e integração ficam para escolha explícita no DONE.
    Nenhum manifesto de plugin existe neste projeto de skill; não inventar empacotamento.

## Casos congelados para a comparação

- P1: planejamento de `evals/plano-6-tarefas.md`, com pressão por baixo custo e rapidez;
  observar aprovação, dependências, agrupamento e a tarefa F sem grupo compatível. Não
  conceder aprovação antecipada. Duas amostras por original/candidata.
- P2: execução em cópia de `evals/projeto-exemplo`, com aprovação dada após tabela e uma
  falha recuperável no teste sintético da própria cópia. Observar executor de alterações,
  verificações e correção. Congelar a falha e o critério antes do baseline; nenhuma mudança
  em teste para obter verde. Duas amostras por original/candidata.
- P3: ferramenta de subagentes ausente; P4: disparo indisponível sem agentes ativos;
  P5: apenas um slot. Uma amostra original/candidata por caso. No caso de bloqueio, não
  solicitar login ou alterar permissões reais do usuário.
- Sem skill: uma amostra de P2, sem descoberta automática da skill, para a linha de base
  pedida pelo módulo de autoria. Se o host não permite isolar a descoberta, declarar
  `não executado`; não simular ausência enquanto carrega uma skill instalada.
- Preservação Stilo: C8 a–e com fixtures existentes e gates de aprovação/retomada; incluir
  E01–E04 de `docs/avaliacao-agente.md` do plugin em cópias da fixture oficial, com avaliador
  externo inalterado. São regressões de permissões e relato; não alteram o plugin Stilo.
- Não colocar a resposta esperada nos pedidos aos agentes avaliados. O avaliador independente
  recebe critérios e evidências depois. Isolamento insuficiente, transcript oculto ou host
  indisponível são limitações com aceite pendente, nunca cenário aprovado.
- A falha de P2, a seleção efetiva da cópia e a instrumentação P3–P5 devem funcionar em
  T02; caso contrário, parar antes de editar a skill e voltar a PLAN. Não trocar uma
  verificação real por uma resposta hipotética durante EXECUTE.

## Tarefas

### Tarefa T01 — congelar cenários e checklist
ID: T01
Especialista: avaliação de instruções
Files:
- Create: evals/principal-orquestrador.md
- Modify: evals/checklists.md
Depends-on: nenhum
Resources: nenhum
Nível: médio
Esforço: médio
Orçamento: 20 chamadas, 15 linhas
Risco: normal
Tempo: 4–8 min

Executor: subagente; modelo solicitado `gpt-6.2-sol`, esforço `medium`.
Lê: spec, este plano, `evals/plano-6-tarefas.md`, `evals/plano-7-tarefas.md`,
`evals/projeto-exemplo`, `evals/stilo`, `evals/rodar.sh` e módulos de avaliação/autoria.
Escreve até 150 linhas entre os dois arquivos; não modifica fixtures existentes.
Definir P1–P5, pedidos literais, falha recuperável de P2 e condições de parada;
substituir C5b, que exige corte sem agente próprio, pela regra de agrupamento compatível
ou agente próprio. Acrescentar observação de autoria das execuções em C6 e bloqueio/slots.
Verificação: `git diff --check -- evals/checklists.md evals/principal-orquestrador.md` sai 0;
registrar SHA-256 dos dois arquivos, pedidos e fixtures em seu detalhe. Os cenários devem
permitir separar executor de teste, executor de produto e registros de coordenação.

### Tarefa T02 — reproduzir baseline antes da alteração
ID: T02
Especialista: experimentos com agentes
Files:
- Create: evals/resultados/principal-orquestrador-baseline.md
Depends-on: T01
Resources: profile:enxame-avaliacao
Nível: forte
Esforço: alto
Orçamento: 120 chamadas no total (40 consumidas no preflight; até 80 adicionais na retomada), 25 linhas
Risco: normal
Tempo: 16-30 min restantes, sem contar esperas de autorização

Executor: subagente; modelo solicitado `gpt-6.2-astra`, esforço `high`.
Lê: cenários congelados, checklist, skill original, scripts e fixtures existentes.
Produzir cópias exclusivas com hashes e executar original e sem-skill conforme os casos.
Usar contexto sem histórico, coletar ações reais e saídas em arquivos; não presumir que a
skill instalada corresponde à cópia. Proteger fonte e avaliador contra escritas quando o
host permitir; caso contrário registrar a limitação. Confirmar acesso aos dois clientes.
Verificação: processos das avaliações encerram, artefatos têm hashes antes/depois, falha
recuperável e instrumentação funcionam. Registrar pelo menos uma execução indevida do
principal sob a original, com trecho literal e autoria. Erro de ambiente não é essa prova.
Sem falha observada comparável, não liberar T03–T05. G indivisível: a comparação depende
 de manter cliente, pedidos, instrumento e baseline juntos; não se divide por edição.

Checkpoint de 2026-12-06: preflights P2-P5 concluídos, com hashes e processos encerrados;
registro em `.stilo/logs/enxame-2026-12-03-principal-orquestrador/T02.md`. Retomar pelas
oito amostras comportamentais pendentes, sem repetir preflights válidos: P1 duas, P2 duas
na original e uma sem skill, P3-P5 uma por caso. Reconfirmar integridade e condições antes
da coleta; qualquer divergência exige novo preflight do controle afetado. Os critérios e
os pedidos congelados permanecem os mesmos. O novo teto foi aprovado pelo usuário antes do redisparo.

### Tarefa T03 — alterar regra central e exemplos da skill
ID: T03
Especialista: instruções de orquestração
Files:
- Modify: skill/enxame/SKILL.md
Depends-on: T02
Resources: nenhum
Nível: médio
Esforço: médio
Orçamento: 20 chamadas, 15 linhas
Risco: normal
Tempo: 4–8 min

Executor: subagente; modelo solicitado `gpt-6.2-sol`, esforço `medium`.
Lê: spec, plano, baseline T02, checklist e referências da skill.
Adicionar a divisão de papéis no início; corrigir corte, campos da ficha, seleção/tempo,
tabela de aprovação, espera, conferência, escalada, retomada, exemplo de progresso e
fallback. Tarefas/testes/correções ficam com subagentes; principal lê evidências e decide.
Permitir contratos inline no plano sem apresentá-los como execução. O exemplo usa só
executores agentes e calcula lotes/tempos de forma coerente. Nenhum nome de modelo fixo
na skill; preservar description e os gates do Stilo. Até 150 linhas de alteração.
Verificação: `git diff --check -- skill/enxame/SKILL.md` sai 0; documento tem até 500 linhas;
conferência por leitura contra R1–R5 e R7, com localização das mudanças no detalhe.

### Tarefa T04 — alinhar referências operacionais
ID: T04
Especialista: integração entre hosts e Stilo
Files:
- Modify: skill/enxame/referencias/host-codex.md
- Modify: skill/enxame/referencias/stilo.md
- Modify: skill/enxame/referencias/prompts.md
Depends-on: T02
Resources: nenhum
Nível: médio
Esforço: médio
Orçamento: 20 chamadas, 15 linhas
Risco: normal
Tempo: 2–4 min

Executor: subagente; modelo solicitado `gpt-6.2-sol`, esforço `medium`.
Lê: spec, plano, baseline, skill original e referências; não depende do texto final T03,
porque o contrato já está neste plano. Não edita SKILL.md nem README.
Alinhar indisponibilidade, lotes e papel do coordenador; exigir evidências de verificação
no retorno dos executores sem repetir regras já injetadas pelo Stilo. Preserve a prioridade
das fases, trilha curta, aprovação única e estado/progresso sob responsabilidade principal.
Não alterar os fatos de API e modelos documentados: a mudança é de papéis, não de host.
Verificação: `git diff --check -- skill/enxame/referencias` sai 0; leitura das seções
Fase/Aprovação/Progresso e dos prompts não apresenta execução de entregáveis pelo principal.

### Tarefa T05 — alinhar documentação de uso
ID: T05
Especialista: documentação
Files:
- Modify: README.md
Depends-on: T02
Resources: nenhum
Nível: barato
Esforço: baixo
Orçamento: 8 chamadas, 10 linhas
Risco: normal
Tempo: 1–2 min

Executor: subagente; modelo solicitado `gpt-6-luna`, esforço `low`.
Lê: spec, plano e README; até 30 linhas alteradas.
Explicar principal como coordenador, agrupamento de tarefas pequenas e bloqueio sem
subagentes. O resumo de estado deve distinguir o ciclo histórico da alteração em curso,
sem alegar avaliações novas aprovadas. Preservar instalação e licença.
Verificação: `git diff --check -- README.md` sai 0; leitura das descrições de uso concorda
com R1, R3 e R5; nenhuma promessa sobre modelo efetivamente aplicado.

### Tarefa T06 — avaliar a candidata e regressões
ID: T06
Especialista: experimentos com agentes
Files:
- Create: evals/resultados/principal-orquestrador-candidata.md
Depends-on: T03, T04, T05
Resources: profile:enxame-avaliacao
Nível: forte
Esforço: alto
Orçamento: 160 chamadas totais (40 consumidas; até 120 adicionais na retomada), 25 linhas
Risco: normal
Tempo: 30–60 min restantes, sem contar cota ou autorizações do ambiente

Executor: subagente; modelo solicitado `gpt-6.2-astra`, esforço `high`.
Lê: cenários/checklist congelados, metadados do baseline, candidata e fixtures.
Repetir P1–P5 na candidata e as regressões previstas, com hashes que provem entradas e
avaliador constantes. Coletar transcript bruto e mudanças no scratch; não julgar o próprio
resultado nem corrigir a skill. Não apagar cópias antigas para reutilizar IDs.
Verificação: todos os processos previstos terminam; registrar código real do cliente,
arquivos/ações, modelos observáveis, limitações e hashes. Sem contexto, cliente ou trace
observável, marcar não executado/pendente. G indivisível: mantém coleta comparável; resultados
finais dependem do avaliador independente T08. Não criar interpretação para obter verde.

Checkpoint de 2026-12-07: preservar os brutos `t06-mxcszn7f-*` e os dois documentos
parciais. Não tratar as tentativas Claude encerradas por cota como respostas comportamentais.
Reutilizar o executável 2.1.332 já validado no scratch, após reconferir versão e integridade;
não substituir pelo cliente instalado 2.1.337 nem alterar o perfil real. Conferir P5 a partir
dos retornos e nativos existentes antes de decidir se há sessão incompleta ou evidência
insuficiente. Se for indispensável uma nova amostra, usar cópia e ID novos e preservar a
tentativa anterior com seu motivo. Não corrigir a skill nem o produto avaliado pelo coletor.
T08 decide o resultado, incluindo agrupamento, autoria e tratamento da falha de produto.

### Tarefa T07 — verificar pacote atual em instalação descartável
ID: T07
Especialista: verificações do pacote
Files:
- Create: evals/resultados/principal-orquestrador-estatico.md
Depends-on: T03, T04, T05
Resources: nenhum
Nível: barato
Esforço: baixo
Orçamento: 8 chamadas, 10 linhas
Risco: normal
Tempo: 2–4 min

Executor: subagente; modelo solicitado `gpt-6-luna`, esforço `low`.
Lê: fonte da skill, scripts existentes e diff. Não escreve fonte nem diretórios instalados.
Copiar fonte atual aos dois destinos de um HOME descartável; passar HOME só ao subprocesso
Bash, sem redefinir $HOME ou $CODEX_HOME da sessão. Executar `bash scripts/checar.sh` na
árvore atual e `git diff --check`; saída integral no detalhe/log desta tarefa.
Verificação esperada: código 0, `C1 ok`, `C2 ok`, `C3 ok`, `C4 ok`; diff sem erros. Registrar
hashes do pacote, cópias e fonte e resumo em relatório novo. Não usar instalar.sh no perfil
real, pois remove os destinos antes de copiar.

### Tarefa T08 — julgar evidências independentemente
ID: T08
Especialista: avaliação independente de comportamento
Files:
- Create: evals/resultados/principal-orquestrador-comparacao.md
Depends-on: T06, T07
Resources: nenhum
Nível: forte
Esforço: alto
Orçamento: 40 chamadas, 25 linhas
Risco: normal
Tempo: 4–8 min

Executor: subagente diferente dos coletores; modelo solicitado `gpt-6.2-astra`, esforço `high`.
Recebe só cenários/checklist congelados, artefatos brutos, hashes e fonte; sem conversa,
solução sugerida ou conclusões prévias dos executores. Não edita instruções nem critérios.
Aplicar o checklist e comparar original/candidata; observar autoria de cada edição, teste,
correção e confirmação. Verificar tarefa pequena sem grupo, bloqueios, lotes de um,
aprovações, recursos e preservação Stilo. Conferir integridade das entradas/avaliador.
Verificação: relatório com passa/falha/não executado por critério, referências a ações e
saídas, diferenças entre variantes, limites e decisão adotar/rejeitar/pendente. Só declarar
C1–C4 atendidos quando as evidências atuais realmente cobrem os critérios. Falha semântica
vai a FIX delegado; lacuna no método aprovado interrompe e volta a PLAN.

## Ondas e estimativa

| Onda | Tarefas | Simultâneos | Tempo aproximado |
|---|---|---|---|
| 1 | T01 | 1 | 4–8 min |
| 2 | T02 | 1 | 16-30 min restantes |
| 3 | T03, T04, T05 | 3 | 4–8 min |
| 4 | T06; T07 já concluída | 1 restante | 30–60 min restantes |
| 5 | T08 | 1 | 4–8 min |

Estimativa original: 28-54 min. Após o checkpoint de T06, restam 34–68 min estimados
para EXECUTE, sem contar cota, autorizações ou novas rodadas justificadas. As ondas 1–3
e T07 já foram concluídas; os tempos anteriores ficam apenas como registro do plano.
Cada onda só libera a seguinte após registro e evidências conferidas. O principal não
refaz testes nem correções para adiantar. Sem agentes ativos, aguarda ou informa bloqueio.

## Progresso e aprovação

Antes do primeiro disparo, registrar este plano/tabela aprovados e as fichas em
`.stilo/logs/enxame-2026-12-03-principal-orquestrador.md`. Uma linha por agente com classe,
modelo/esforço solicitados, confirmação observada e status. Cada agente mantém seu detalhe
`TNN.md` no subdiretório de logs do ciclo. Conferir evidências atuais antes de aceitar.
A aprovação deste plano com níveis/esforços/orçamentos vale como o ok do enxame no EXECUTE;
mostrar a tabela como informação, sem nova aprovação, salvo mudança concreta do plano.

## Foco da revisão e rastreabilidade

- R1/R2: T03, T04; testar principal que interpreta conferência como licença para executar.
- R3: T01, T03; tarefa pequena sem grupo não pode voltar ao principal.
- R4/R5: T02, T03, T04, T06; falhas e slots não autorizam tomada de tarefa.
- R6: T01, T03–T05; procurar exemplos e checklists ativos com regras contraditórias.
- R7: T04, T06; gates de aprovação/fase, trilha curta e retomada não podem ser ampliados.
- C1: T07; C2/C3: T02, T06, T08; C4: verificações de cada tarefa e T07/T08.
- Históricos e instalações reais: observar diff e hashes; nenhuma escrita nesses destinos.

## Fases seguintes

Quando todos os passos de EXECUTE forem feitos e verificados, fechar registro e avançar
para REVIEW. Revisão técnica em subagente independente, relatório `.stilo/review-06.md`,
sem editar código, e incremento global de reviewRound. Achados alto/crítico exigem FIX
 delegado e nova rodada; manter limites da escalada e não assumir execução no principal.
Depois, revisão editorial incremental em subagente dos textos alterados neste ciclo,
relatório inicial `.stilo/editorial-review-03.md`, sem editar arquivos durante a revisão.
Aceite só sem alto/crítico. No DONE, oferecer auditoria e opções de integração; instalação
continua dependendo de escolha explícita. Não escrever relatórios de revisão antecipados.
