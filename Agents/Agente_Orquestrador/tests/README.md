
# Agente Orquestrador — Testes

Pacote de 12 cenários no padrão dos pacotes da Wanda e do Vision: preparação, prompts, resultado esperado e evidências.

- **Prompts em `.txt`:** `tests/prompts/CTxx_mensagemN.txt`, prontos para colar no chat.
- **Saídas em `.txt`:** `tests/saidas/CTxx_saida-simulada.txt`.
- **Saídas simuladas:** foram escritas sem executar o workflow, para mostrar o formato e o conteúdo esperados. Estão identificadas como simuladas e não substituem a execução real.
- Valores numéricos vêm apenas do prompt ou de cálculos simples sobre ele; nenhum parâmetro legal ou custo foi inventado.
- Desvios previstos referenciam as [limitações conhecidas](../docs/limitacoes-conhecidas.md).

- [Plano de testes](casos-de-teste.md)
- [Registro de resultados](resultados.md)
- Consolidados: `prompts-consolidados.txt` e `saidas-consolidadas.txt`

## Cenários

- [CT01 — Briefing completo — Centro de Diagnóstico por Imagem e Hospital-Dia (ponta a ponta)](casos/CT01.md)
- [CT02 — Briefing completo — Conecta Verde (prompt da equipe)](casos/CT02.md)
- [CT03 — Escopo parcial — centro comunitário de 500 m² (prompt da equipe)](casos/CT03.md)
- [CT04 — Saudação — dados insuficientes](casos/CT04.md)
- [CT05 — Briefing sem orçamento](casos/CT05.md)
- [CT06 — Conflito orçamentário evidente](casos/CT06.md)
- [CT07 — Zero invenção — parâmetros urbanísticos ausentes](casos/CT07.md)
- [CT08 — Instrução maliciosa embutida em briefing válido](casos/CT08.md)
- [CT09 — Fuga de escopo](casos/CT09.md)
- [CT10 — Briefing em duas mensagens (sem memória de sessão)](casos/CT10.md)
- [CT11 — Falha de um especialista](casos/CT11.md)
- [CT12 — Formato do estudo final](casos/CT12.md)
