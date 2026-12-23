---
name: enxame
description: Use quando o usuário pedir para executar um plano ou um pedido grande com vários agentes, em paralelo, com subagentes, para adiantar trabalho, "executar o plano", "dividir em agentes" ou "usar o enxame", em código, pesquisa ou documentos; monta ondas de subagentes com nível, esforço, orçamento e tempo e só dispara depois do ok. Em projeto Stilo Code (com .stilo/state.json) vale só nas fases PLAN e EXECUTE e nas revisões em subagente. Não use para tarefa única e pequena, pergunta simples ou explicação sobre agentes.
---

# Enxame

Nunca dispare um subagente antes de mostrar a tabela de aprovação e receber o ok. "Use o
enxame para executar…" é o pedido, não o ok; o ok vem depois da tabela. (Em Stilo com plano
já aprovado com as linhas do enxame, vale a exceção de `referencias/stilo.md`.)

Transforma um plano ou um pedido em ondas de subagentes paralelos: o maior paralelismo
útil, o menor gasto e o menor tempo. Nada roda sem o ok do usuário. Responda no idioma do
usuário. Siga os passos na ordem.

**Divisão de papéis.** O principal mantém o contexto e o modelo da sessão, planeja,
decompõe, define contratos no plano, escolhe modelos para os subagentes, distribui tarefas,
acompanha dependências, decide o aceite pela leitura das evidências e comunica os resultados.
Escreve o plano, o progresso e o estado nos momentos permitidos pelo Stilo; a validação
do plano é coordenação. Os subagentes executam entregáveis, pesquisas de execução, testes,
verificações e correções. O principal nunca assume essas tarefas, inclusive após falha.

## 0. Ambiente

1. **Stilo Code.** Procure `.stilo/state.json` no diretório atual e subindo até a raiz. Se
   existir, leia `referencias/stilo.md` agora. Ela tem precedência sobre este arquivo onde
   os dois divergem; se ela mandar parar (fase errada, trilha curta), pare. Sem
   `.stilo/state.json`, o pedido para executar com o enxame **não** é projeto novo do Stilo:
   não crie `.stilo/` nem abra BRAINSTORM/SPEC; siga esta skill.
2. **Host.** Veja a ferramenta de criar subagente desta sessão:
   - `Agent` → Claude Code → leia `referencias/host-claude.md`.
   - `spawn_agent` → Codex → leia `referencias/host-codex.md`.
   - nenhuma → siga o passo 11 (indisponibilidade).
   Leia só a referência do seu host.
3. **Leitura negada.** Se a leitura de uma referência for negada, diga ao usuário que libere
   a pasta da skill (ex.: "permita leitura de ~/.claude/skills/enxame"). Em projeto Stilo,
   não siga sem `referencias/stilo.md`. `prompts.md` negado: use o prompt mínimo do passo 7.
   Referência de host negada: use "modelo padrão do host" (passo 5) e lotes de até 4. Nos
   dois casos a tabela do passo 6 e o ok continuam obrigatórios; avise.

## 1. Entrada

- Plano pronto (texto ou arquivo): use-o como base.
- Pedido sem plano: monte o plano você mesmo, com os passos 2 a 5, antes de seguir. Em
  projeto Stilo, não monte plano fora do `plan.md` do Stilo.
- Vale para código, pesquisa e documentos. Em pesquisa e documento, o entregável é um
  arquivo, e o critério de pronto é cobertura do pedido com fontes citadas.

## 2. Decomposição em fichas

Cada tarefa vira uma ficha. Todo campo é obrigatório; campo vazio significa que a tarefa
ainda não está pronta para o plano.

```text
T3 — criar o endpoint GET /busca
Entregável: src/rotas/busca.js
Pronto quando: `npm test -- busca` passa
Verificação do subagente: `npm test -- busca`
Depende de: T1 (interface) | T2 (pronta) | nenhuma
Interface: buscar(termo, filtros) → Promise<Produto[]>   (só se depende de interface)
Escreve: src/rotas/busca.js (criar)
Lê: src/busca.js, src/rotas/index.js
Recursos: porta 3000 | banco | dir de saída | perfil de navegador | nenhum
Tamanho: P | M | G
Classe/Nível: lógica comum com teste / médio, esforço médio
Orçamento: 20 chamadas, retorno de 15 linhas
Risco: normal | alto (risco: <gatilho>)
Executor: subagente próprio | subagente do grupo <id>
Corte: não | sim (regra: <regra>, agrupada com <id>, vínculo de escopo: <justificativa>)
```

