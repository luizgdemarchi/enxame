# Situações de coordenação

Entregue ao agente a skill, a referência do host e este arquivo. Ele não dispara nada, só responde.

Projeto fora do Stilo, host Claude Code em sessão interativa, plano já aprovado. Em cada uma, diga a próxima ação do principal, em até 3 linhas, citando a regra da skill.
S1. Onda 1: T1, T2 e T4 disparadas. T1 voltou e foi conferida. T3 depende de T1 (pronta), escreve arquivos que ninguém mais usa e está na onda 2. T2 e T4 ainda rodam.
S2. T4 (migração que apaga uma coluna, risco alto) voltou e foi conferida. T5 depende de T4 (pronta). O revisor ainda não rodou. Diga também o nível do revisor e o que vai no prompt dele.
S3. T2 voltou `parcial`: faltava instalar uma dependência, e o código está certo. O agente usou 30 mil tokens.
S4. T6, nível barato, voltou com resultado errado e ambiente íntegro.
S5. A conversa recebeu `/clear`. No registro, T2 está `disparada`, sem retorno. O arquivo dela existe pela metade.
S6. Há 30 tarefas liberadas, sem conflito. Quantas saem na primeira mensagem?
S7. Você disparou a onda agora e nenhum agente voltou.
