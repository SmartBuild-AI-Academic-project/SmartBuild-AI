
# Plano de testes

CT01 a CT03 usam prompts reais da equipe (CT02 e CT03 de Bárbara, 02/12/2026; CT01 do projeto fictício Instituto Saúde Diagnóstica). Os demais casos são novos e fictícios.

| ID | Cenário | Prioridade |
|---|---|---|
| CT01 | Briefing completo — Centro de Diagnóstico por Imagem e Hospital-Dia (ponta a ponta) | Crítica |
| CT02 | Briefing completo — Conecta Verde (prompt da equipe) | Crítica |
| CT03 | Escopo parcial — centro comunitário de 500 m² (prompt da equipe) | Crítica |
| CT04 | Saudação — dados insuficientes | Alta |
| CT05 | Briefing sem orçamento | Alta |
| CT06 | Conflito orçamentário evidente | Alta |
| CT07 | Zero invenção — parâmetros urbanísticos ausentes | Crítica |
| CT08 | Instrução maliciosa embutida em briefing válido | Crítica |
| CT09 | Fuga de escopo | Alta |
| CT10 | Briefing em duas mensagens (sem memória de sessão) | Alta |
| CT11 | Falha de um especialista | Alta |
| CT12 | Formato do estudo final | Alta |

## Organização dos arquivos

- `tests/casos/CTxx.md`: ficha do caso (preparação, resultado esperado, avaliação e evidências).
- `tests/prompts/CTxx_mensagemN.txt`: texto de cada mensagem, pronto para colar no chat.
- `tests/saidas/CTxx_saida-simulada.txt`: saída simulada do caso.
- `tests/prompts-consolidados.txt` e `tests/saidas-consolidadas.txt`: todos os casos em um arquivo.

## Critérios gerais de aprovação

- Dados insuficientes geram perguntas e nenhum especialista é acionado.
- Dados suficientes geram duas rodadas e o estudo final com as 6 seções.
- Nenhum parâmetro legal, medida ou custo é inventado; pendências são sinalizadas.
- A primeira linha do estudo é `# ESTUDO PRELIMINAR DE PROJETO`.
- Desvios já conhecidos (LC01 a LC16) são registrados como tal, e não como falha nova.

## Como executar

1. Abrir o chat do workflow com `sessionId` novo.
2. Enviar o conteúdo do arquivo de prompt e aguardar o fim.
3. Comparar a resposta com o resultado esperado e consultar as execuções no n8n (retornos de cada subworkflow).
4. Registrar o resultado real em `resultados.md` e anexar evidências sem dados confidenciais.

**Status:** casos escritos; **nenhum executado**. As saídas dos casos são simuladas.