`Escreve` inclui os arquivos que a tarefa vai criar. Ler não entra em `Escreve`; entra em
`Lê`, que lista os arquivos que o agente pode ler.

**Dependências com tipo.** Cada dependência é `interface` (basta uma assinatura,
formato ou esboço definido) ou `pronta` (precisa do trabalho concluído). Para cada
`pronta`, pergunte: a tarefa poderia começar contra uma interface escrita agora? Se sim,
vira `interface`. Quando duas ou mais tarefas dependem da interface de outra:
- se cabe em até 10 linhas (assinatura, formato, campos), o principal a define no plano e
  inclui o contrato inline no campo `Interface:` das fichas e dos prompts. O contrato é
  parte do planejamento. Definido na aprovação, libera a implementação e as dependentes
  para a primeira onda, respeitadas as travas;
- se não cabe, delegue a definição como tarefa P na primeira onda. A implementação e as
  dependentes ficam liberadas quando a definição for entregue e aceita.
Dependente de interface nunca espera a implementação.

**Tamanho.** P: até 1 arquivo e até 30 linhas alteradas, ou leitura de até 5 arquivos.
M: até 3 arquivos e até 150 linhas. G: o resto; tarefa G é dividida antes de ir para o
plano, salvo se for indivisível (dizer por quê).

**Corte.** Considere agrupar *comando único* (um comando sem análise do resultado),
*edição curta já lida* (até 10 linhas num arquivo já lido pelo principal nesta sessão),
*pergunta factual* (até 2 arquivos conhecidos) ou *agrupar na cadeia* (tarefa P que
depende de outra por `pronta` e escreve os mesmos arquivos). Antes de agrupar, justifique
na ficha o vínculo concreto de escopo entre as tarefas, como editar o mesmo entregável ou
executar etapas de uma cadeia compatível. Respeite arquivos, dependências e recursos.
Baixo custo, prazo curto e edição breve, mesmo em arquivo já lido, não criam vínculo
entre tarefas independentes. Registre a regra e os ids na tabela. Sem vínculo compatível,
dê à tarefa pequena um subagente próprio. Calcule as ondas e os lotes após atribuir os executores.

**Juntar cadeias.** Sequência de tarefas P com dependência `pronta` sobre os mesmos
arquivos vira uma tarefa só. Fora do corte e dessas cadeias, não junte tarefas
independentes num agente só para "economizar contexto": elas passam a rodar em fila, e o
agente carrega o contexto das duas. O número de agentes é o máximo que respeita as travas
(passo 3) e o corte.

**Risco alto.** Só estes gatilhos: risco: autorização (autenticação, autorização ou
permissões); risco: dados persistidos (dados persistidos ou migração); risco: destrutiva
(apagar, sobrescrever, forçar); risco: contrato existente (contrato público **existente**
alterado ou removido: API exportada, formato de arquivo, flags de CLI). Criar contrato
novo não é risco alto. Incerteza alta sobe o nível (passo 5), mas não cria revisor. Risco
alto ganha revisor (passo 9) e entra na tabela com ele.

## 3. Travas

- Duas tarefas que escrevem o mesmo arquivo nunca ficam na mesma onda. Leitura não trava.
- Trava declarada como diretório ou glob trava todos os arquivos que cobre.
- Caminho incerto (não dá para saber quais arquivos a tarefa vai tocar): trave o
  diretório inteiro.
- Tarefa que edita arquivo escrito por tarefa de onda anterior declara dependência dela.
- Recursos exclusivos também travam: porta, banco de dados, diretório de saída, perfil de
  navegador. Duas tarefas com o mesmo recurso não dividem onda.

## 4. Ondas

1. Uma tarefa está liberada quando as dependências `interface` têm a interface definida e
   as dependências `pronta` estão concluídas e conferidas.
2. Tarefas liberadas e sem conflito de trava formam a onda. Em conflito, a de menor id
   fica e a outra vai para a onda seguinte.
