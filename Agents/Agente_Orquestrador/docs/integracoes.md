# Integrações

## Wanda — Orçamentista

Chamada nas duas rodadas pelo subworkflow `Smart Build - Orçamentista`. Recebe o contrato de 5 campos. Deve devolver o parecer em `output`.

## Vision — Agente de Apresentação

Existe como subworkflow, mas **não é chamado** pelo workflow atual. A apresentação é produzida pelo nó `Apresentador Final`. Pedidos como "encaminhe ao Vision" não são atendidos como acionamento do agente (LC13).

## Outros especialistas

Arquiteto-Chefe, Analista de Viabilidade Urbana, Engenheiro Estrutural, Especialista em Sustentabilidade e Designer de Interiores, via Execute Workflow por ID.

## Modelo de linguagem

Três nós de chat apontam para a mesma credencial e o mesmo modelo (`google/gemma-4-e4b`), com limites de tokens distintos (900, 1000 e 2800). Confirme a URL base e o tamanho de contexto no servidor do modelo.

## Pontos de atenção

- Os subworkflows precisam aceitar os 5 campos e devolver `output` em texto.
- Chamadas e modelos locais são lentos: usar timeout adequado nos subworkflows também.
