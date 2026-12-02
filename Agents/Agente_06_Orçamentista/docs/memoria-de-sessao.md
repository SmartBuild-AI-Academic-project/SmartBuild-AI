# Memória de sessão

## Gerenciamento de sessão

Cada sessão deverá possuir um identificador único. Exemplo ilustrativo:

```json
{
  "session_id": "wanda_001",
  "agente": "Wanda",
  "apresentado": true,
  "projeto_id": "PRJ001",
  "projeto_ativo": "Centro Comunitário Conecta Verde",
  "limite_orcamentario": null,
  "dados_confirmados": [],
  "dados_pendentes": [],
  "historico": "",
  "etapa_atual": "Levantamento de custos"
}
```

A memória deverá permitir recuperar o projeto ativo, controlar a apresentação, armazenar informações, identificar pendências, manter a continuidade, evitar redundâncias e isolar dados entre projetos.