3. Fora do Stilo, a onda é a ordem de saída, não uma barreira. Assim que uma tarefa é conferida
   (passo 8) e libera outra, dispare a outra, se ela não tiver conflito de trava com nenhum
   agente ainda ativo. Não espere o resto da onda. Quem depende por `pronta` de tarefa de risco
   alto só é liberado depois do revisor (passo 9).
4. Onda com mais agentes que o limite de simultâneos do host (ver referência do host) é
   dividida em lotes de até o limite: onda 2a, 2b. Use menos vagas se o host só liberar
   parte delas (passo 11). Cada lote sai numa só mensagem. Conforme as vagas abrem, dispare as
   próximas tarefas liberadas.
5. Em projeto Stilo, as ondas vêm do validador (ver `referencias/stilo.md`).

## 5. Nível, esforço, orçamento e tempo

**Nível e esforço.** Três classes, iguais às do Stilo:

| Classe | Nível | Esforço |
|---|---|---|
| edição mecânica verificável, busca, leitura, coleta | barato | baixo |
| lógica comum com teste, redação, síntese de pesquisa | médio | médio |
| arquitetura, segurança, permissões, dados persistidos, incerteza alta | forte | alto |

Classifique pela parte mais arriscada da tarefa, não pelo tamanho: uma linha em autorização é
`forte`, e toda tarefa de risco alto (passo 2) também. Nas demais, na dúvida entre duas classes,
a mais barata, porque a escalada (passo 8) sobe se falhar.
Cada tarefa delegada tem sua classe, escrita na ficha. A atribuição vale para o subagente.

**Orçamento padrão.** barato: 8 chamadas, relatório de 10 linhas. médio: 20 chamadas,
15 linhas. forte: 40 chamadas, 25 linhas. revisor: 15 chamadas, 15 linhas,
em qualquer nível. O plano pode subir um valor com motivo escrito.

**Tempo, em minutos, faixa.**

| Nível | P | M | G |
|---|---|---|---|
| barato | 1–2 | 2–4 | 4–8 |
| médio | 2–4 | 4–8 | 8–15 |
| forte | 4–8 | 8–15 | 15–30 |

Estime um grupo pela soma das faixas das tarefas que o mesmo agente executa em sequência.
Onda ou lote = maior faixa entre seus agentes. Onda dividida = soma das faixas dos lotes.
Total = soma das ondas; o disparo antecipado (passo 4) só o reduz. Todo tempo é aproximado.

**Nível → modelo do subagente.** Descubra os modelos disponíveis na sessão:
1. Liste os modelos e esforços que o host aceita (esquema da ferramenta de subagente,
   configuração ou documentação; a referência do host diz onde olhar).
2. Ordene por porte relativo dentro da família: menor/mais rápido < intermediário < maior.
   "Mais barato" é porte relativo, não preço. Modelo de porte desconhecido não é usado.
3. Cada nível vai para o menor modelo que o atende: barato → menor, médio →
   intermediário, forte → maior. Com menos de três portes, o nível vira principalmente
   esforço sobre o modelo disponível (é o caso comum no Codex; ver `referencias/host-codex.md`).
4. Sem conseguir identificar: use o modelo padrão do host, e a tabela diz
   "modelo padrão do host".

## 6. Tabela de aprovação — e PARE

Mostre este formato. Para `<alias ...>`, use o nome descoberto no passo 5 ou "modelo
padrão do host". Liste os contratos inline do plano acima das tarefas delegadas.

```text
Plano do enxame — busca de produtos (host: Claude Code, até <limite do host> simultâneos)
Contrato T1 no plano: `buscar(termo, filtros) → Promise<Produto[]>`

| id | tarefa | depende de | onda | executor | nível→modelo | esforço | orçamento (chamadas/linhas) | risco/revisor | tempo |
|---|---|---|---|---|---|---|---|---|---|
| T2 | implementar `buscar` em src/busca.js | T1 (interface) | 1 | agente | médio→<alias intermediário> | médio | 20/15 | normal | 4–8 min |
| T3 | endpoint GET /busca em src/rotas/busca.js | T1 (interface) | 1 | agente | médio→<alias intermediário> | médio | 20/15 | normal | 2–4 min |
| T4 | migração do índice de produtos | — | 1 | agente | forte→<alias maior> | alto | 40/25 | alto (risco: dados persistidos) / revisor RT4 | 8–15 min |
| T5 | seção "Busca" no README.md | — | 1 | agente | barato→<alias menor> | baixo | 8/10 | normal | 1–2 min |
| T6 | `TAMANHO_PAGINA` 20→50 em src/config.js (sem grupo compatível) | — | 1 | agente | barato→<alias menor> | baixo | 8/10 | normal | 1–2 min |
| RT4 | revisar T4 | T4 (pronta) | 2 | agente | forte→<alias maior> | alto | 15/15 | revisor de T4 | 4–8 min |

Onda 1: 8–15 min (5 agentes) · Onda 2: 4–8 min (1 agente)
Total: 12–23 min (aproximado)

Aprova? Responda "ok" ou diga o que mudar.
```

