Leia só no Codex.

# Host: Codex

Fonte: https://learn.chatgpt.com/docs/agent-configuration/subagents.md (conferida em 2026-11-19).

## Ferramenta e parâmetros
- Ferramenta `collaboration.spawn_agent` (probe com codex-cli 0.169.0 autenticado, 2026-11-19): `task_name` (obrigatório; minúsculas, dígitos, `_`), `message` (obrigatório; o prompt da tarefa), `fork_turns` (`"all"` padrão | `"none"`), `model` (opcional; lista própria da sessão), `reasoning_effort` (opcional).
- **Sempre `fork_turns: "none"`**: sem ele o subagente herda o histórico da conversa (gasta contexto e viola o prompt enxuto), e `model`/`reasoning_effort` só valem com `"none"`.
- Omitir `model` ou `reasoning_effort` herda do pai. A lista de `model` aceita na sessão pode ser menor que o cache: use só valores que o esquema da ferramenta lista.
- Não use esforço `ultra`: ele delega tarefas sozinho, o que foge do orçamento.
- Disparar a onda: todas as chamadas de `spawn_agent` do lote atual na mesma resposta.
- Os três itens seguintes vêm dos textos do programa codex-cli 0.167.0-alpha.4.1, lidos em 2026-12-23, sem execução.
- O programa traz duas versões da ferramenta, e a sessão mostra uma. Na outra, o histórico é controlado por `fork_context` (deixe desligado), e `send_input` retoma o agente.
- Retomar: `followup_task` dá trabalho a um agente parado; `send_message` só avisa um que está rodando e não acorda um parado.
- Na versão com `close_agent`, o agente terminado ocupa vaga até ser fechado: feche os já conferidos.
- Se o esquema da sessão divergir disto, vale o esquema.

## Configuração relevante
- Subagentes ligados por padrão (`agents.enabled = true`). Se `false`, não há subagentes. Se a ferramenta estiver ausente ou o host impedir todos os disparos, o principal informa o impedimento e lista as tarefas pendentes. A execução continua delegada.
- Padrões: `agents.default_subagent_model`, `agents.default_subagent_reasoning_effort`. Override por spawn vence.
- Limite: `agents.max_concurrent_threads_per_session` (alias legado `agents.max_threads`), exclui a thread principal. Leia em `$CODEX_HOME/config.toml` (padrão `~/.codex`) e `.codex/config.toml`; se não definido, use lotes de até 4 (a doc não diz o padrão). Se um disparo falhar por limite de threads, reduza o lote à capacidade observada e siga quando houver vaga. Com uma vaga, faça lotes de um.
- Profundidade e turnos: a doc não fixa nenhum. Sem limite nativo de turnos: ponha o orçamento no prompt de cada tarefa.

## Descobrir modelos e esforços
- Leia `$CODEX_HOME/models_cache.json` (padrão `~/.codex`), campo `"models"`. Use só entradas com `visibility` = `"list"`.
- Esforços aceitos por modelo: `supported_reasoning_levels[].effort`. A doc cita `low`, `medium`, `high`, `xhigh`, `max`, `ultra`; valide contra o cache.
- Modelo da sessão: campo `model` de `config.toml` (ex.: `gpt-6.1-terra` (exemplo datado)).

## Mapear nível da tarefa
- O nome do modelo não diz o porte; o campo `description` do cache costuma dizer. Barato: o descrito como rápido e econômico para tarefas simples. Médio: o de uso diário para código. Forte: o mais capaz. Ex.: `gpt-6-luna`, `gpt-6.2-sol` e `gpt-6.3-astra` (exemplo datado). Pule os descritos como legado ou geração anterior.
- Descrição que não deixa o porte claro: fique no modelo da sessão, e o nível vira só ESFORÇO.
- Esforço: barato = `low`, médio = `medium`, forte = `high`, dentro do que o modelo aceita. Escalada sobe um degrau (`low` → `medium` → `high`).

## Registro por tarefa
- O principal anota modelo, esforço pedido e "aplicação confirmada" (sim só se o retorno ou o log mostrar o que rodou).
