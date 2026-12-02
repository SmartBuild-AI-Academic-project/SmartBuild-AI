# Configuração técnica do workflow

## Tecnologias identificadas

- **n8n:** ferramenta de automação do workflow.
- **Ollama:** serviço local usado para disponibilizar o modelo de linguagem.
- **Modelo configurado:** `qwen3:1.7b`.
- **AI Agent:** nó que recebe a mensagem e produz a proposta.
- **Code in JavaScript:** nó que extrai e valida o JSON retornado.
- **IF:** nó condicional que verifica o campo `validacao.aprovado`.
- **Edit Fields:** nó ligado à saída False para preparar uma mensagem de correção.

## Nós e função

| Nó | Função observada |
|---|---|
| When chat message received | Recebe a mensagem enviada pelo chat do workflow. |
| AI Agent | Gera a resposta arquitetônica conforme o System Message. |
| Ollama Chat Model | Fornece o modelo `qwen3:1.7b` ao AI Agent. |
| Code in JavaScript | Localiza o bloco JSON, interpreta os ambientes e calcula as áreas. |
| If | Verifica se `validacao.aprovado` é verdadeiro. |
| Edit Fields | Cria `mensagem_correcao` quando a saída do IF é False. |

## Sequência principal identificada

`When chat message received → AI Agent → Code in JavaScript → IF`

- A saída **True** do IF não está conectada a outro nó no arquivo exportado.
- A saída **False** está conectada a `Edit Fields`.
- `Edit Fields` não possui uma conexão de saída no arquivo exportado.

Portanto, o workflow exportado registra a preparação de uma mensagem de correção, mas não implementa um ciclo automático de retorno ao AI Agent nem a integração com os outros agentes.

## Comportamento do Code

O código:

1. Lê o texto em `item.json.output`.
2. Procura um bloco cercado por ```json e ```.
3. Tenta converter o conteúdo em JSON.
4. Lê a lista `ambientes`.
5. Aceita `area_m2` ou `area` como campo de área.
6. Normaliza acentos no campo `tipo` e aceita `construida` ou `externa`.
7. Confere nome, área positiva e pavimento 1 ou 2.
8. Soma as áreas construídas e externas.
9. Soma as áreas construídas por pavimento.
10. Verifica o teto de 1.200 m².
11. Compara a soma construída com `total_construido` ou `total_construído`.
12. Define `aprovado` quando a lista `problemas` está vazia.

## Pontos técnicos para revisar

### 1. Campo de total não definido no esquema JSON

O exemplo obrigatório do System Message define `ambientes`, mas não define `total_construido` nem `total_construído`. O Code, por sua vez, compara a soma calculada com um desses campos. Quando ambos estiverem ausentes, `Number(undefined)` resulta em `NaN`, e a comparação pode gerar reprovação mesmo que a soma dos ambientes esteja correta.

**Recomendação:** escolher uma única regra. Ou incluir explicitamente `total_construido` no JSON e exigir que o agente o preencha, ou remover a comparação com total informado e deixar o Code calcular o total a partir dos ambientes.

### 2. O Code valida somente parte do briefing

O código não verifica, por exemplo, se o projeto respeita o orçamento, se a capacidade de 250 pessoas está adequadamente atendida, se a área externa cabe no terreno, se existem ambientes duplicados ou se a distribuição espacial é funcional. A aprovação significa apenas que as verificações implementadas passaram.

### 3. Campo `tipo`

O prompt exige `construida` ou `externa`, enquanto o Code também normaliza variações acentuadas. A padronização mais segura é manter os valores sem acento no JSON, conforme o prompt.

### 4. Condições do IF

O arquivo exportado apresenta uma condição booleana para `{{$json.validacao.aprovado}}` e também uma condição vazia adicional. Recomenda-se abrir o nó IF no n8n e confirmar que existe somente a condição booleana necessária.

## Segurança e compartilhamento

O workflow exportado contém referências internas de credenciais e identificadores de webhook. Esses identificadores não foram reproduzidos nesta documentação. Antes de compartilhar o JSON original publicamente, revise as configurações de acesso e os dados de conexão.
