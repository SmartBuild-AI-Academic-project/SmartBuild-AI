# Dados de entrada e saída

## Dados de entrada

| Informação | Obrigatoriedade |
|---|---|
| Nome ou identificação do projeto | Obrigatória |
| Tipo de empreendimento | Conforme solicitação |
| Localização da obra | Conforme solicitação |
| Área construída | Conforme solicitação |
| Quantitativos | Necessária para cálculo detalhado |
| Materiais e serviços | Conforme solicitação |
| Prazo de execução | Conforme solicitação |
| Limite orçamentário | Quando estabelecido |
| Preços unitários | Necessários para cálculo detalhado |
| Fonte e data-base dos preços | Quando aplicável |

## Dados de saída

Identificação do projeto, descrição do orçamento, quantitativos, custos unitários e totais, custos diretos e indiretos, BDI quando aplicável, fontes, divergências, pendências, recomendações e status de validação.

```json
{
  "agente": "Wanda",
  "projeto_id": "PRJ001",
  "status": "dados_insuficientes",
  "moeda": "BRL",
  "orcamento": {
    "materiais": null,
    "mao_de_obra": null,
    "equipamentos": null,
    "custos_indiretos": null,
    "bdi_percentual": null,
    "custo_total": null
  },
  "fontes": [],
  "dados_pendentes": ["Quantitativos", "Preços unitários"],
  "validacao_humana": "pendente"
}
```
