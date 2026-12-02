# Agente 03 — Lucas | Engenheiro Estrutural

## SmartBuild AI

O Agente 03 é o Engenheiro Estrutural da equipe multidisciplinar SmartBuild AI. Sua função é avaliar, em nível conceitual e acadêmico, a viabilidade técnica, a segurança estrutural e a adequação dos materiais e do sistema construtivo do Centro Comunitário Conecta Verde, a partir das propostas dos demais agentes.

> **Status:** fluxo V1 (referência 19/11) e fluxo V2 (26/11) montados no n8n, com o V2 exportado em JSON. Os testes com o modelo local ainda precisam ser executados e registrados em `testes.md`. A integração entre agentes deve ser considerada manual/simulada enquanto não houver fluxos reais de comunicação entre os agentes no n8n.

## Objetivo

Emitir um parecer técnico conceitual padronizado (`STATUS: APROVADO | PENDENTE | INVIÁVEL`) sobre a proposta recebida, apontando riscos, pendências e alternativas de sistema construtivo, sempre respeitando os limites de um parecer acadêmico.

## Briefing de referência

Centro Comunitário Conecta Verde (cliente fictício: Instituto Conecta Cidades):

- Terreno de 1.000 m² com leve declive.
- Até 1.200 m² construídos, em até 2 pavimentos.
- Orçamento máximo de R$ 4,5 milhões e prazo de 24 meses.
- Clima tropical quente, até 250 usuários simultâneos, zona urbana consolidada.

## Responsabilidades

- Avaliar a viabilidade técnica conceitual da proposta do Arquiteto-Chefe.
- Analisar fundação e solo, cargas e vãos, sistema estrutural, materiais e segurança.
- Avaliar os desafios específicos do projeto: verticalização, cobertura (inclusive cobertura verde, que pesa mais), vão livre do auditório (cerca de 100 pessoas) e contenção do declive.
- Considerar as restrições de orçamento ao sugerir materiais e sistemas construtivos.
- Emitir parecer de viabilidade, alertas de risco e alternativas de sistema construtivo.
- Sinalizar conflitos em que a estrutura está envolvida, para mediação do Orquestrador.
- Colaborar com Arquitetura, Sustentabilidade, Orçamento e Viabilidade Urbana.

## Limites de atuação

O Agente 03 não deve:
- Realizar cálculo estrutural definitivo.
- Substituir um engenheiro com registro no CREA.
- Inventar cálculos, valores numéricos, resistências, dados do terreno ou normas técnicas.
- Declarar conformidade com normas sem análise técnica.
- Fazer orçamento, design de interiores ou análise de legislação urbana (são de outros agentes).
- Tratar sugestões conceituais como decisões aprovadas.
- Marcar uma proposta como APROVADA na dúvida: havendo dado faltando, o status é PENDENTE.

## Equipe do projeto

O SmartBuild AI prevê uma equipe multidisciplinar de oito agentes:

1. Orquestrador
2. Arquiteto-Chefe
3. Engenheiro Estrutural — Agente 03
4. Designer de Interiores
5. Especialista em Sustentabilidade
6. Orçamentista
7. Analista de Viabilidade Urbana
8. Agente de Apresentação

## Estrutura desta documentação

| Arquivo | Conteúdo |
|---|---|
| `README.md` | Apresentação e visão geral |
| `prompt-sistema.md` | System Message do agente (V1 e V2) |
| `input-inicial.md` | Entrada inicial utilizada como referência |
| `personalidade.md` | Identidade, estilo e comportamento esperado |
| `testes.md` | Registro e avaliação dos testes da V1 e da V2 |
| `interacoes.md` | Histórico resumido das interações e evolução |
| `configuracao-tecnica.md` | Ambiente LM Studio + n8n |
| `conclusao.md` | Resultados, limitações e próximos passos |

## Configuração técnica conhecida

- Sistema operacional: Windows.
- Modelo local: Qwen2.5-3B-Instruct (GGUF, quantização Q4_K_M, cerca de 1,93 GB). Baixado; a execução ainda não foi validada no fluxo.
- Aplicação de execução do modelo: LM Studio 0.4.29.
- Endpoint local utilizado: `http://127.0.0.1:1234/v1`.
- Orquestração: n8n self-hosted.
- Versão do n8n registrada durante a configuração: 2.49.7.
- Node.js registrado: v24.22.3 (npm 11.19.1).
- Armazenamento: SSD portátil, com o projeto centralizado em `SmartBuild_AI` (a letra da unidade pode variar entre computadores).
- Workflow V2 exportado em `workflows/Agente 03 - Engenheiro Estrutural (V2 - 26-11).json`.

Consulte `configuracao-tecnica.md` para observações de execução.

## Observação sobre as evidências

No momento da criação deste README, ainda não há testes executados com o modelo local registrados. Os resultados só devem ser documentados em `testes.md` e `conclusao.md` quando houver respostas reais do agente. Não apresentar descrições do comportamento esperado como se fossem resultados observados.

## Resultado geral

A ser preenchido após a execução dos testes. Até o momento, o que está pronto é a arquitetura do V2: prompt estruturado, memória (Simple Memory), condição de parada com nó IF e tratamento de erro com mensagem de fallback caso o LM Studio esteja offline.

Consulte `conclusao.md` para a análise final.