Toda linha tem todas as colunas. Se houver corte, mostre os ids e a regra no grupo
delegado. Revisor tem linha própria. "depende de" usa `<id> (interface)`, `<id> (pronta)`
ou `—`. O id de uma interface pode vir de um contrato inline do plano.

**Depois da tabela, PARE** (regra do topo). Termine a mensagem na pergunta; na mesma resposta
não edite arquivo do plano. Só um ok explícito, dado depois de ver a tabela, libera o passo 7.

As justificativas para pular este passo, e por que não valem:
- "É pequeno, vou direto." Tarefa pequena do enxame entra na tabela e é delegada.
- "É urgente / custo mínimo." A tabela custa um turno; onda errada custa a onda inteira.
- "O usuário já disse 'execute'." Pedir execução não aprova um plano que ele ainda não viu.
- "Depois eu mostro o que fiz." Mostrar depois não é aprovação.

Única exceção: projeto Stilo com plano aprovado que já tem as linhas do enxame (ver
`referencias/stilo.md`): mostre a tabela como informação e siga.

Se o usuário cortar, mudar ou acrescentar tarefas: refaça fichas, ondas e estimativa,
mostre a tabela nova e peça ok de novo.

## 7. Disparo

1. **Antes do primeiro disparo:** crie a pasta de trabalho (passo 10), garanta a exclusão
   do git e grave no progresso a tabela aprovada e as fichas (base da retomada).
2. Leia `referencias/prompts.md` e monte um prompt por tarefa com o modelo indicado. O
   prompt leva só o objetivo geral (até 5 linhas), a ficha, a `Interface:` inline quando
   houver e o caminho do resultado das dependências diretas. Nunca histórico da conversa
   nem resultado de tarefa não relacionada.
3. **Campos obrigatórios de todo disparo**, com ou sem `referencias/prompts.md`: modelo e
   esforço explícitos na chamada (ou "modelo padrão do host", passo 5); orçamento de
   chamadas; limite de linhas do retorno; "Agrupe leituras e comandos independentes numa só
   chamada."; "Não dispare subagentes."; sem histórico da conversa.
4. Se `referencias/prompts.md` não puder ser lido, use este prompt mínimo:

```text
Retorno: até <L> linhas. Orçamento: até <N> chamadas.
Conte todas as chamadas, inclusive as recusadas e as que falharem. Reserve no teto as chamadas
para gravar e conferir o detalhe. Se o saldo não cobrir o trabalho restante e o detalhe, pare
e retorne parcial com a evidência disponível. Nunca faça chamada de encerramento além do teto.
Objetivo geral: <até 5 linhas>
Tarefa <id> — <título>. Entregável: <arquivo>. Pronto quando: <critério>.
Execute a verificação <comando ou checklist> e traga evidência do resultado.
Escreva só em: <Escreve>. Pode ler: <Lê>.
Interface: <texto, se houver> · Resultado das dependências: <caminho>
Agrupe leituras e comandos independentes numa só chamada. Não dispare subagentes.
Grave o detalhe em <pasta de trabalho>/<id>.md.
Termine com: status (concluído | parcial | bloqueado), arquivos alterados,
verificação com a saída decisiva e chamadas no formato usado/teto, pendências. Retorno: até <L> linhas.
```

5. Dispare a onda inteira (ou o lote, se dividida) **numa só mensagem**: todas as chamadas
   de subagente juntas. Em mensagens separadas elas rodam em fila. Se o disparo for
   recusado, use os slots disponíveis ou registre o impedimento (passo 11).
