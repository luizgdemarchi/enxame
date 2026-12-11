# Revisão técnica 08 — principal como orquestrador

- Alvo: HEAD `af054d5` contra a base `a4901bd`; árvore limpa, `origin/main` sincronizado.
- Método: revisão estática pelo coordenador, sem subagentes e sem nova execução com modelos (o PC não sustenta avaliações headless; ver aceite abaixo).
- Cobertura: `SKILL.md` (§2 corte, §7 disparo, §8 conferência, §10, §11), `referencias/prompts.md`, `stilo.md`, `host-codex.md`, `README.md`, `evals/checklists.md`.
- Exclusões: ciclos encerrados, histórico 01–05, suíte genérica C5–C7.

Resumo: crítico 0 · alto 0 · médio 1 · baixo 0.

## Achados anteriores (07)

1. Teto de chamadas e relato de desvios (alto) — **corrigido**: `prompts.md:33–51,78–84`, `SKILL.md:235–246,268–275`. Reverificado nesta rodada: texto presente e consistente nas três fichas (template, resumo e ficha do `SKILL.md`); referências a "passo 5" e "passo 10" resolvem para seções existentes.
2. README com coleta V06 como futura (baixo) — **corrigido**: `README.md:71–74`.

## Achados abertos

### 1. Parada dentro do teto sem observação comportamental
- **Arquivo:** `skill/enxame/referencias/prompts.md:33`
- **Gravidade:** médio
- **O que quebra:** a regra escrita foi reforçada, mas nenhuma sessão posterior à correção mostra um executor parando em `parcial` dentro do teto. Um modelo ainda pode gastar a chamada extra.
- **Como corrigir:** reteste dirigido (T01-V) em máquina com memória; não é mudança de texto.
- **Evidência:** `bash scripts/checar.sh` rc 0 (`C1`–`C4 ok`); `git diff --check` rc 0; leitura. Reteste **não executado**.
- **Confiança:** alta. **Contraprova verificada:** o relato da raiz já exige registrar excesso ou ausência de contagem, o que torna o desvio visível mesmo se ocorrer.
- **Classificação:** hipótese. **Origem:** introduzido (cobertura da correção). **Estado:** aberto, aceito como limitação.

## Critérios da spec

| Critério | Estado |
|---|---|
| C1 pacote | Atendido: `checar.sh` rc 0 na árvore atual |
| C2 tarefa pequena e falha recuperável | Atendido (evidência de 07, texto inalterado nos pontos de C2) |
| C3 ausência, bloqueio, uma vaga | Atendido no recorte de regressão (07) |
| C4 diff e relatórios | Atendido: `git diff --check` rc 0 |

Sem achado `crítico` nem `alto`: fase seguinte `EDITORIAL_REVIEW`.
