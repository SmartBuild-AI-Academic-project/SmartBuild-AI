# Entrada inicial — Agente 07

## Objetivo

Fornecer ao Agente 07 os dados básicos do empreendimento para que ele organize um parecer preliminar de viabilidade urbana, destacando parâmetros e condições que ainda precisam ser verificados.

## Entrada de referência para teste

O exemplo abaixo representa os dados-base utilizados no cenário do Centro Comunitário Conecta Verde:

```json
{
  "projeto": "Centro Comunitário Conecta Verde",
  "localizacao": "Zona urbana consolidada, cenário fictício",
  "tipo_empreendimento": "Centro comunitário",
  "area_terreno_m2": 1000,
  "area_construida_maxima_m2": 1200,
  "pavimentos_maximos": 2,
  "orcamento_maximo": 4500000,
  "prazo_meses": 24,
  "capacidade_usuarios": 250,
  "clima": "Tropical quente",
  "topografia": "Leve declive",
  "programa": [
    "Laboratório de informática para 30 computadores",
    "Coworking",
    "Laboratório maker",
    "Auditório",
    "Café",
    "Espaços de convivência",
    "Administração",
    "Sanitários"
  ]
}
```

## Comportamento esperado

- Identificar os dados recebidos e resumir o empreendimento.
- Apontar os parâmetros urbanísticos que precisam ser consultados.
- Indicar verificações de implantação, acessibilidade e circulação.
- Identificar necessidades de consulta sobre infraestrutura e licenciamento.
- Organizar riscos e pendências em checklist.
- Não inventar legislação, índices, dados cadastrais ou condições locais.
- Não declarar viabilidade definitiva sem comprovação.

## Entrada manual para testes

No workflow, a entrada `When clicking 'Execute workflow'` está conectada ao nó `Edit Fields`. Essa estrutura permite inserir e editar manualmente os dados de teste no editor do n8n.

Ela foi criada porque a entrada `When Executed by Another Workflow`, quando o agente é executado isoladamente, não oferece uma forma prática de digitar os dados de teste. A entrada manual encaminha os dados ao mesmo `AI Agent`; não é um segundo agente nem uma lógica de análise separada.

## Observação

O JSON é um exemplo de entrada utilizado como referência. Os campos podem ser adaptados aos dados efetivamente disponíveis em cada execução.
