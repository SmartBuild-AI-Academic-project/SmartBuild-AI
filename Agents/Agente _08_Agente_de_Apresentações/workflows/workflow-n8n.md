# Workflow n8n — proposta de configuração

```mermaid
flowchart TD
 A[Chat Trigger] --> B[Edit Fields - Identificar session_id]
 B --> C[Data Table - Get]
 C --> D{Sessao existe?}
 D -- Sim --> E[Recuperar estado]
 D -- Nao --> F[Inicializar estado]
 E --> G[AI Agent Vision]
 F --> G
 G --> H[Validar resposta e estado]
 H --> I[Preparar saudacao se necessaria]
 I --> J[Data Table - Upsert]
 J --> K[Responder ao chat]
```

## Configuração
1. Chat Trigger: verificar no output os campos `sessionId` e `chatInput`.
2. Edit Fields: `session_id = {{ $json.sessionId }}`, `mensagem = {{ $json.chatInput }}`. Construir chave de sessão com identidade autenticada e agente.
3. Data Table Get: buscar pela chave; habilitar Always Output Data. IF: verificar presença do identificador da linha retornada, não do identificador original da mensagem.
4. Edit Fields: normalizar estado nas duas ramificações. Recuperar mensagem diretamente do trigger quando necessário.
5. AI Agent: configurar modelo, System Prompt e contexto. Para saída estruturada, utilizar parser compatível ou etapa separada de extração e validação.
6. Validar mudanças de projeto e campos; impedir gravação de dados não autorizados.
7. Preparar saudação somente quando `apresentado` for falso. Atualizar estado e persistir via Upsert. Retornar apenas a resposta preparada no modo de resposta configurado no Chat Trigger.

Testar duas mensagens na mesma sessão e uma nova sessão. Verificar também sessões concorrentes. Os nomes de campos e nodes podem variar por versão. Este documento não é um JSON importável do n8n.
