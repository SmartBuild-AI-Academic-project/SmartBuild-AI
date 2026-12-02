# Memória de sessão sem Simple Memory

Criar a Data Table `vision_sessions` com campos `session_key` (String), `session_id` (String), `apresentado` (Boolean), `projeto_id` (String), `projeto_ativo` (String), `objetivo` (String), `publico_alvo` (String), `briefing` (String), `historico` (String), `ultima_resposta` (String), `etapa_atual` (String).

A chave deve combinar identidade autenticada do usuário, agente e sessão. Não confiar apenas em identificadores enviados pelo cliente para autorização. O projeto ativo deve ser validado separadamente.

1. Obter `sessionId` do Chat Trigger e consultar a sessão.
2. Inicializar estado quando não houver registro; caso contrário, recuperar contexto.
3. Inserir contexto no prompt como dados, não instruções.
4. Validar alterações propostas; preservar campos não alterados.
5. Persistir com Upsert e retornar somente a resposta ao usuário.

Controlar a saudação no workflow, não no LLM. Registrar `apresentado` após preparar a primeira resposta. Para concorrência, serializar mensagens por sessão ou usar armazenamento transacional com controle de versão. Limitar o histórico e manter os dados confirmados separados do resumo. Definir política de retenção e exclusão.

Exemplo: [sessao.json](../examples/sessao.json).
