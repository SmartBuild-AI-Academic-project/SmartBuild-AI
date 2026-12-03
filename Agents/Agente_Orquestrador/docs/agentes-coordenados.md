# Agentes coordenados

Os 6 especialistas são subworkflows independentes, chamados nas duas rodadas pelo mesmo contrato.

| Agente | Subworkflow no n8n | Referência |
|---|---|---|
| Arquiteto-Chefe | Agente IA 2 - Arquiteto-Chefe | — |
| Analista de Viabilidade Urbana | AI - 07 - ANALISTA DE VIABILIDADE URBANA | — |
| Engenheiro Estrutural | Agente 03 - Engenheiro Estrutural (V2 - 26-11) | — |
| Especialista em Sustentabilidade | especialista de sustentabilidade | — |
| Designer de Interiores | Design de interiores | — |
| Orçamentista | Smart Build - Orçamentista | Wanda |

## Observações

- Na versão atual **não há grafo de dependências**: os 6 agentes rodam juntos em cada rodada. A coordenação é feita pela ata.
- O Arquiteto-Chefe define partido arquitetônico, setorização e programa. Para as demais especialidades, consulte a documentação de cada agente.
- Agentes de apresentação: o Apresentador Final é um nó interno; o agente **Vision** (Agente de Apresentação) existe como subworkflow, mas não é chamado.
- Recomenda-se padronizar os nomes dos subworkflows e evitar versão no nome.
