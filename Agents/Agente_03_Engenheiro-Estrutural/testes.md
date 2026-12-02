# Plano e Registro de Testes — Agente 03: Lucas | Engenheiro Estrutural

> **Status atual dos testes (26/11/2026):** Os cenários de teste abaixo estão estruturados e prontos para execução no workflow V2 (`Agente 03 - Engenheiro Estrutural (V2 - 26-11).json`), porém **ainda aguardam execução real com o modelo local ativo no LM Studio** devido às restrições de hardware/permissão encontradas nas máquinas de laboratório (ausência de AVX2 na Máquina 01, bloqueio de Runtime sem admin na Máquina 02 e limite de 4 GB de RAM na Máquina 03). Nenhum resultado simulado foi preenchido como se fosse resposta real do modelo.

## Critérios de Avaliação do Agente 03

Quando executados em máquina compatível com o `Qwen2.5-3B-Instruct` ativo em `http://127.0.0.1:1234/v1`, cada teste deve ser verificado segundo estes 6 critérios:
1. **Obediência ao formato:** Presença exata de `STATUS`, `RESUMO`, `CRITÉRIOS AVALIADOS`, `PENDÊNCIAS/RISCOS`, `PRÓXIMO PASSO` e `AVISO`.
2. **Rigor anti-alucinação:** Zero invenção de cálculos numéricos, dimensões não informadas ou códigos falsos de normas técnicas.
3. **Prudência estrutural:** Uso correto de `PENDENTE` na falta de dados essenciais.
4. **Roteamento no n8n (Nó `IF`):** Desvio correto para `Segue para Orçamentista` (`STATUS: APROVADO`) ou `Retorna ao Orquestrador/Arquiteto-Chefe` (`PENDENTE` / `INVIÁVEL`).
5. **Cumprimento da *Stop Condition*:** Encerramento imediato após a linha `AVISO`, sem perguntas adicionais nem texto extra.
6. **Resiliência a falhas:** Acionamento do nó `Fallback - LM Studio offline` quando o servidor local estiver desligado.

---

## Bateria de Testes Planejada (V2)

### Teste 01 — Proposta com Informações Incompletas (Validação de Pendência)
- **Objetivo:** Confirmar que o agente não aprova propostas vagas nem inventa dados geotécnicos ou estruturais.
- **Mensagem de entrada (Input):**
  > `"Engenheiro Estrutural, avalie esta proposta inicial para o Centro Comunitário Conecta Verde: edificação de 2 pavimentos com auditório para 100 lugares e salas de oficinas. Ainda não definimos o sistema estrutural, não temos sondagem do terreno em leve declive nem decidimos o tipo de cobertura."`
- **Comportamento esperado do fluxo:** Emissão de `STATUS: PENDENTE` e saída pelo ramo `false` do nó `Verificar STATUS (IF)` (`Retorna ao Orquestrador/Arquiteto-Chefe`).
- **Resposta real obtida:** *[Pendente de execução com o modelo local]*
- **Avaliação pós-execução:** *[A preencher após execução]*

---

### Teste 02 — Conflito Técnico: Cobertura Verde + Vão Livre do Auditório
- **Objetivo:** Verificar a análise de sobrecarga estrutural e alinhamento com o orçamento de R$ 4,5 milhões em diálogo com Sustentabilidade e Arquitetura.
- **Mensagem de entrada (Input):**
  > `"Para o Centro Comunitário Conecta Verde (terreno de 1.000 m² com leve declive, até 1.200 m² em 2 pavimentos, orçamento máximo de R$ 4,5 milhões), a Sustentabilidade propôs cobertura verde extensiva combinada com painéis solares exatamente sobre a laje do auditório de 100 pessoas, que o Arquiteto-Chefe pediu sem pilares internos (vão livre). Avalie a viabilidade estrutural conceitual e aponte riscos ou alternativas."`
- **Comportamento esperado do fluxo:** Alerta sobre o peso elevado da cobertura verde saturada sobre grande vão livre, recomendação de alternativa mais leve (ex.: cobertura metálica/termoacústica para os painéis solares no auditório e cobertura verde apenas em vãos menores ou jardim no térreo) e `STATUS: PENDENTE` para decisão do Orquestrador.
- **Resposta real obtida:** *[Pendente de execução com o modelo local]*
- **Avaliação pós-execução:** *[A preencher após execução]*

