# Histórico de interações e funcionamento — Agente 07

## Finalidade

Registrar a estrutura de interação do Agente 07 no n8n, explicando as duas formas de entrada, a preparação dos dados e o processamento pelo AI Agent.

## Etapa 1 — Entrada para execução por outro workflow

O nó `When Executed by Another Workflow` foi incluído para permitir que outro workflow envie dados ao Agente 07. Essa é a entrada prevista para uma futura integração com o Orquestrador ou outro componente do SmartBuild AI.

A entrada recebe os dados fornecidos pelo workflow chamador e os encaminha ao processamento do agente.

## Etapa 2 — Entrada manual para testes

O nó `When clicking 'Execute workflow'` permite iniciar o workflow diretamente pelo editor do n8n.

Ele está conectado ao nó `Edit Fields`, utilizado para inserir e editar manualmente os dados do empreendimento durante os testes.

Essa entrada manual foi necessária porque, ao executar o Agente 07 isoladamente, o nó `When Executed by Another Workflow` não oferecia uma forma prática de digitar os dados de teste. Assim, o `Edit Fields` permite simular a entrada que futuramente poderá vir de outro workflow.

A entrada manual não é um segundo agente nem uma segunda lógica de análise. Ela apenas fornece dados ao mesmo `AI Agent`.

## Etapa 3 — Processamento pelo AI Agent

As duas entradas convergem para o nó `AI Agent`.

O campo User Message utiliza a expressão:

```javascript
{{ JSON.stringify($json, null, 2) }}
```

A expressão transforma os dados recebidos em uma representação JSON formatada para o agente.

O AI Agent aplica as instruções de sistema e utiliza o modelo conectado pelo nó `Ollama Chat Model`.

## Etapa 4 — Geração do parecer

O modelo processa os dados e as instruções e devolve uma resposta textual ao AI Agent. A resposta é organizada em dez seções, incluindo checklist e encaminhamento de pendências.

## Observação sobre comunicação entre agentes

A entrada `When Executed by Another Workflow` está preparada para integração. Entretanto, a estrutura de entrada, por si só, não comprova comunicação automática ponta a ponta com o Orquestrador.

Não declarar que existe integração operacional entre os agentes enquanto não houver workflow chamador, transmissão de dados e teste completo registrados.

## Preservação de evidências

Recomenda-se manter:
- Exportação JSON do workflow.
- System Message efetivamente instalado.
- Dados exatos utilizados nos testes.
- Saídas originais do AI Agent.
- Data de cada execução.
- Registro de alterações de configuração.
