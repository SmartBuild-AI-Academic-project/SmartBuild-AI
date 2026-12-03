# Dados de entrada e saída

## Entrada

| Campo | Origem | Observação |
|---|---|---|
| chatInput | Chat Trigger | Mensagem do cliente |
| sessionId | Chat Trigger | Usado para o `project_id` |

### Briefing mínimo (regra do Triador)

Tipo de edificação, terreno ou área/ambientes, e orçamento. Se algum faltar, o Triador pergunta.

## Saída do Triador

Texto livre em duas formas:

- **Dados insuficientes:** começa com `PERGUNTAR:` seguido de até 4 perguntas.
- **Dados suficientes:** tópicos (Tipologia, Localização/Terreno, Área/Programa, Orçamento, Requisitos).

## Contrato com os subworkflows

| Campo | Rodada 1 | Rodada 2 |
|---|---|---|
| project_id | `PROJ-xxxxxxxx` | o mesmo da Rodada 1 |
| rodada | `1` | `2` |
| objetivo_tarefa | Texto fixo da Rodada 1 | Texto fixo da Rodada 2 |
| contexto_e_restricoes | Briefing organizado | O mesmo briefing |
| pareceres_anteriores | `Rodada 1: análise inicial independente.` | `[ATA E ORDENS DO ORQUESTRADOR PARA A RODADA 2]:` + ata |

### Retorno esperado de cada subworkflow

Um item com o campo `output` (texto). Itens sem `output` são descartados pelo `Aggregate`.

## Saídas intermediárias

| Etapa | Formato |
|---|---|
| Aggregate R1 / R2 | `{ "output": [parecer1, ..., parecer6] }` |
| Ata | Markdown com 3 blocos |
| Estudo final | Markdown com 6 seções; primeira linha `# ESTUDO PRELIMINAR DE PROJETO` |

## Saída ao usuário

O campo `output` do último nó: perguntas (ramo de dados insuficientes) ou estudo preliminar. Exemplos ilustrativos em [examples/](../examples/).
