# 🏗️ SmartBuild AI

> **Construindo ideias, conectando inteligências.**  
> Sistema acadêmico multiagente para apoiar o planejamento conceitual de um Centro Comunitário Sustentável.

## 📌 Sobre o projeto

O **SmartBuild AI** reúne agentes de Inteligência Artificial especializados em arquitetura, engenharia, sustentabilidade, orçamento e viabilidade urbana. A proposta é simular uma equipe multidisciplinar que analisa um briefing, produz pareceres técnicos e consolida recomendações para um estudo preliminar.

O projeto utiliza o **n8n** para automação dos fluxos e modelos de linguagem executados localmente por ferramentas como **LM Studio** e **Ollama**.

> **Atenção — estado da integração:** o repositório contém o workflow principal do Orquestrador e exportações de alguns agentes. Isso não significa que todos os oito agentes já estejam integrados e prontos para execução automática. As diferenças e pendências estão descritas em [Estado real da integração](#-estado-real-da-integração-e-pendências).

## 🎯 Objetivos

- Simular a colaboração de uma equipe multidisciplinar de agentes de IA.
- Automatizar a análise de briefings por meio de workflows n8n.
- Produzir pareceres especializados e consolidá-los em um estudo preliminar.
- Avaliar a comunicação entre agentes executados em ambientes locais.
- Considerar sustentabilidade, acessibilidade, conforto, funcionalidade e viabilidade econômica.

## 🤖 Equipe de agentes

| Nº | Agente | Responsabilidade |
|:--:|---|---|
| 01 | Orquestrador | Recebe o briefing, coordena as rodadas e consolida as respostas. |
| 02 | Arquiteto-Chefe | Planejamento arquitetônico e organização dos espaços. |
| 03 | Engenheiro Estrutural | Análise e recomendações estruturais. |
| 04 | Mayra — Designer de Interiores | Conforto, acessibilidade, mobiliário e organização dos ambientes internos. |
| 05 | Ultron — Especialista em Sustentabilidade | Estratégias ambientais e soluções sustentáveis. |
| 06 | Wanda — Orçamentista | Estimativas, análise e controle de custos. |
| 07 | Analista de Viabilidade Urbana | Análise do terreno e do contexto urbano. |
| 08 | Vision — Agente de Apresentação | Organização visual e apresentação dos resultados. |

**Observação:** na versão atual do workflow principal, o texto final é produzido pelo nó `Apresentador Final`, dentro do próprio Orquestrador. O subworkflow Vision (08) não é chamado pelo fluxo principal.

## 🧠 Como o sistema funciona

O workflow principal está em `Agents/Agente_Orquestrador/workflows/agente-orquestrador.json` e executa este processo:

1. **Entrada pelo chat:** o usuário envia o briefing pelo Chat Trigger do n8n.
2. **Triagem:** `Organizador de Briefing` verifica se há informações suficientes.
3. **Solicitação de dados:** se faltarem informações, o workflow retorna perguntas e encerra aquela execução. O usuário deve responder e enviar novamente o briefing completo.
4. **Rodada 1:** o Orquestrador encaminha o contrato de trabalho aos seis especialistas: Arquiteto-Chefe, Viabilidade Urbana, Engenheiro Estrutural, Sustentabilidade, Designer de Interiores e Orçamentista.
5. **Consolidação:** `Merge R1` e `Aggregate R1` reúnem os pareceres. `Orquestrador - Ata R1` identifica conflitos e registra orientações para revisão.
6. **Rodada 2:** os mesmos seis especialistas recebem o briefing e a ata diretiva para revisar seus pareceres.
7. **Resultado:** `Merge R2` e `Aggregate R2` reúnem as revisões. `Apresentador Final` redige o estudo preliminar e `Resposta Final Chat` devolve o conteúdo ao usuário.

```mermaid
flowchart TD
    A[Chat Trigger] --> B[Organizador de Briefing]
    B --> C{Faltam dados?}
    C -- Sim --> D[Responder Perguntas]
    C -- Não --> E[Preparar Rodada 1]
    E --> F[6 agentes especialistas]
    F --> G[Merge e Aggregate R1]
    G --> H[Orquestrador: ata diretiva]
    H --> I[Preparar Rodada 2]
    I --> J[Os mesmos 6 especialistas]
    J --> K[Merge e Aggregate R2]
    K --> L[Apresentador Final]
    L --> M[Resposta no Chat]
```

### Contrato de comunicação entre o Orquestrador e os especialistas

O workflow principal envia estes cinco campos a cada subworkflow:

| Campo | Finalidade |
|---|---|
| `project_id` | Identificador da sessão/projeto. |
| `rodada` | Rodada de análise (`1` ou `2`). |
| `objetivo_tarefa` | Instrução específica para o especialista naquela rodada. |
| `contexto_e_restricoes` | Briefing organizado e restrições do projeto. |
| `pareceres_anteriores` | Contexto anterior; na segunda rodada contém a ata diretiva. |

Cada subworkflow especialista precisa retornar um item com o campo **`output`** contendo o parecer em texto. Se o nome ou formato do campo for diferente, será necessário ajustar o workflow principal.

## 🧰 Tecnologias

| Tecnologia | Uso |
|---|---|
| n8n | Execução e integração dos workflows. |
| LM Studio | Servidor local de modelos compatíveis com API OpenAI. |
| Ollama | Execução local de modelos em alguns ambientes dos agentes. |
| Gemma / Qwen | Modelos de linguagem documentados nos ambientes do projeto. |
| Node.js e npm | Ambiente para instalação e execução do n8n. |
| Git e GitHub | Versionamento e colaboração. |

Cada integrante deve utilizar as versões e o modelo documentados para o seu agente. **Não presuma que todos os agentes usam o mesmo modelo, endpoint ou computador.**

## ⚙️ Como preparar o ambiente

### 1. Pré-requisitos

Em cada computador que hospedará um n8n/agente:

- Windows, Linux ou macOS compatível.
- Node.js e npm instalados.
- n8n instalado e iniciado.
- LM Studio ou Ollama, conforme a configuração do agente.
- Modelo de linguagem baixado e disponível no servidor local.
- Credencial de modelo configurada no n8n.

### 2. Clonar o repositório

```bash
git clone URL_DO_REPOSITORIO
cd SmartBuild-AI
```

Substitua `URL_DO_REPOSITORIO` pelo endereço real do repositório. O nome da pasta criada pode variar conforme o GitHub.

### 3. Iniciar o servidor de modelo

**Se o agente utiliza LM Studio:**

1. Abra o LM Studio.
2. Carregue o modelo indicado na documentação daquele agente.
3. Inicie o servidor local pela área de servidor/API.
4. Confira o endereço e a porta exibidos pelo LM Studio.

**Se o agente utiliza Ollama:**

1. Inicie o serviço Ollama.
2. Confira os modelos instalados:

```cmd
ollama list
```

3. Baixe o modelo indicado na documentação do agente, se ainda não estiver instalado. Exemplo documentado para o Agente 07:

```cmd
ollama pull qwen2.5:3b
```

Não instale um modelo de exemplo sem antes conferir a documentação do agente responsável.

### 4. Iniciar o n8n

No terminal/CMD:

```cmd
node --version
npm --version
n8n --version
n8n
```

Depois, abra no navegador:

```text
http://localhost:5678
```

Se o n8n já estiver instalado e configurado, não é necessário reinstalá-lo a cada execução. Mantenha o terminal do n8n aberto enquanto estiver utilizando a instância.

### 5. Configurar a credencial do modelo

No n8n, abra **Credentials** e crie ou selecione a credencial compatível com o nó de modelo utilizado pelo workflow.

- Para LM Studio, utilize o endpoint OpenAI-compatible informado pelo servidor, por exemplo `http://127.0.0.1:1234/v1` quando n8n e LM Studio estiverem na mesma máquina.
- Para Ollama, utilize a URL do serviço Ollama, por exemplo `http://127.0.0.1:11434` quando ambos estiverem na mesma máquina.
- Se o modelo estiver em outro computador, `127.0.0.1` não serve para acessar esse computador: é necessário configurar endereço de rede alcançável e conectividade segura.

Os endpoints acima são exemplos presentes na documentação do projeto, não valores universais. Confira a configuração real do computador e do agente. Não publique chaves, tokens ou credenciais.

## 🚀 Como importar e executar os agentes

### A. Importar os workflows individuais

1. Inicie o n8n no computador que hospedará o workflow.
2. No n8n, use a opção de importar workflow a partir de arquivo.
3. Selecione o JSON de exportação do agente correspondente, quando existir.
4. Abra o workflow importado e configure a credencial do modelo nos nós de LLM.
5. Confira o endpoint, o nome do modelo e os parâmetros conforme a documentação daquele agente.
6. Salve o workflow.
7. Execute um teste individual usando a entrada manual disponível ou o gatilho `When Executed by Another Workflow` com os cinco campos do contrato.
8. Confirme que a saída contém `output` em texto.

### B. Importar o Orquestrador (workflow principal)

1. No n8n que será responsável pelo fluxo principal, importe:
   `Agents/Agente_Orquestrador/workflows/agente-orquestrador.json`.
2. Abra os três nós de modelo: `LLM Triador`, `LLM Orquestrador` e `LLM Apresentador`.
3. Selecione/configure a credencial correta em cada nó. O JSON não leva as credenciais junto.
4. Abra os seis nós `Execute Workflow` da Rodada 1 e os seis da Rodada 2.
5. Confira se cada nó aponta para o subworkflow correto existente **na mesma instância n8n**. Os IDs gravados no JSON pertencem ao ambiente em que o workflow foi exportado e podem não existir em uma instalação nova.
6. Confira se os seis subworkflows aceitam os cinco campos do contrato e devolvem `output`.
7. Salve e ative o workflow principal, se a versão do n8n exigir ativação para disponibilizar o Chat Trigger.
8. Abra o chat do workflow e envie um briefing de teste.

**Importante:** importar o JSON do Orquestrador não importa automaticamente os seis subworkflows nem configura credenciais, modelos ou servidores locais.

### C. Testar o fluxo completo

Faça primeiro um teste com briefing completo e informações fictícias. Verifique no histórico de execução do n8n:

- Se a triagem foi concluída corretamente.
- Se os seis especialistas foram chamados na Rodada 1.
- Se cada chamada retornou `output`.
- Se a ata diretiva foi produzida.
- Se os seis especialistas foram chamados na Rodada 2.
- Se o estudo preliminar foi devolvido no chat.

Depois, teste um briefing incompleto para confirmar que o Orquestrador solicita os dados que faltam em vez de iniciar as rodadas.

## 🌐 Atenção: agentes em computadores e redes diferentes

A equipe documentou uma organização em que cada integrante pode executar seu próprio n8n em um computador separado. **O workflow principal atualmente exportado não faz chamadas HTTP para n8n remotos.** Ele utiliza `Execute Workflow` com IDs de workflows, mecanismo que chama subworkflows cadastrados na própria instância n8n.

Portanto, se os especialistas permanecerem em instâncias n8n separadas e redes diferentes, o workflow principal **não conseguirá acioná-los automaticamente apenas com os IDs atuais**.

Para manter a arquitetura distribuída, será necessário implementar e testar uma camada de comunicação entre instâncias, por exemplo:

1. Cada agente disponibiliza um endpoint de entrada apropriado (como Webhook) na sua instância.
2. O computador do Orquestrador consegue alcançar esses endpoints pela rede, VPN ou infraestrutura de acesso remoto configurada.
3. O Orquestrador envia os cinco campos do contrato por requisição HTTP.
4. Cada agente processa a solicitação e devolve uma resposta padronizada com `output`.
5. O Orquestrador trata autenticação, timeout, falhas, tentativas e respostas ausentes.

Essa comunicação distribuída é uma **adaptação necessária**, não uma funcionalidade comprovada pelo JSON atual. Não exponha diretamente instâncias n8n à internet sem autenticação, controle de acesso e configuração de segurança adequados.

## 📁 Estrutura do repositório

```text
SmartBuild-AI/
├── Agents/
│   ├── Agente_Orquestrador/
│   │   ├── workflows/
│   │   │   └── agente-orquestrador.json
│   │   ├── prompts/
│   │   ├── docs/
│   │   ├── tests/
│   │   └── examples/
│   ├── Agente_02_Arquiteto_Chefe/
│   ├── Agente_03_Engenheiro_Estrutural/
│   ├── Agente_04_Designer_de_Interiores/
│   ├── Agente_05_Especialista_em_Sustentabilidade/
│   ├── Agente_06_Orçamentista/
│   ├── Agente_07_Analista_de_viabilidade_urbana/
│   └── Agente _08_Agente_de_Apresentações/
├── README.md
└── .gitignore
```

Os diretórios contêm documentações, prompts, testes e, em alguns casos, exportações JSON. Consulte a pasta de cada agente para identificar os arquivos realmente disponíveis.

## 🔎 Estado real da integração e pendências

Com base nos arquivos presentes neste repositório:

| Agente | Exportação JSON de workflow encontrada | Observação |
|---|:---:|---|
| Orquestrador (01) | Sim | Workflow principal em `Agente_Orquestrador/workflows/`. |
| Arquiteto-Chefe (02) | Sim | Exportação em `Documentacao_Agente_02/`. |
| Engenheiro Estrutural (03) | Sim | Exportação JSON na pasta do agente. |
| Mayra (04) | Sim | Exportação JSON na pasta do agente. |
| Ultron (05) | Sim | Exportação JSON na pasta do agente. |
| Wanda (06) | Sim | Há documentação e exemplos; o workflow descrito está marcado como proposto. |
| Analista de Viabilidade Urbana (07) | Sim | Exportação JSON na pasta do agente. |
| Vision (08) | Sim | Na pasta Workflows. |

Antes de considerar o sistema completo, a equipe precisa:

- [ ] Exportar/adicionar o workflow executável da Wanda (06), se já estiver implementado.
- [ ] Confirmar se Vision (08) será integrado ao fluxo ou permanecerá como agente independente.
- [ ] Corrigir ou substituir os IDs de subworkflows do Orquestrador no ambiente de destino.
- [ ] Definir se todos os subworkflows ficarão na mesma instância n8n ou se será implementada comunicação HTTP entre instâncias.
- [ ] Padronizar o contrato de entrada e saída dos seis especialistas.
- [ ] Testar falhas, timeouts e respostas ausentes.
- [ ] Executar e registrar testes reais de ponta a ponta.

## 🔐 Segurança e boas práticas

- Não versionar senhas, tokens, chaves de API ou arquivos `.env` com segredos.
- Utilizar credenciais protegidas do n8n.
- Não expor endpoints de Webhook sem autenticação e controle de acesso.
- Validar as respostas dos agentes antes de utilizá-las como decisões de projeto.
- Registrar mudanças nos prompts e workflows.
- Manter cópias de segurança dos JSON antes de alterações.

## 👥 Equipe de desenvolvimento

| Nº | Integrante |
|:--:|---|
| 01 | Barbara Ingrid Santos da Silva |
| 02 | Lucas Matos de Arruda Silva |
| 03 | Cauany Maria da Silva |
| 04 | Pedro Victor Andrade Palmeira |
| 05 | Eduardo Santos Alves Castro |
| 06 | Arthur Miguel Gomes do Espírito Santo |
| 07 | Carlos Eduardo da Silva Santos |

## 🎓 Contexto acadêmico

O SmartBuild AI tem finalidade acadêmica e experimental. As respostas geradas servem como apoio ao planejamento conceitual e não substituem projetos, cálculos, laudos ou avaliações de profissionais habilitados.

---

<p align="center">
  <strong>SMARTBUILD AI</strong><br>
  Construindo ideias com inteligência artificial.
</p>
