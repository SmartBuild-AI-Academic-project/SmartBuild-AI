# Estrutura do repositório

```text
Agente_Orquestrador/
├── README.md
├── CHANGELOG.md
├── docs/
│   ├── requisitos.md
│   ├── regras-de-negocio.md
│   ├── arquitetura.md
│   ├── fluxo-de-rodadas.md
│   ├── agentes-coordenados.md
│   ├── entrada-e-saida.md
│   ├── memoria-e-estado.md
│   ├── integracoes.md
│   ├── seguranca.md
│   ├── limitacoes-conhecidas.md
│   ├── indicadores.md
│   ├── roadmap.md
│   └── estrutura-repositorio.md
├── prompts/
│   ├── system-prompt.md
│   ├── 01-triador-sistema.txt
│   ├── 02-triador-texto-do-turno.txt
│   ├── 03-contrato-rodada1.txt
│   ├── 04-orquestrador-ata-sistema.txt
│   ├── 05-orquestrador-ata-texto-do-turno.txt
│   ├── 06-contrato-rodada2.txt
│   ├── 07-apresentador-final-sistema.txt
│   └── 08-apresentador-final-texto-do-turno.txt
├── workflows/
│   ├── workflow-n8n.md
│   └── agente-orquestrador.json
├── tests/
│   ├── README.md
│   ├── casos-de-teste.md
│   ├── resultados.md
│   ├── prompts-consolidados.txt
│   ├── saidas-consolidadas.txt
│   ├── casos/        (CT01.md ... CT12.md)
│   ├── prompts/      (CTxx_mensagemN.txt)
│   └── saidas/       (CTxx_saida-simulada.txt)
└── examples/
    ├── entrada.json
    ├── contrato-rodada1.json
    ├── contrato-rodada2.json
    └── saida-chat.json
```

Não incluir credenciais nem dados reais de clientes.
