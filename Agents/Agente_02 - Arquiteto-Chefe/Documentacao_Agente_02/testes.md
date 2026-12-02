# Testes realizados

## Objetivo

Verificar se o Agente 2 consegue gerar uma lista de ambientes e se o Code calcula as áreas e identifica inconsistências.

## Teste 1 — Soma incompatível com o total informado

Resultado observado:

| Indicador | Resultado |
|---|---:|
| Área construída calculada | 620 m² |
| Área externa calculada | 350 m² |
| Pavimento 1 | 140 m² |
| Pavimento 2 | 480 m² |
| Limite máximo | 1.200 m² |
| Dentro do limite | Sim |
| Total informado correto | Não |
| Aprovado | Não |

Problema apontado: o total construído informado pelo agente não correspondia à soma dos ambientes.

**Interpretação:** o teste demonstrou que o Code identificou uma inconsistência no total, mesmo com a área construída calculada abaixo do limite.

## Teste 2 — Proposta aprovada pela validação implementada

Resultado observado:

| Indicador | Resultado |
|---|---:|
| Área construída calculada | 600 m² |
| Área externa calculada | 0 m² |
| Pavimento 1 | 390 m² |
| Pavimento 2 | 210 m² |
| Limite máximo | 1.200 m² |
| Total informado correto | Sim |
| Problemas encontrados | Nenhum |
| Aprovado | Sim |

A resposta apresentou 20 ambientes, cada um com 30 m², distribuídos entre os dois pavimentos. Alguns ambientes de apoio apareceram em ambos os pavimentos.

**Interpretação:** a proposta passou pelas verificações matemáticas implementadas, mas o resultado mostrou que a aprovação matemática não garante dimensionamento individual adequado nem uma organização arquitetônica coerente.

## Conclusão dos testes

O fluxo demonstrou que consegue calcular áreas e direcionar a execução conforme o resultado booleano. Ainda são necessários testes de qualidade arquitetônica, consistência do JSON, duplicidade de ambientes, completude do briefing e integração com os demais agentes.

Os testes são registros do comportamento observado durante o desenvolvimento, não uma certificação técnica do projeto.
