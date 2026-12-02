# Workflow proposto

## Workflow no n8n

```mermaid
flowchart TD
    A[Chat Trigger] --> B[Identificar session_id]
    B --> C[Consultar memoria da sessao]
    C --> D{Sessao existente?}
    D -- Sim --> E[Recuperar contexto]
    D -- Nao --> F[Inicializar sessao]
    E --> G[AI Agent Wanda]
    F --> G
    G --> H[Validar dados]
    H --> I{Dados suficientes?}
    I -- Nao --> J[Solicitar informacoes]
    I -- Sim --> K[Consultar fontes autorizadas]
    K --> L[Calcular custos]
    L --> M[Validar resultados]
    M --> N[Gerar resposta]
    J --> O[Atualizar memoria]
    N --> O
    O --> P[Responder ao usuario]
```