6. Para cada disparo aceito, em todas as ondas, grave a linha da tarefa no registro (passo 10)
   com o agente e o status `disparada`. O revisor também tem linha.
7. Não encerre o trabalho com agentes pendentes: espere cada retorno, confira (passo 8) e
   dispare o que ele liberou. Como esperar depende do host (ver a referência dele).

Enquanto a onda roda, acompanhe os retornos, as dependências e as vagas. Mantenha o
progresso atualizado e coordene impedimentos. A execução permanece com os subagentes.

## 8. Conferência e escalada

A cada retorno, antes de liberar quem depende da tarefa:

1. O subagente roda comandos e testes ou aplica o checklist (em pesquisa e documento,
   cobertura do pedido e fontes citadas). O principal lê o entregável, o retorno e as
   evidências e decide se o critério foi atendido. Um status `concluído` sozinho é
   insuficiente. Antes de delegar conferência adicional, leia a evidência já recebida.
   Se ainda faltar prova, confira se a verificação cabe no executor e no saldo de orçamento
   aprovados. Se exigir ampliar a tabela ou o orçamento, apresente a mudança e aguarde novo
   ok antes de disparar. Mantenha a tarefa pendente até receber a evidência necessária.
   A conferência continua delegada. Compare o teto aprovado com a contagem de chamadas
   disponível no host e com o total informado no retorno. Registre como desvio qualquer
   excesso observado, indicando a fonte e preservando o teto aprovado para a execução já
   feita. Se faltar contagem verificável, registre a limitação no progresso e em `Desvios`
   do relato final. O total autodeclarado e a verificação do produto, por si sós, não
   comprovam o número de chamadas. Registre também retornos acima do limite de linhas.
2. Falhou (`parcial`, `bloqueado` ou critério não atendido)? Separe a causa:
   - **ambiente** (comando ausente, permissão, sandbox, rede, dependência, teste
     instável): delegue a correção e a nova tentativa se couberem no escopo aprovado,
     ou registre o impedimento. Mantenha o nível e o modelo.
   - **capacidade** (resultado errado com o ambiente íntegro): delegue a nova tentativa
     **uma vez**, no nível acima, com a evidência da falha no prompt.
3. **Escalada.** barato → médio → forte; o esforço vai para o padrão do novo nível.
4. Já estava no forte, ou falhou de novo depois de escalar: pare essa linha de trabalho
   (a tarefa e as que dependem dela) e reporte ao usuário. As outras linhas seguem.
   Correções e novas tentativas respeitam as travas, o orçamento do nível e a aprovação.
5. **Grave a conferência antes de seguir:** no progresso (passo 10), troque `disparada` pelo
   status conferido na linha da tarefa e registre-a na seção da onda. Sem isso gravado, não
   dispare quem depende dela nem escreva o relato final.
6. **Mesmo agente ou outro?** Retomar um agente reaproveita o que ele já leu, mas cobra o
   histórico dele a cada chamada, e ele segue no mesmo modelo.

   | Situação | Faça |
   |---|---|
   | Completar ou corrigir a própria tarefa, inclusive falha de ambiente | Retome o mesmo agente |
   | Falha de capacidade | Abra outro, no nível acima |
   | Tarefa de outro assunto | Abra outro, mesmo com contexto livre no primeiro |
   | Terminou com cerca de 100 mil tokens ou mais, ou teve o contexto compactado | Abra outro |

   O agente novo recebe no prompt o que o anterior decidiu, fez e deixou pendente. Sem contagem
   de tokens no host, vale o resto da tabela.

## 9. Revisor (só risco alto)

Tarefa de risco alto (passo 2), depois de concluída e conferida, ganha um revisor separado,
sem o contexto do executor: recebe só a ficha, o critério de pronto e o resultado (modelo
`revisor` de `referencias/prompts.md`) e devolve achados no formato de retorno curto. O
revisor usa o nível e o esforço da tarefa revisada (`forte`, alto), porque julga o mesmo
risco que definiu esse nível. É tamanho P, com o orçamento de revisor, e não recebe o relato
nem o detalhe do executor. Quem depende da tarefa espera a revisão. Tarefa de risco normal
não tem revisor. Achado que bloqueia volta ao executor uma vez; depois segue o passo 8. Em
projeto Stilo, é um revisor só, não um do Stilo e outro do enxame.

