# enxame

Skill para Claude Code e Codex que transforma um plano (ou um pedido grande) em ondas de
subagentes paralelos. O chat principal coordena: planeja, distribui tarefas e avalia evidências;
os subagentes executam entregáveis, verificações e correções. Funciona para código, pesquisa e
documentos.

## O que faz

- Lê o plano ou monta um a partir do pedido; separa tarefas, dependências (`interface` ou
  `pronta`) e travas de arquivo e de recurso; agrupa em ondas.
- Classifica cada tarefa em nível `barato`, `médio` ou `forte` e escolhe, **na hora**, o
  menor modelo disponível no host para aquele nível, com o esforço correspondente. Nenhum
  modelo fica fixo na skill.
- Dá a cada agente um orçamento de chamadas e de linhas de retorno, e um prompt enxuto só com
  o contexto das dependências diretas.
- Mostra uma tabela de aprovação (tarefa, dependência, onda, executor, nível→modelo, esforço,
  orçamento, risco/revisor, tempo estimado) e **só dispara depois do seu ok**.
- Agrupa tarefas pequenas compatíveis em um subagente; sem grupo válido, atribui um subagente
  próprio. Escala uma vez quando a falha é de capacidade, põe revisor só em tarefa de risco
  alto, no nível da própria tarefa, registra progresso e retoma de onde parou.
- Fora do Stilo, dispara a próxima tarefa assim que as dependências dela são conferidas, sem
  esperar o resto da onda. Diz quando retomar o mesmo subagente e quando abrir outro.
- Se não houver ferramenta de subagentes ou os disparos estiverem bloqueados, informa o
  impedimento e mantém as tarefas pendentes. O chat principal não assume a execução.

## Instalar

```bash
bash scripts/instalar.sh
```

Copia `skill/enxame/` para `~/.claude/skills/enxame` (Claude Code) e
`~/.agents/skills/enxame` (Codex). `bash scripts/checar.sh` confere frontmatter, tamanho,
ausência de nome de modelo fixo e instalação idêntica nos dois destinos.

## Usar

```text
Use o enxame para executar este plano: ...
Divide isso em agentes e adianta o trabalho: ...
```

A skill responde com a tabela de ondas e espera o ok antes de disparar qualquer subagente.

## Com o Stilo Code

Convive com o [Stilo Code](https://github.com/luizgdemarchi/stilo-code). Em projeto com
`.stilo/state.json`, o Stilo decide o quê e quando; o enxame só decide como paralelizar:
age no `PLAN` (reforça o `plan.md` com nível, esforço, orçamento, risco e tempo) e no
`EXECUTE` (ondas do `validate-plan.js` do Stilo), não grava o estado enquanto roda, não faz
commit e registra o modelo de cada tarefa em `.stilo/logs/`. Regras em
`skill/enxame/referencias/stilo.md`.

## Estrutura

| Caminho | Conteúdo |
|---|---|
| `skill/enxame/SKILL.md` | a skill |
| `skill/enxame/referencias/` | detalhes por host (`host-claude.md`, `host-codex.md`), Stilo e modelos de prompt |
| `scripts/` | instalação e checagens estáticas |
| `evals/` | cenários, fixtures, checklists e `rodar.sh` (avaliação em cópia descartável) |
| `evals/resultados/` | resumos e metadados das rodadas (transcrições não versionadas) |
| `docs/ciclos/` e `.stilo/` | spec, plano e reviews do ciclo de desenvolvimento |

## Estado

O ciclo histórico `2026-11-19-skill-multiagente` foi revisado (reviews 01–05 e revisão editorial
em `.stilo/`). Nesse ciclo, o Claude Code atendeu aos critérios C1–C8. No Codex, foram atendidos
C5 (3 rodadas) e os itens verificáveis de C6, porque o Codex grava o texto dos prompts de
subagente criptografado. As pendências médias e baixas estão em `.stilo/review-05.md`.

O ciclo `2026-12-03-principal-orquestrador` foi encerrado em 2026-12-11 (reviews 06–08 em
`.stilo/`). A candidata inicial foi rejeitada na [comparação](evals/resultados/principal-orquestrador-comparacao.md);
o [reteste V06](evals/resultados/principal-orquestrador-fix06.md) validou as correções, exceto
duas limitações aceitas: o caso E03 não comunicou o grau de confiança (decisão do usuário em
2026-12-08) e a parada dentro do teto de chamadas não foi reobservada (`.stilo/review-08.md`).

## Licença

MIT. Ver `LICENSE`.
