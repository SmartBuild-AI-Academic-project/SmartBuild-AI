# Limitações conhecidas

| ID | Limitação | Impacto | Possível evolução |
|---|---|---|---|
| LC01 | Sem memória de sessão: o Triador vê só a mensagem atual. | Respostas às perguntas não se combinam com o briefing anterior | Persistir mensagens por `project_id` |
| LC02 | Sem aprovação humana antes da entrega final. | O estudo é entregue sem portão de validação | Etapa de aprovação explícita |
| LC03 | Os 6 especialistas rodam sempre, nas duas rodadas. | Pedidos de escopo parcial executam agentes não solicitados | Escolher especialistas conforme o briefing |
| LC04 | Falha de especialista é silenciosa (`continueRegularOutput`, `Aggregate`, `filter(Boolean)`). | O estudo pode omitir uma área sem avisar | Registrar falha e avisar usuário e ata |
| LC05 | O `Aggregate` usa o campo `output`; itens sem ele são descartados. | Pareceres devolvidos em outro campo somem | Padronizar o retorno dos subworkflows |
| LC06 | A Rodada 2 recebe apenas a ata, não os pareceres da Rodada 1. | Revisão com contexto reduzido | Enviar o parecer próprio e os demais |
| LC07 | O briefing original é substituído pelo resumo do Triador (limite de 900 tokens). | Possível omissão em briefings longos | Enviar o texto original aos especialistas |
| LC08 | `PERGUNTAR:` é detectado por `includes` com diferenciação de maiúsculas, em qualquer posição. | Falso positivo ou negativo | Exigir o prefixo no início e ignorar caixa |
| LC09 | O nó `Responder Perguntas` usa `=={{ ... }}` (dois sinais). | A mensagem pode exibir um `=` no início | Usar `={{ ... }}` |
| LC10 | Execução sequencial: 12 chamadas de especialistas e 3 chamadas de LLM de texto longo. | Tempo alto; chat aguarda o último nó | Medir tempos e avaliar execução assíncrona |
| LC11 | Nenhum dado é persistido. | Sem auditoria e sem retomada | Tabela de controle |
| LC12 | Três nós de modelo duplicados com o mesmo modelo. | Manutenção repetida | Consolidar configurações |
| LC13 | O agente Vision não é usado; a apresentação é um nó de LLM interno. | Sem arquivo de apresentação; pedidos ao Vision não são atendidos | Chamar o Vision após aprovação |
| LC14 | Não há verificação em código do formato do estudo. | A primeira linha ou as seções podem sair erradas | Nó de validação |
| LC15 | Pareceres e briefing são concatenados sem controle de tamanho. | Risco de estourar o contexto do modelo local | Resumir ou limitar por parecer |
| LC16 | `maxTokens` de 2800 no estudo final. | Possível truncamento | Monitorar e ajustar |
