# Arquitetura e tecnologias

## Tecnologias

| Tecnologia | Finalidade |
|---|---|
| n8n | Orquestração e execução do fluxo |
| LLM local `google/gemma-4-e4b` | Triagem, ata e estudo final |
| Nó de chat compatível com a API da OpenAI | Conexão com o modelo (endpoint na credencial) |
| Basic LLM Chain (`chainLlm`) | Triador, Orquestrador (ata) e Apresentador Final |
| Execute Workflow | Chamada dos 6 subworkflows de especialistas |
| Merge + Aggregate | Reunião dos 6 retornos de cada rodada |
| JSON | Contrato de 5 campos com os especialistas |
| GitHub | Versionamento e documentação |

## Fluxo

```mermaid
flowchart TD
    A["Chat Trigger"] --> B["Organizador de Briefing (Triador)"]
    B --> C{"Faltam dados?"}
    C -- Sim --> D["Responder Perguntas"]
    C -- Nao --> E["Edit Fields Rodada 1"]
    E --> F["6 especialistas - Rodada 1"]
    F --> G["Merge R1"]
    G --> H["Aggregate R1"]
    H --> I["Orquestrador - Ata R1"]
    I --> J["Edit Fields Rodada 2"]
    J --> K["6 especialistas - Rodada 2"]
    K --> L["Merge R2"]
    L --> M["Aggregate R2"]
    M --> N["Apresentador Final"]
    N --> O["Resposta Final Chat"]
```

## Nós (28)

| Nó | Tipo | Função |
|---|---|---|
| When chat message received | Chat Trigger | Recebe `chatInput` e `sessionId` |
| Organizador de Briefing | Basic LLM Chain | Triagem e organização do briefing |
| LLM Triador | Modelo | `maxTokens` 900, temperatura 0,1 |
| Faltam dados? | If | Verifica se o texto contém `PERGUNTAR:` |
| Responder Perguntas | Set | Remove o prefixo e devolve as perguntas |
| Edit Fields Rodada 1 | Set | Monta o contrato da Rodada 1 |
| 6 nós `... R1` | Execute Workflow | Chamam os especialistas (Rodada 1) |
| Merge R1 | Merge (6 entradas) | Reúne os retornos |
| Aggregate R1 | Aggregate | Agrega o campo `output` em lista |
| Orquestrador - Ata R1 | Basic LLM Chain | Gera a ata diretiva |
| LLM Orquestrador | Modelo | `maxTokens` 1000, temperatura 0,2 |
| Edit Fields Rodada 2 | Set | Monta o contrato da Rodada 2 |
| 6 nós `... R2` | Execute Workflow | Chamam os especialistas (Rodada 2) |
| Merge R2 / Aggregate R2 | Merge / Aggregate | Reúnem os pareceres finais |
| Apresentador Final | Basic LLM Chain | Redige o estudo preliminar |
| LLM Apresentador | Modelo | `maxTokens` 2800, temperatura 0,2 |
| Resposta Final Chat | Set | Define `output` com o texto do estudo |

Todos os nós de modelo usam `timeout` de 300000 ms. Os nós Execute Workflow usam `onError: continueRegularOutput` e `waitForSubWorkflow`.

## Decisões de projeto observadas

| ID | Decisão | Consequência |
|---|---|---|
| D01 | Duas rodadas fixas, sem laço | Tempo e custo previsíveis; sem reexecução por conflito |
| D02 | Os 6 especialistas rodam sempre, em ambas as rodadas | Sem escopo parcial (LC03) |
| D03 | O Triador substitui o briefing por um resumo organizado | O texto original não chega aos especialistas (LC07) |
| D04 | A ata é o único contexto da Rodada 2 | Especialistas não veem os pareceres da Rodada 1 (LC06) |
| D05 | Apresentador Final como LLM interno | O agente Vision não é usado (LC13) |
| D06 | Sem persistência de dados | Sem auditoria e sem memória (LC01, LC11) |
