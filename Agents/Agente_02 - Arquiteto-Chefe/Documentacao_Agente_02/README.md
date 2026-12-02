# Documentação — Agente 2: Arquiteto-Chefe

**Projeto:** SmartBuild AI — Centro Comunitário Conecta Verde  
**Versão documentada:** workflow exportado em 02/12/2026  
**Finalidade:** registrar o papel, as instruções, a configuração técnica, as entradas, as interações e os testes do Agente 2.

## Conteúdo da pasta

- `conclusao.md` — situação atual, limitações e recomendações.
- `configuracao-tecnica.md` — nós e ligações identificados no workflow exportado.
- `input-inicial.md` — briefing fixo usado no protótipo.
- `interacoes.md` — fluxo de entrada, resposta e validação.
- `personalidade.md` — papel, responsabilidades e limites do agente.
- `prompt-sistema.md` — System Message fornecido para o AI Agent.
- `testes.md` — resultados observados durante os testes.
- `README.md` — visão geral e índice da documentação.

## Visão geral

O Agente 2 atua como Arquiteto-Chefe. Ele interpreta o briefing do Centro Comunitário Conecta Verde e propõe uma organização espacial preliminar. O workflow usa n8n, um modelo local servido pelo Ollama e nós de código/condição para validar parte dos dados produzidos.

## Como consultar

Comece por este README e depois consulte `configuracao-tecnica.md` e `prompt-sistema.md` para entender a implementação. Consulte `testes.md` e `conclusao.md` para conhecer o comportamento observado e as limitações.

> Esta documentação descreve um protótipo acadêmico. As propostas são conceituais e não substituem análise de profissionais habilitados, aprovação legal ou projetos técnicos.
