# Arquitetura proposta

O Vision integra o SmartBuild AI como agente especializado em comunicação de projetos da construção civil.

- Entrada: Chat Trigger ou chamada de sub-workflow autenticada.
- Contexto: identificação de usuário, sessão, agente e projeto; consulta de estado persistente.
- Processamento: modelo de linguagem com System Prompt e ferramentas autorizadas.
- Validação: conferência de escopo, fontes, alterações de contexto e formato da resposta.
- Persistência: Data Tables no protótipo; PostgreSQL como alternativa.
- Saída: conteúdo de slides, roteiro, sugestões visuais ou arquivo confirmado por ferramenta.

```mermaid
flowchart LR
 A[Usuario ou orquestrador] --> B[Controle de acesso e contexto]
 B --> C[Vision]
 D[Dados oficiais e Wanda] --> C
 C --> E[Validacao]
 E --> F[Resposta ou arquivo confirmado]
 E --> G[Memoria de sessao]
 G --> B
```

A arquitetura é proposta, não uma implantação verificada.
