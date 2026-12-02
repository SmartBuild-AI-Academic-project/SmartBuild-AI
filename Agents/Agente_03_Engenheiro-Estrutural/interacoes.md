# Interações na Equipe Multiagente — Agente 03: Lucas | Engenheiro Estrutural

> **Nota de transparência:** No estágio atual do projeto, o fluxo individual V2 do Agente 03 está estruturado no n8n com nós simulados de passagem (`Set`), mas a integração entre os 8 agentes da equipe ocorre de maneira **manual/simulada** (mediada pelo envio das saídas de um agente como entrada para outro), não havendo ainda encadeamento automático unificado entre todos os workflows da turma.

## Posição do Agente 03 no Fluxo do Projeto

Dentro do roteiro de trabalho do *Centro Comunitário Conecta Verde*, o Engenheiro Estrutural atua logo após a concepção espacial inicial:

1. **Orquestrador** distribui o briefing unificado (*Conecta Verde*).
2. **Arquiteto-Chefe** propõe implantação nos 1.000 m² (leve declive), setorização em até 2 pavimentos (até 1.200 m²) e volumetria.
3. **Engenheiro Estrutural (Agente 03)** avalia estabilidade, cargas, vãos, contenção e materiais estruturais em paralelo/diálogo com Sustentabilidade, Designer de Interiores e Viabilidade Urbana.
4. **Orquestrador** consolida conflitos e solicita ajustes quando o parecer estrutural resulta em `PENDENTE` ou `INVIÁVEL`.
5. Quando o parecer atinge `STATUS: APROVADO`, a solução construtiva segue como insumo para o **Orçamentista** e, após aprovação geral, para o **Agente de Apresentação**.

## Mapa de Interfaces com os Demais Agentes

### 1. Com o Arquiteto-Chefe (Agente 02)
- **O que recebe:** Proposta de implantação no terreno com leve declive, distribuição dos ambientes entre térreo e pavimento superior, proposta de circulação vertical (escadas, rampas ou elevador) e previsão de grandes vãos (como o auditório para 100 pessoas).
- **O que devolve:** Validação conceitual da modulação estrutural, alertas sobre necessidade de pilares ou treliças/vigas de maior altura em vãos livres e exigências de contenção/arrimo no desnível.

### 2. Com o Especialista em Sustentabilidade (Agente 05)
- **Conflito central previsto no briefing:** *Cobertura verde + painéis solares versus peso próprio e custo estrutural*.
- **Como interage:** O Engenheiro Estrutural não rejeita soluções ecológicas por princípio, mas alerta que a cobertura verde saturada pela chuva aumenta consideravelmente a carga permanente sobre lajes e vigas — especialmente crítica se posicionada sobre o vão livre do auditório. Propõe alternativas como concentrar a cobertura verde em blocos de menor vão ou utilizar jardim vertical independente e cobertura leve termoacústica sob os painéis fotovoltaicos.

### 3. Com o Orçamentista (Agente 06)
- **O que compartilha:** Opções de sistema construtivo (ex.: concreto armado moldado in loco, alvenaria estrutural racionalizada ou estrutura mista com cobertura metálica) e eventuais exigências de fundação/contenção impostas pelo declive.
- **Como colabora:** Quando o Orçamentista aponta risco de estouro do teto de R$ 4,5 milhões, o Engenheiro Estrutural ajuda a simplificar vãos, padronizar modulações e substituir soluções estruturais pesadas por sistemas mais leves e racionais, sem abrir mão da segurança.

### 4. Com o Analista de Viabilidade Urbana (Agente 07)
- **Ponto de contato:** *Pavimento superior versus acessibilidade universal*.
- **Como interage:** Caso a circulação vertical acessível exija caixa de elevador ou rampas com inclinação normativa entre os 2 pavimentos, o Engenheiro Estrutural prevê os apoios estruturais, poço/caixa rígida ou estrutura complementar das rampas.

### 5. Com a Designer de Interiores (Agente 04 — Mayra)
- **Ponto de contato:** Divisórias móveis acústicas, painéis suspensos no forro do auditório e sobrecarga de equipamentos/mobiliário (laboratório maker e laboratório com 30 computadores).
- **Como interage:** Informa diretrizes conceituais sobre fixação de trilhos/painéis acústicos em vigas ou lajes e distinção entre paredes de vedação (que podem ser removidas/substituídas por divisórias leves) e elementos com função estrutural (intocáveis).

## Evolução do Controle de Fluxo (V1 → V2)

- **Na V1:** O agente apenas devolvia texto livre no chat, exigindo leitura integral humana para saber se o projeto podia avançar.
- **Na V2:** O nó `Verificar STATUS (IF)` lê automaticamente a saída do agente. Apenas respostas contendo `STATUS: APROVADO` seguem pela rota positiva (`Segue para Orçamentista`); qualquer status `PENDENTE` ou `INVIÁVEL` é desviado pela rota negativa (`Retorna ao Orquestrador/Arquiteto-Chefe`), evitando que propostas estruturalmente indefinidas avancem para fechamento de custos.
