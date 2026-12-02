# Configuração técnica — Ultron

## Ambiente registrado no workflow
| Componente | Configuração observada |
|---|---|
| Orquestração | n8n |
| Nó de agente | `@n8n/n8n-nodes-langchain.agent`, versão 3.1 |
| Nó de modelo | `@n8n/n8n-nodes-langchain.lmChatOpenAi`, versão 1.3 |
| Modelo | `google/gemma-4-e4b` |
| Entrada | `When Executed by Another Workflow` |
| Estado do workflow | marcado como ativo no JSON |

## Entradas do workflow
- `project_id`
- `rodada`
- `objetivo_tarefa`
- `contexto_e_restricoes`
- `pareceres_anteriores`

## Fluxo identificado
O gatilho de execução por outro workflow encaminha os dados ao AI Agent. O nó de modelo está conectado à entrada de modelo de linguagem do agente.

## Pesquisa e fontes
O System Message orienta priorizar artigos científicos, publicações universitárias, estudos técnicos, normas, legislação, dados oficiais e pesquisas de viabilidade. Entretanto, o workflow fornecido não apresenta nó ou ferramenta de busca conectada. Não afirmar que o agente pesquisa automaticamente na internet ou consulta artigos em tempo real sem evidência de integração adicional.

## Evidências recomendadas
- Captura do workflow e das conexões.
- Registro de uma entrada e resposta de teste.
- Evidência das ferramentas de pesquisa, caso sejam conectadas posteriormente.
- Versão do prompt e data de alterações.
- Não expor credenciais ou chaves.
