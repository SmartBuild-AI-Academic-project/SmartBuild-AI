# Agente Orquestrador — SmartBuild AI

**Projeto:** SmartBuild AI | **Categoria:** Sistemas multiagentes aplicados à Arquitetura e Engenharia | **Plataforma:** n8n | **Status:** Em desenvolvimento | **Versão documentada:** workflow atual (2 rodadas de alinhamento)

## Sobre o agente

O Agente Orquestrador recebe o briefing de um projeto de edificação pelo chat, verifica se há dados suficientes e coordena 6 agentes especialistas em **duas rodadas**: na primeira, cada especialista emite um parecer independente; o Orquestrador consolida os pareceres em uma **ata diretiva** com conflitos e ordens de ajuste; na segunda, os especialistas revisam suas propostas; por fim, o Apresentador Final redige o **Estudo Preliminar** em Markdown e o devolve ao chat.

## Filosofia de design

- **Triagem antes de gastar processamento:** perguntas ao cliente quando faltam dados mínimos.
- **Alinhamento em rodadas:** pareceres independentes, ata de conflitos e revisão.
- **Zero invenção:** os prompts proíbem criar cifras, medidas ou parâmetros legais; pendências devem ser sinalizadas.
- **Modelo local leve:** o raciocínio é feito por `google/gemma-4-e4b`; o controle de fluxo fica nos nós do n8n.

## Objetivos

### Objetivo geral
Gerar um estudo preliminar integrado de projeto, apontando conflitos urbanísticos, sanitários, estruturais e orçamentários.

### Objetivos específicos
- Verificar o briefing mínimo e perguntar o que faltar.
- Obter pareceres independentes de 6 especialistas.
- Consolidar conflitos e ordens em uma ata curta.
- Obter pareceres revisados e redigir o estudo final.

## Equipe coordenada

| Agente | Referência nos repositórios |
|---|---|
| Arquiteto-Chefe | — |
| Analista de Viabilidade Urbana | — |
| Engenheiro Estrutural | — |
| Especialista em Sustentabilidade | — |
| Designer de Interiores | — |
| Orçamentista | **Wanda** |

O Apresentador Final é um nó de LLM dentro do próprio workflow. O agente **Vision** (Agente de Apresentação) **não é acionado** na versão atual.

## Identidade e comportamento

| Característica | Descrição |
|---|---|
| Função | Orquestrador, triador e consolidador |
| Comunicação | Português brasileiro, objetiva e profissional |
| Autonomia | Executa o fluxo completo sem aprovação humana intermediária |
| Supervisão | Validação humana recomendada antes de uso externo |
| Modelo | `google/gemma-4-e4b` via nó de chat compatível com a API da OpenAI |

## Funcionalidades

- Triagem do briefing e perguntas objetivas (até 4).
- Organização do briefing em tópicos (tipologia, terreno, área/programa, orçamento, requisitos).
- Duas rodadas com 6 especialistas cada (12 chamadas de subworkflows).
- Ata diretiva de até 200 palavras com conflitos e ordens.
- Estudo preliminar em Markdown com 6 seções.

## Documentação

- [Requisitos](docs/requisitos.md)
- [Regras de negócio](docs/regras-de-negocio.md)
- [Arquitetura e tecnologias](docs/arquitetura.md)
- [Fluxo de rodadas](docs/fluxo-de-rodadas.md)
- [Agentes coordenados](docs/agentes-coordenados.md)
- [Dados de entrada e saída](docs/entrada-e-saida.md)
- [Memória e estado](docs/memoria-e-estado.md)
- [Integrações](docs/integracoes.md)
- [Segurança e limitações](docs/seguranca.md)
- [Limitações conhecidas](docs/limitacoes-conhecidas.md)
- [Indicadores de desempenho](docs/indicadores.md)
- [Roadmap](docs/roadmap.md)
- [Estrutura do repositório](docs/estrutura-repositorio.md)
- [Prompts do agente (.txt)](prompts/system-prompt.md)
- [Workflow n8n](workflows/workflow-n8n.md) e [JSON](workflows/agente-orquestrador.json)
- [Plano de testes](tests/casos-de-teste.md), [prompts de teste (.txt)](tests/prompts/), [saídas simuladas (.txt)](tests/saidas/) e [resultados](tests/resultados.md)
- [Exemplos](examples/)
- [Changelog](CHANGELOG.md)

## Como iniciar

1. Importe `workflows/agente-orquestrador.json` no n8n e selecione a credencial do modelo nos 3 nós de LLM.
2. Confirme que os 6 subworkflows existem e estão ativos; o JSON já referencia os IDs do ambiente original.
3. Cada subworkflow deve aceitar os 5 campos do contrato e devolver o campo `output` (texto).
4. Abra o chat do n8n e envie um briefing completo.
5. Execute os casos de [tests/](tests/) e registre os resultados reais.

## Limitações

Implementação conforme o workflow exportado; **testes não executados**. Os resultados em `tests/` são **simulados** e identificados como tal. O fluxo atual não possui memória de sessão, aprovação humana intermediária, nem tratamento visível de falhas de especialistas. Resultados técnicos e financeiros exigem validação humana. Ver [limitações conhecidas](docs/limitacoes-conhecidas.md).
