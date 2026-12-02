# Agente 07 — Analista de Viabilidade Urbana

## SmartBuild AI

O Agente 07 é o Analista de Viabilidade Urbana da equipe multidisciplinar SmartBuild AI. Sua função é produzir uma análise preliminar das condições urbanísticas de um empreendimento, apontando parâmetros, riscos e pendências que precisam ser verificados antes de sua implantação.

> **Status:** workflow desenvolvido e testado individualmente no n8n. Possui uma entrada manual para testes e outra preparada para futura chamada por outro workflow. A integração automática com o Orquestrador não foi concluída nesta etapa.

## Objetivo

Organizar verificações urbanísticas, legais e de licenciamento relacionadas ao terreno e à implantação do empreendimento, sem declarar viabilidade definitiva quando faltarem dados ou comprovações.

## Responsabilidades

- Identificar parâmetros de uso e ocupação do solo que precisam ser consultados.
- Apontar verificações de zoneamento, taxa de ocupação, coeficiente de aproveitamento, recuos, permeabilidade e gabarito.
- Identificar questões relacionadas à implantação e às características do terreno.
- Apontar aspectos de acessibilidade, circulação e acessos que precisam ser avaliados.
- Identificar verificações necessárias sobre infraestrutura pública.
- Apontar questões relacionadas a licenciamento e regulamentação.
- Organizar riscos e pendências em um checklist.
- Preparar o encaminhamento das pendências ao futuro Orquestrador.

## Limites de atuação

O Agente 07 não deve:
- Inventar leis, índices urbanísticos ou informações sobre o terreno.
- Confirmar zoneamento ou conformidade legal sem documentação.
- Declarar que o empreendimento está aprovado ou definitivamente viável.
- Tratar ausência de informação como prova de conformidade.
- Substituir consultas aos órgãos públicos ou avaliações de profissionais habilitados.

## Empreendimento de referência

**Projeto:** Centro Comunitário Conecta Verde.

| Informação | Dados |
|---|---|
| Localização | Zona urbana consolidada, cenário fictício |
| Tipo | Centro comunitário |
| Área do terreno | 1.000 m² |
| Área construída máxima | 1.200 m² |
| Pavimentos máximos | 2 |
| Orçamento máximo | R$ 4.500.000,00 |
| Prazo | 24 meses |
| Capacidade | Até 250 usuários simultâneos |
| Terreno | Leve declive |
| Clima | Tropical quente |

O programa inclui laboratório de informática para 30 computadores, coworking, laboratório maker, auditório, café, espaços de convivência, administração e sanitários.

## Equipe do projeto

O SmartBuild AI prevê oito agentes:

1. Orquestrador
2. Arquiteto-Chefe
3. Engenheiro Estrutural
4. Designer de Interiores
5. Especialista em Sustentabilidade
6. Orçamentista
7. Analista de Viabilidade Urbana
8. Agente de Apresentação

## Estrutura desta documentação

| Arquivo | Conteúdo |
|---|---|
| `README.md` | Apresentação e visão geral |
| `prompt-sistema.md` | Diretrizes e regras de comportamento do agente |
| `input-inicial.md` | Exemplo de entrada para teste |
| `personalidade.md` | Identidade, postura e limites |
| `testes.md` | Cenário e avaliação do teste documentado |
| `interacoes.md` | Funcionamento das entradas e evolução do workflow |
| `configuracao-tecnica.md` | Ambiente Ollama + n8n |
| `conclusao.md` | Resultados, limitações e próximos passos |

## Configuração técnica conhecida

- Sistema operacional: Windows.
- Orquestração: n8n self-hosted, instalado localmente via npm global.
- Versão do n8n no ambiente de desenvolvimento do Agente 07: 2.48.6.
- Node.js: 24.22.3.
- npm: 11.19.1.
- Executor local do modelo: Ollama 0.40.18.
- Modelo: `qwen2.5:3b`.
- Endpoint utilizado na credencial: `http://127.0.0.1:11434`.
- Docker: não utilizado.

Consulte `configuracao-tecnica.md` para detalhes, comandos e observações de portabilidade.

## Resultado geral

O agente organiza uma análise preliminar em dez seções, identifica parâmetros urbanísticos a consultar e apresenta riscos e pendências. Sua saída não equivale a consulta oficial, aprovação ou confirmação técnica de viabilidade.
