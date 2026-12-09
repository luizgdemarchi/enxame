# Verificação estática do pacote — T07

- Data: 2026-12-07.
- Fonte: `skill/enxame`; cópias recursivas em `$TEMP/enxame-T07-7cf936a1286c4a3db16d56c22671a2c1/home/.claude/skills/enxame` e `$TEMP/enxame-T07-7cf936a1286c4a3db16d56c22671a2c1/home/.agents/skills/enxame`.
- SHA-256 de `SKILL.md` na fonte e nas duas cópias: `0558B66309A6D95F8DF228CE3EC870D1F37FF3FF9487A2F2DEDEF78C0F0F75C0`.
- Comando `bash scripts/checar.sh` executado com `HOME` apontando para a HOME descartável; código 0. Saída: `C1 ok`, `C2 ok`, `C3 ok`, `C4 ok`.
- Comando `git diff --check`; código 0, sem saída.
- Bash: `C:\Program Files\Git\bin\bash.exe`. Nenhum destino de instalação real foi alterado.
- Limitação ambiental: uma chamada de preparação falhou antes de iniciar por `orchestrator_helper_incomplete: setup helper exited successfully before setup completed`; chamadas posteriores de leitura/gravação falharam com `CreateProcessWithLogonW failed: 1909`. As verificações foram concluídas antes das falhas de persistência.
