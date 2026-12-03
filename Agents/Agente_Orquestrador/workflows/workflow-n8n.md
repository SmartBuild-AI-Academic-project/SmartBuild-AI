# Workflow n8n — Agente Orquestrador

O arquivo [agente-orquestrador.json](agente-orquestrador.json) foi reconstruído a partir do export do workflow (28 nós) e **sem credenciais**, `webhookId` e `instanceId`. Se houver divergência com o seu export, prevalece o seu export.

```mermaid
flowchart TD
    A["Chat Trigger"] --> B["Organizador de Briefing"]
    B --> C{"Faltam dados?"}
    C -- Sim --> D["Responder Perguntas"]
    C -- Nao --> E["Edit Fields Rodada 1"]
    E --> F["6 especialistas R1"]
    F --> G["Merge R1"] --> H["Aggregate R1"] --> I["Orquestrador - Ata R1"]
    I --> J["Edit Fields Rodada 2"] --> K["6 especialistas R2"]
    K --> L["Merge R2"] --> M["Aggregate R2"] --> N["Apresentador Final"] --> O["Resposta Final Chat"]
```

## Configuração

1. Importar o JSON e selecionar a credencial do modelo em `LLM Triador`, `LLM Orquestrador` e `LLM Apresentador`.
2. Conferir os IDs dos 6 subworkflows nos nós `... R1` e `... R2`.
3. Reativar o Chat Trigger.
4. Confirmar o tamanho de contexto do servidor do modelo.

## Verificações antes dos testes

- Cada subworkflow devolve 1 item com `output` em texto.
- O ramo `Faltam dados?` verdadeiro termina em `Responder Perguntas`; o falso segue para `Edit Fields Rodada 1`.
- `Merge R1` e `Merge R2` recebem 6 entradas.
- O texto exibido pelo `Responder Perguntas` não começa com `=` (LC09).

Os nomes de campos e nós podem variar por versão do n8n.
