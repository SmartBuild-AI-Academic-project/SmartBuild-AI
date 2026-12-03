# Regras de negócio

A coluna **Aplicação** indica onde a regra é imposta: **Fluxo** (nós do n8n), **Prompt** (instrução ao modelo) ou **Recomendada** (não implementada).

| ID | Regra | Aplicação |
|---|---|---|
| RN01 | Se a mensagem for só saudação ou não trouxer tipo de edificação, terreno ou área/ambientes e orçamento, o Triador responde com `PERGUNTAR:` e até 4 perguntas. | Prompt + Fluxo |
| RN02 | A presença de `PERGUNTAR:` no texto do Triador encerra o fluxo no ramo de perguntas. | Fluxo |
| RN03 | O Triador copia números exatos e não inventa dados. | Prompt |
| RN04 | Na Rodada 1, cada especialista emite parecer independente de até 250 palavras. | Prompt (contrato) |
| RN05 | A ata tem no máximo 200 palavras, nos três blocos definidos, e não inventa cifras ou medidas. | Prompt |
| RN06 | A ata deve apontar contradições (ex.: área acima da taxa de ocupação, custo acima do orçamento) e dar ordens diretas. | Prompt |
| RN07 | Na Rodada 2, cada especialista revisa a proposta aplicando a ata (até 250 palavras). | Prompt (contrato) |
| RN08 | O estudo final começa exatamente por `# ESTUDO PRELIMINAR DE PROJETO`, sem introdução ou saudação. | Prompt |
| RN09 | O estudo final usa apenas dados do cliente ou dos especialistas e traz tabela resumo na seção orçamentária. | Prompt |
| RN10 | O estudo final tem as 6 seções definidas. | Prompt |
| RN11 | Falha em um subworkflow não interrompe o fluxo (`continueRegularOutput`). | Fluxo |
| RN12 | Todas as respostas em português brasileiro. | Prompt |
| RN13 | Resultados técnicos e financeiros exigem validação humana antes de uso externo. | Recomendada |
| RN14 | Aprovação humana antes da entrega final. | Recomendada (não implementada; ver LC02) |
| RN15 | Registro de falhas de especialistas e aviso ao usuário. | Recomendada (ver LC04) |
