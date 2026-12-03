# Segurança e limitações

- O controle de comportamento é feito por **prompt**; não há validação em código da saída dos modelos.
- Instruções maliciosas embutidas no briefing podem ser copiadas pelo Triador para o contexto dos especialistas.
- Não versionar credenciais, URLs internas ou exportações com segredos. O JSON deste repositório não contém credenciais, `webhookId` nem `instanceId`.
- O Chat Trigger deve ser protegido por autenticação quando exposto externamente.
- O briefing é enviado a todos os subworkflows; garantir que eles não registrem dados sensíveis sem necessidade.
- Manter validação humana de todos os resultados técnicos e financeiros.

O Agente Orquestrador não substitui profissionais legalmente habilitados nem a responsabilidade técnica por projetos, estruturas e orçamentos.

O prompt reduz riscos, mas não garante segurança sozinho.
