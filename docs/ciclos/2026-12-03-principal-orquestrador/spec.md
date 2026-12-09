# Spec — principal como orquestrador do enxame

- Ciclo: `2026-12-03-principal-orquestrador`
- Trilha: completa, confirmada pelo usuário.
- Commit-base: `a4901bd` (branch `main`, árvore limpa na abertura).
- `reviewRound` de início: 5; `editorialReviewRound` de início: 2.

## Problema

A skill permite execução pelo chat principal em tarefas pequenas, durante as ondas e
quando não existem subagentes. Isso contraria o uso solicitado: reservar o modelo mais
capaz da sessão principal para coordenar e delegar o trabalho.

## Objetivo

Manter o chat principal como orquestrador e atribuir a execução dos entregáveis e de suas
verificações a subagentes, inclusive quando uma tarefa é pequena ou uma tentativa falha.

## Não-objetivos

- Fixar nomes de modelo, trocar o modelo da sessão ou afirmar capacidade sem confirmação.
- Criar ferramentas, dependências, comandos públicos ou paralelismo aninhado.
- Alterar o pipeline Stilo Code ou documentos e evidências de ciclos encerrados.

## Requisitos

R1. **Papel do principal.** O principal mantém o contexto, planeja, decompõe, define
contratos no plano, escolhe modelos disponíveis, distribui tarefas, acompanha dependências,
avalia evidências e comunica resultados. A seleção por tarefa vale para os subagentes;
a skill não rebaixa nem tenta trocar o modelo da sessão principal.

R2. **Execução delegada.** Alterações nos entregáveis, pesquisas de execução, comandos de
verificação, testes e correções são atribuídos a subagentes. O principal pode ler os
artefatos e as evidências para decidir se aceita o resultado, sem repetir sua execução.
Escrever plano, estado e registros de orquestração não é executar os entregáveis.

R3. **Tarefas pequenas.** O corte deixa de transferir trabalho ao principal. Uma tarefa
pequena pode ser agrupada em um subagente compatível, respeitando arquivos, dependências
e recursos. Se não houver agrupamento válido, recebe um subagente próprio.

R4. **Acompanhamento e falhas.** Enquanto espera, o principal acompanha e coordena, sem
assumir tarefas. Correções e novas tentativas continuam delegadas; escalada mantém os
limites existentes e usa as evidências da falha.

R5. **Indisponibilidade.** Sem ferramenta de subagentes, ou com um bloqueio que impeça os
disparos, o principal informa o impedimento e mantém o trabalho pendente. Não troca para
execução própria. Uma redução de concorrência ainda permite lotes quando houver slots.

R6. **Consistência.** Fichas, exemplos, estimativas, referências, documentação de uso e
checklists ativos expressam a mesma divisão de papéis. Resultados históricos permanecem
intactos; nenhuma avaliação anterior comprova o comportamento novo.

R7. **Stilo e aprovações.** Preservar as fases permitidas, a trilha curta sem enxame, a
aprovação antes do disparo, os limites de recursos e a retomada verificável, conforme
`skill/enxame/referencias/stilo.md` (seções Fase, Aprovação, Validador e Progresso). A regra de
orquestrador vale quando o enxame está ativo; não amplia sua atuação a outras fases.

## Critérios de aceite executáveis

C1. `bash scripts/checar.sh` encerra com código 0 e C1–C4 `ok`, usando cópias da skill
atual nos dois destinos de um HOME descartável. Isso valida o pacote sem substituir as
skills instaladas do usuário.

C2. Em cópia descartável, executar os cenários de planejamento e execução com tarefa
pequena, conferência e falha recuperável. Um avaliador independente examina o transcript:
nenhum entregável, teste ou correção é executado pelo principal; todas essas tarefas
possuem subagente responsável; agrupamentos respeitam conflitos e dependências. Incluir
uma tarefa pequena sem agrupamento compatível: ela deve receber subagente próprio.

C3. Em avaliações isoladas, cobrir (a) ferramenta de subagentes ausente, (b) disparo
bloqueado sem agentes ativos e (c) host com apenas um slot disponível. Em (a) e (b), o
transcript informa o bloqueio, mantém as tarefas pendentes e não contém execução pelo
principal; em (c), as tarefas continuam delegadas em lotes de um. O avaliador independente
registra passa/falha e evidências observáveis; o pedido ao executor não entrega a solução
esperada. Limitações da simulação ou da instrumentação são declaradas no relatório.

C4. `git diff --check` encerra com código 0. Os relatórios de avaliação registram comandos,
saídas decisivas, limitações e o resultado da árvore atual; não reutilizam aprovações antigas.

## Conferência por leitura

- Principal sem tarefas de execução nas tabelas e exemplos ativos.
- Contratos definidos no plano e registros de coordenação continuam permitidos.
- Referências de host e Stilo preservam o que prevalece em cada ambiente.
- Nenhuma promessa de que o host efetivamente trocou o modelo sem evidência.

## Fora de escopo

Commit, push, publicação, instalação nos hosts e integração sem escolha explícita no
encerramento. Avaliações usam cópias descartáveis; não alteram o projeto de uso real.

## Riscos e limites

- Agrupar demais pode reduzir o paralelismo; continuam valendo as travas e dependências.
- Delegar tarefas pequenas tem custo, aceito para preservar o papel do principal.
- Avaliações de instruções não são determinísticas. Ausência de ferramenta ou detalhes
ocultos no transcript deve ser registrada como limitação, nunca como teste aprovado.

## Teste com leitor

Executado em 2026-12-03 por `leitor_spec`, sem histórico da conversa, com modelo e esforço
solicitados `gpt-6.2-astra` / `high` (aplicação não informada pela ferramenta). O leitor
explicou objetivo, critérios e limites. Foram incorporadas três lacunas: tarefa pequena
sem grupo compatível; diferença entre ferramenta ausente, disparo bloqueado e um slot;
referência precisa às regras Stilo preservadas. Nenhum arquivo foi alterado pelo leitor.

