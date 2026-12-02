# Configuração Técnica — Agente 03: Lucas | Engenheiro Estrutural

Este documento descreve a infraestrutura local, versões de software, topologia do workflow no n8n e restrições práticas de hardware levantadas durante a construção do **Agente 03**.

## 1. Ambiente e Armazenamento Portátil

Para permitir mobilidade entre diferentes computadores sem misturar arquivos do projeto com pastas locais do sistema (`C:`) ou pastas pessoais pré-existentes no disco externo, toda a estrutura foi isolada no SSD portátil na pasta `SmartBuild_AI`:

- **Diretório raiz do projeto:** `<Letra_do_SSD>:\SmartBuild_AI\` (registrado como `D:\SmartBuild_AI` na máquina principal e `E:\SmartBuild_AI` em máquina secundária).
- **Subpastas estruturadas:** `LMStudio`, `modelos`, `n8n-dados`, `workflows`, `documentacao`, `testes`, `exports`, `backups` e `logs`.
- **Persistência do n8n:** Configurada via variável de ambiente `N8N_USER_FOLDER` apontando para `SmartBuild_AI\n8n-dados`.

## 2. Stack de Software e Modelo Local

| Componente | Especificação / Versão Registrada | Observação de Status |
|---|---|---|
| **Sistema Operacional** | Windows 10 / Windows 11 (x64) | Testado em múltiplas máquinas |
| **Servidor de LLM Local** | LM Studio `0.4.29` | Instalado em `SmartBuild_AI\LMStudio` |
| **Modelo LLM** | `Qwen2.5-3B-Instruct` (GGUF — `Q4_K_M`, ~1,93 GB) | Baixado em `SmartBuild_AI\modelos`; inferência pendente de validação no fluxo |
| **Endpoint da API Local** | `http://127.0.0.1:1234/v1` | Padrão compatível com API OpenAI (`API Key: lm-studio`) |
| **Runtime Node.js** | `v24.22.3` (`npm 11.19.1`) | Utilizado para execução local do n8n |
| **Orquestrador de Fluxo** | n8n self-hosted `2.49.7` | Interface web local em `http://localhost:5678` |

## 3. Arquitetura do Workflow V2 no n8n

Arquivo exportado: `workflows/Agente 03 - Engenheiro Estrutural (V2 - 26-11).json`

### Nós configurados e conexões:
1. **`Receber mensagem (chat)` (`chatTrigger`):** Gatilho de entrada das propostas enviadas pelo usuário/Orquestrador.
2. **`Agente 03 - Engenheiro Estrutural` (`agent` v2.2):**
   - *System Message:* Padrão `#Mission`, `#Method`, `#Personality` com dados do *Conecta Verde* e *Stop Condition*.
   - *Max Iterations:* `3` (trava de segurança contra loops internos).
   - *On Error:* `continueErrorOutput` (desvia falhas de conexão para rota de contingência sem quebrar a execução).
3. **`LM Studio (Qwen2.5-3B)` (`lmChatOpenAi` v1.2):**
   - *Model ID:* `qwen2.5-3b-instruct`
   - *Temperature:* `0.2` (reduz criatividade excessiva e favorece consistência técnica e obediência ao template de saída).
4. **`Simple Memory` (`memoryBufferWindow` v1.3):** Mantém o histórico recente da sessão de chat para permitir reavaliações estruturais após ajustes da equipe.
5. **`Verificar STATUS (IF)` (`if` v2.2):**
   - Avalia de forma estrita (`caseSensitive: true`) se `{{ $json.output }}` contém a string `"STATUS: APROVADO"`.
   - **Saída `true` (verdadeiro):** Conecta ao nó `Segue para Orçamentista (simulado)`.
   - **Saída `false` (falso):** Conecta ao nó `Retorna ao Orquestrador/Arquiteto-Chefe (simulado)` (cobrindo tanto `PENDENTE` quanto `INVIÁVEL`).
6. **`Fallback - LM Studio offline` (`set` v3.4):** Conectado à saída de erro do `AI Agent`, devolve mensagem amigável instruindo a verificar se o LM Studio está aberto e com servidor ativo em `http://127.0.0.1:1234/v1`.

## 4. Histórico de Restrições de Hardware Encontradas

Durante a preparação do ambiente prático, foram mapeadas três limitações reais de infraestrutura que explicam por que o workflow V2 já está modelado e exportado, mas aguarda janela em máquina compatível para bateria final de inferência local:

- **Máquina 01 (CPU Intel Core i5-2500 — 8 GB RAM, USB 2.0):** Processador de geração Sandy Bridge sem suporte à instrução **AVX2**, ocasionando bloqueio no motor padrão `llama.cpp` do LM Studio (`Invalid CPU architecture`), além de ausência de Node.js/permissão administrativa.
- **Máquina 02 (CPU Intel Core i5-8500 — 7,78 GB RAM, sem GPU dedicada, conta `Aluno`):** Processador compatível com **AVX2**, porém sessão institucional sem privilégios de administrador; o catálogo de *Runtime* do LM Studio retornou vazio (`No results found with current filters`) e o comando `npx` não estava instalado no PATH.
- **Máquina 03 (4 GB de RAM com permissão de administrador):** Viabilizou a instalação do Node.js/n8n e a modelagem/exportação completa do workflow V2 no SSD, mas possui memória física insuficiente (4 GB totais) para sustentar simultaneamente Windows, navegador, n8n e o modelo `Qwen2.5-3B-Instruct` (~1,93 GB em disco + overhead de contexto em RAM).
