# Arquitetura e tecnologias

## Tecnologias propostas

| Tecnologia | Finalidade |
|---|---|
| n8n | Automação e gerenciamento de workflows |
| LLM / API de IA | Processamento de linguagem natural |
| Data Tables | Armazenamento do estado das sessões |
| PostgreSQL | Alternativa de armazenamento persistente |
| Calculator | Apoio aos cálculos |
| Google Sheets | Consulta e organização de dados |
| JSON | Comunicação entre agentes |
| GitHub | Versionamento e documentação |

A arquitetura é proposta e poderá ser alterada durante o desenvolvimento.

## Arquitetura do agente

- **Entrada:** recebe solicitações e informações do usuário.
- **Contexto:** identifica a sessão, recupera o histórico e localiza o projeto ativo.
- **Processamento:** interpreta solicitações, consulta ferramentas e realiza cálculos.
- **Validação:** verifica consistência, informações ausentes e divergências.
- **Saída:** disponibiliza resultados ao usuário ou agentes autorizados.