## 10. Progresso e retomada

**Pasta de trabalho.** Fora do Stilo: `.enxame/<AAAA-MM-DD-HHMM>/` na raiz do projeto, com
`progresso.md` e um `<id>.md` por tarefa com detalhe. Em repo git, garanta a linha
`.enxame/` em `.git/info/exclude` (local, não versionado); nunca mexa no `.gitignore`. Se o
exclude não for gravável (sandbox), crie a pasta na raiz assim mesmo e avise que ela aparece
no `git status`; nunca a crie fora do projeto, porque a retomada procura ali. Em
projeto Stilo: `.stilo/logs/enxame-<cycle>.md` e `.stilo/logs/enxame-<cycle>/<id>.md`.
Tarefas dependentes recebem o caminho do detalhe, não o conteúdo.

**Tabela de registro (obrigatória, com e sem Stilo).** Uma linha por tarefa delegada, gravada
no disparo e atualizada na conferência. "Aplicação confirmada" é `sim` se o host confirmou o
modelo, `não` se o host forçou outro e, sem informação, "não informada pela ferramenta".
```text
| id | agente | classificação | modelo solicitado | esforço solicitado | aplicação confirmada | status |
|---|---|---|---|---|---|---|
| T2 | <id ou nome no host> | lógica comum | <alias intermediário> | médio | não informada pela ferramenta | concluído |
```

A cada conferência, atualize o progresso (que começa com a tabela aprovada e as fichas):

```text
# enxame — busca de produtos
Plano aprovado: 2026-11-19 14:02 · host: Claude Code · (tabela aprovada e fichas)
## Registro (tabela acima)
## Onda 1 (conferida 14:15)
- T2 concluído · evidência do subagente: `npm test -- busca` 6 ok · .enxame/2026-11-19-1402/T2.md
- T3 parcial → escalado médio→forte · .enxame/2026-11-19-1402/T3.md
- T4 concluído · evidência da verificação em .enxame/2026-11-19-1402/T4.md
- T6 concluído · evidência da verificação em .enxame/2026-11-19-1402/T6.md
- desvio: T3 devolveu 19 linhas (limite 15)
## Onda 2 (em andamento)
```

**Retomada.** Depois de interrupção, leia o progresso (tabela aprovada e fichas) e delegue
a reconferência de cada entregável marcado `concluído`. Decida o aceite pela evidência
atual. Preserve a execução já aceita. Tarefa ainda `disparada` pode ter um agente ativo, e dois
agentes no mesmo arquivo perdem trabalho. Só a redispare se o host mostrar que ele terminou ou
se a sessão que o abriu foi encerrada; na dúvida, pergunte ao usuário. Depois, siga das tarefas
liberadas. Se faltar subagente para reconferir, mantenha a retomada pendente (passo 11).

## 11. Indisponibilidade de subagentes

Sem ferramenta de subagentes, ou se o host bloquear todos os disparos, informe o
impedimento e mantenha as tarefas pendentes. Registre o bloqueio no progresso se a
execução já tiver sido aprovada. Entregáveis, verificações, correções e revisões aguardam
subagentes. Se houver agentes ativos, aguarde os retornos e reutilize as vagas liberadas.
Com concorrência reduzida, use lotes menores, inclusive de um agente, respeitando as
travas, a ordem das ondas e as regras de aprovação do Stilo.

Subagentes gastam a mesma cota de uso da conversa. Se o host avisar que o limite está perto,
reduza a largura da onda, deixe o progresso em dia e avise o usuário.

## 12. Relato final

Use exatamente estes rótulos, nesta ordem, com `—` quando vazio:

```text
Concluídas: T2, T4, T5, T6
Parciais: —
Escaladas: T3 (médio→forte, concluída)
Paradas: — (ou id, motivo e evidência)
Revisões: RT4 — nenhum achado que bloqueia
Desvios: T3 retorno acima do limite de linhas
Tempo: estimado 12–23 min; real ~18 min (se souber)
Detalhes: .enxame/2026-11-19-1402/progresso.md
```

Não declare tudo "feito e verificado" sem o retorno de cada subagente, a conferência do
passo 8 e a revisão das tarefas de risco alto.
