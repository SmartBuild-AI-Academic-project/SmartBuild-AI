# Contrato de entrada e saída

## Entrada
| Campo | Necessidade |
|---|---|
| session_id | Obrigatório para continuidade |
| projeto_id ou título | Necessário para identificar o projeto |
| mensagem | Obrigatória |
| objetivo | Conforme tarefa |
| publico_alvo | Conforme tarefa |
| quantidade_slides e duracao | Opcionais |
| briefing e fontes | Conforme conteúdo |
| identidade_visual | Opcional |

## Saída
A resposta deve conter apenas o conteúdo solicitado. Para apresentações completas, cada slide pode conter título, conteúdo, sugestão visual, roteiro de fala e fontes. O envelope estruturado inclui status, projeto, resposta, slides, dados pendentes e alterações propostas de memória. Valores ausentes não devem ser preenchidos por suposição.

Status sugeridos: `ok`, `dados_insuficientes`, `fora_de_escopo`, `confirmacao_necessaria`, `erro_ferramenta`.

Exemplos: [entrada](../examples/entrada.json) e [saída](../examples/saida.json). Os exemplos são ilustrativos, não dados oficiais.
