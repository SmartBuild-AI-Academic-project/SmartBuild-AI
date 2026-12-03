# Interações e fluxo de funcionamento

## 1. Entrada

O usuário envia uma mensagem pelo gatilho `When chat message received`.

## 2. Geração da proposta

O AI Agent recebe a mensagem e usa o System Message do Arquiteto-Chefe. O modelo configurado no workflow exportado é `qwen3:1.7b`, fornecido pelo nó Ollama Chat Model.

A resposta esperada contém oito seções explicativas e, ao final, a seção `DADOS PARA VALIDAÇÃO` com um bloco JSON.

## 3. Validação automática

O Code tenta localizar o bloco JSON e calcula:

- Área construída;
- Área externa;
- Área construída no pavimento 1;
- Área construída no pavimento 2;
- Comparação com o limite de 1.200 m²;
- Problemas encontrados;
- Indicador `aprovado`.

## 4. Decisão

O IF lê `validacao.aprovado`.

- **True:** proposta aprovada pelas verificações implementadas.
- **False:** proposta reprovada por pelo menos uma verificação.

A aprovação não representa aprovação arquitetônica, estrutural ou legal.

## 5. Saída de reprovação

A saída False está conectada ao nó Edit Fields. Esse nó monta o campo `mensagem_correcao` usando os problemas identificados e a área construída calculada.

No workflow exportado, essa mensagem ainda não é enviada de volta ao AI Agent nem encaminhada automaticamente para outro agente.

## 6. Integração futura

A proposta aprovada poderá ser organizada como entrada para os agentes especializados, desde que a equipe defina um contrato de dados comum e valide quais campos cada agente precisa receber.
