# Configuração técnica — Ollama + n8n

## Ambiente registrado do Agente 07

| Componente | Configuração conhecida |
|---|---|
| Sistema operacional | Windows |
| Hardware | AMD Ryzen 3 7320U |
| Memória RAM | 8 GB instalados; 5,74 GB utilizáveis informados |
| GPU | AMD Radeon 610M integrada |
| Armazenamento | SSD de 238 GB |
| Orquestração | n8n self-hosted |
| n8n | 2.48.6 |
| Node.js | 24.22.3 |
| npm | 11.19.1 |
| Executor local | Ollama |
| Ollama | 0.40.18 |
| Modelo | Qwen 2.5 3B (`qwen2.5:3b`) |
| Quantização | Q4_K_M |
| Tamanho aproximado | 1,9 GB |
| Contexto informado | 32.768 tokens |
| Endpoint configurado | `http://127.0.0.1:11434` |
| Docker | Não utilizado |

> Os dados acima correspondem ao ambiente de desenvolvimento do Agente 07 documentado anteriormente. Não confundir com outro computador ou instalação do n8n.

## Estrutura do workflow

- `When Executed by Another Workflow`: entrada preparada para receber dados de outro workflow.
- `When clicking 'Execute workflow'`: entrada de execução manual.
- `Edit Fields`: permite inserir e editar dados para testes manuais.
- `AI Agent`: recebe os dados e executa a análise.
- `Ollama Chat Model`: conecta o AI Agent ao modelo local.

As duas entradas convergem para o mesmo AI Agent.

## Configuração do AI Agent

| Parâmetro | Configuração documentada |
|---|---|
| User Message | `{{ JSON.stringify($json, null, 2) }}` |
| System Message | Fixed |
| Max Iterations | 3 |
| Require Specific Output Format | Desligado |
| Modelo conectado | Ollama Chat Model |

## Configuração do modelo

| Parâmetro | Configuração |
|---|---|
| Modelo | `qwen2.5:3b` |
| Temperature | 0.1 |
| Base URL | `http://127.0.0.1:11434` |

O endereço `127.0.0.1` foi o utilizado com sucesso na credencial do nó Ollama Chat Model. O endereço `localhost` não funcionou naquela configuração específica.

## Inicialização e verificação do Ollama

O Ollama foi instalado por meio do instalador para Windows. O caminho físico exato da instalação não foi registrado.

Comandos de consulta e administração:

```cmd
ollama --version
ollama list
```

Comando padrão para baixar o modelo, caso seja necessário instalá-lo novamente:

```cmd
ollama pull qwen2.5:3b
```

O registro confirma que o modelo estava instalado, mas não confirma que esse comando específico foi utilizado originalmente.

Comando interativo utilizado durante os testes:

```cmd
ollama run qwen2.5:3b
```

Verificação da API local utilizada durante o desenvolvimento:

```cmd
curl.exe http://localhost:11434/api/tags
```

O serviço Ollama pode permanecer em segundo plano no Windows. Não é necessário manter aberta a sessão interativa `ollama run` para o n8n utilizar a API, desde que o serviço esteja ativo.

## Instalação e execução do n8n

O n8n foi instalado globalmente por meio do npm, sem Docker.

Caminho global registrado:

```text
C:\Users\note9\AppData\Local\Author Software\nvm\installs\v24.22.3
```

Comandos úteis:

```cmd
node --version
npm --version
n8n --version
npm list -g --depth=0
```

Para iniciar o n8n:

```cmd
n8n
```

Os comandos são referências de consulta e operação; nem todos foram necessariamente executados durante a instalação original.

## Comunicação entre n8n e Ollama

O n8n envia a solicitação ao servidor local do Ollama pelo endpoint configurado. O Ollama processa a entrada com o Qwen 2.5 3B e devolve a resposta ao AI Agent.

## Observações de portabilidade

Ao importar o workflow em outro computador:
- Instalar Node.js, npm, n8n e Ollama.
- Baixar o modelo `qwen2.5:3b`.
- Confirmar que o serviço Ollama está ativo.
- Criar ou ajustar a credencial do Ollama no n8n.
- Configurar a Base URL de acordo com o computador de destino.
- Conferir as conexões dos nós e executar um teste pela entrada manual.

A exportação JSON não transfere automaticamente o modelo, o servidor Ollama ou as credenciais. Esses itens precisam ser preparados no ambiente de destino.
