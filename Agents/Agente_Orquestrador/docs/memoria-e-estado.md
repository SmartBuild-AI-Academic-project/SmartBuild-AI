# Memória e estado

A versão atual **não persiste dados**: não há Data Table, banco de dados nem memória de conversa (Simple Memory).

| Aspecto | Situação |
|---|---|
| Memória entre mensagens | Inexistente: o Triador recebe apenas a mensagem atual |
| Registro de tarefas e pareceres | Não gravados; existem apenas na execução do n8n |
| Identificação do projeto | `project_id` derivado do `sessionId`, apenas repassado aos subworkflows |
| Auditoria | Depende do histórico de execuções do n8n |

## Consequências

- Respostas às perguntas do Triador precisam trazer o briefing completo (LC01).
- Não há como retomar uma execução interrompida (LC11).
- Qualquer persistência, se existir, ocorre dentro dos subworkflows dos especialistas.

## Evolução possível

Registrar mensagens e pareceres em uma tabela por `project_id`, para memória de briefing, auditoria e retomada.