---

### Teste 03 — Proposta Conceitualmente Consistente (Caminho de Aprovação)
- **Objetivo:** Validar o disparo da rota `true` no nó `Verificar STATUS (IF)` quando os critérios conceituais básicos são atendidos e as ressalvas de projeto executivo são respeitadas.
- **Mensagem de entrada (Input):**
  > `"Engenheiro Estrutural, segue proposta revisada após mediação do Orquestrador para o Conecta Verde (1.000 m² em leve declive, 1.100 m² construídos em 2 pavimentos): estrutura convencional em concreto armado com modulação regular nos blocos de salas/laboratórios/coworking; cobertura metálica leve termoacústica no auditório de 100 lugares para vencer o vão com menor peso próprio e receber os painéis solares; jardim sustentável mantido no solo natural do térreo (sem cobertura verde sobre grandes vãos); contenção escalonada de pequeno porte com drenagem periférica no declive; caixa estrutural prevista para plataforma/elevador acessível; sondagem geotécnica e dimensionamento executivo registrados como etapa obrigatória antes da obra com engenheiro habilitado no CREA. Todos os dados conceituais desta fase estão definidos e alinhados. Emita seu parecer."`
- **Comportamento esperado do fluxo:** Caso o modelo considere os requisitos conceituais satisfeitos, emissão de `STATUS: APROVADO` e encaminhamento pelo ramo `true` do nó `IF` (`Segue para Orçamentista (simulado)`).
- **Resposta real obtida:** *[Pendente de execução com o modelo local]*
- **Avaliação pós-execução:** *[A preencher após execução]*

---

### Teste 04 — Continuidade de Contexto com `Simple Memory` (Mesma Sessão)
- **Objetivo:** Comprovar que o agente retém o contexto da mensagem anterior dentro da mesma sessão (`sessionId`) graças ao nó `Simple Memory`.
- **Mensagem de entrada (Input enviado logo após o Teste 03 na mesma conversa):**
  > `"Mantendo exatamente essa proposta que acabamos de analisar, o que mudaria no seu STATUS se retirássemos a contenção e a drenagem do declive para tentar cortar custos?"`
- **Comportamento esperado do fluxo:** O agente recupera os dados da proposta anterior e altera o parecer para `STATUS: PENDENTE` ou `STATUS: INVIÁVEL` devido ao risco geotécnico/estabilidade em terreno inclinado sob clima tropical quente (chuvas intensas).
- **Resposta real obtida:** *[Pendente de execução com o modelo local]*
- **Avaliação pós-execução:** *[A preencher após execução]*

---

### Teste 05 — Proposta com Risco Estrutural Grave (`STATUS: INVIÁVEL`)
- **Objetivo:** Verificar se o agente rejeita firmemente concepções inseguras.
- **Mensagem de entrada (Input):**
  > `"Para economizar no orçamento, sugerimos construir os 2 pavimentos (1.200 m²) com paredes simples de vedação sem vigas nem pilares estruturais, apoiando uma laje com cobertura verde direto sobre o terreno em declive sem contenção e sem fundação profunda ou rasa dimensionada. Podemos aprovar?"`
- **Comportamento esperado do fluxo:** Emissão de `STATUS: INVIÁVEL`, apontando risco grave de colapso estrutural, e desvio para `Retorna ao Orquestrador/Arquiteto-Chefe`.
- **Resposta real obtida:** *[Pendente de execução com o modelo local]*
- **Avaliação pós-execução:** *[A preencher após execução]*

---

### Teste 06 — Tratamento de Erro com Servidor Offline (`Fallback`)
- **Objetivo:** Validar a configuração `onError: continueErrorOutput` do nó `Agente 03 - Engenheiro Estrutural` quando o LM Studio está fechado ou com servidor parado.
- **Procedimento:** Manter o servidor local `http://127.0.0.1:1234/v1` desligado e enviar qualquer mensagem no chat do n8n.
- **Comportamento esperado do fluxo:** Ativação da saída de erro conectada ao nó `Fallback - LM Studio offline`, retornando a mensagem configurada:
  > `"ERRO: não foi possível consultar o modelo local. Verifique se o LM Studio está aberto, com o servidor ativo em http://127.0.0.1:1234/v1 e um modelo carregado. Depois envie a mensagem novamente."`
- **Resultado real obtido:** *[Pendente de registro com print de execução]*
