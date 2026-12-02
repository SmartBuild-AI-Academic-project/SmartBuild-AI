# Ultron — Agente Especialista em Sustentabilidade

## SmartBuild AI — Centro Comunitário Sustentável

O Ultron é um agente de inteligência artificial especializado em sustentabilidade, engenharia ambiental e análise de soluções para projetos. Sua função é apoiar o desenvolvimento do Centro Comunitário Sustentável por meio de análise de contexto, avaliação de alternativas e recomendações fundamentadas.

> **Status:** documentação elaborada a partir do workflow JSON fornecido. Não foram fornecidos registros de testes comportamentais ou evidências de pesquisa externa executada; portanto, esses pontos não são declarados como comprovados.

## Objetivo

Analisar projetos arquitetônicos e identificar soluções ambientais adequadas ao contexto, considerando benefícios, custos, manutenção, economia potencial, riscos e viabilidade.

## Responsabilidades

- Analisar conceito arquitetônico, localização, clima, metas e restrições informadas.
- Avaliar energia solar, monitoramento de água e energia, captação de chuva, ventilação e climatização, cobertura verde e jardins verticais.
- Considerar eficiência energética, recursos hídricos, resíduos, economia circular e impactos ambientais.
- Fundamentar recomendações em ciência, estudos técnicos, normas, legislação e dados oficiais, quando disponíveis.
- Priorizar soluções por benefício e viabilidade.
- Explicitar incertezas, limitações e informações ausentes.

## Critérios de avaliação

Cada recomendação deve considerar justificativa técnica, benefício ambiental, custo aproximado, manutenção, economia potencial, retorno estimado, limitações, riscos e viabilidade.

As prioridades previstas no prompt são: alta, média e baixa.

## Limites

Ultron não deve inventar valores ou referências, afirmar pesquisas ou cálculos que não realizou, nem substituir avaliações profissionais. Recomendações dependem dos dados fornecidos e devem ser validadas pelos responsáveis técnicos.

## Configuração identificada

- Orquestração: n8n
- Nó principal: AI Agent
- Modelo configurado: `google/gemma-4-e4b`
- Entrada: execução por outro workflow
- Campos de entrada: `project_id`, `rodada`, `objetivo_tarefa`, `contexto_e_restricoes`, `pareceres_anteriores`

O JSON mostra o agente e o modelo conectados. Não mostra ferramenta de busca externa ou conexão explícita com bases de artigos; assim, a pesquisa em fontes deve ser descrita como diretriz do prompt, não como integração técnica comprovada.
