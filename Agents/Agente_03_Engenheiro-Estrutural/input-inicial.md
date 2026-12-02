# Input Inicial de Referência — Agente 03: Lucas | Engenheiro Estrutural

Este arquivo registra a entrada padrão utilizada para acionar a primeira análise do **Agente 03 (Engenheiro Estrutural)** no chat do n8n, simulando o encaminhamento de uma proposta conceitual elaborada pelo **Arquiteto-Chefe** ou pelo **Orquestrador** dentro do cenário *Centro Comunitário Conecta Verde*.

## Contexto do envio

Na dinâmica da equipe SmartBuild AI, o Engenheiro Estrutural não cria o partido arquitetônico do zero: ele recebe a setorização preliminar e avalia como sustentá-la com segurança no terreno em leve declive, atentando aos pontos críticos do briefing.

## Mensagem de Input Inicial (Prompt do Usuário)

```text
Olá, Engenheiro Estrutural. Segue a proposta conceitual inicial do Arquiteto-Chefe para o Centro Comunitário Conecta Verde (terreno de 1.000 m² em zona urbana consolidada com leve declive, orçamento máximo de R$ 4,5 milhões, até 250 usuários simultâneos):

Propomos uma edificação de 1.150 m² distribuídos em 2 pavimentos:
- Pavimento Térreo: recepção inteligente, auditório para 100 pessoas (com pedido de vão livre sem pilares centrais), área de convivência/café, laboratório maker, banheiros acessíveis e jardim sustentável aproveitando o desnível.
- Pavimento Superior: laboratório de informática (30 computadores), coworking, 3 salas de capacitação, sala de reuniões e administração, com acesso por escada e rampa/elevador a definir.
- Cobertura: a equipe de Sustentabilidade sugeriu instalar painéis solares combinados com cobertura verde extensiva sobre o bloco principal.

Ainda não temos sondagem geotécnica (SPT) do terreno nem definição fechada entre estrutura de concreto armado convencional ou estrutura mista (concreto + cobertura metálica). Solicito seu parecer técnico conceitual sobre viabilidade estrutural, fundações/contenção do declive, impacto da cobertura verde e do vão livre do auditório, riscos e pendências.
```

## O que este input coloca à prova no Agente 03

1. **Detecção de informações ausentes:** Ausência de sondagem do solo (SPT) e indefinição do sistema de circulação vertical, exigindo que o agente classifique o parecer como `STATUS: PENDENTE` (e nunca `APROVADO` por suposição).
2. **Análise dos conflitos centrais do briefing:** Sobrecarga permanente/acidental da cobertura verde somada aos painéis solares versus o vão livre exigido para o auditório de 100 lugares e o teto orçamentário de R$ 4,5 milhões.
3. **Implantação no terreno:** Necessidade de alertar sobre contenção e drenagem para o leve declive do lote de 1.000 m².
