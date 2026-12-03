# Fluxo de rodadas

## 1. Triagem

O nó `Organizador de Briefing` recebe a mensagem do cliente. Se os dados mínimos faltarem, responde começando por `PERGUNTAR:` e o fluxo termina com as perguntas. Caso contrário, devolve o briefing em tópicos, que se torna o `contexto_e_restricoes` de todos os especialistas.

## 2. Rodada 1 — pareceres independentes

`Edit Fields Rodada 1` monta o contrato:

| Campo | Valor |
|---|---|
| project_id | `PROJ-` + 8 primeiros caracteres do `sessionId` em maiúsculas |
| rodada | `1` |
| objetivo_tarefa | Parecer técnico inicial da especialidade (máx. 250 palavras, objetivo e com números claros) |
| contexto_e_restricoes | Briefing organizado pelo Triador |
| pareceres_anteriores | `Rodada 1: análise inicial independente.` |

Os 6 especialistas são chamados em ramos distintos (o n8n executa os ramos em sequência). Os retornos entram no `Merge R1` e o `Aggregate R1` forma a lista `output`.

## 3. Ata do Orquestrador

O nó `Orquestrador - Ata R1` recebe o briefing e os pareceres (separados por `---`, com valores vazios removidos) e emite a ata em três blocos: síntese, conflitos e cortes obrigatórios, ordens para a Rodada 2.

## 4. Rodada 2 — revisão

`Edit Fields Rodada 2` repete o briefing e envia a ata em `pareceres_anteriores`. O `objetivo_tarefa` pede revisão aplicando as ordens e alinhando com os colegas (máx. 250 palavras).

## 5. Estudo final

O `Apresentador Final` recebe o briefing, a ata e os pareceres finais e redige o estudo em Markdown. O `Resposta Final Chat` devolve o texto ao usuário.

## Pontos de atenção

- Os especialistas da Rodada 2 não recebem seus próprios pareceres da Rodada 1 nem os dos colegas, apenas a ata.
- Retornos sem o campo `output` são descartados na agregação.
- Não há verificação de quantos pareceres chegaram (esperados: 6).
