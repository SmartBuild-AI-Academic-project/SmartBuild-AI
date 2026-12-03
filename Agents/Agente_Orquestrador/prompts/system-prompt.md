# Prompts do Agente Orquestrador

Os prompts do sistema estão em arquivos `.txt`, prontos para copiar. Cada arquivo traz um cabeçalho (nó, modelo e observações) e, abaixo da linha de hífens, o conteúdo do campo.

| Arquivo | Nó do n8n | Conteúdo |
|---|---|---|
| [01-triador-sistema.txt](01-triador-sistema.txt) | Organizador de Briefing | Mensagem do sistema do Triador |
| [02-triador-texto-do-turno.txt](02-triador-texto-do-turno.txt) | Organizador de Briefing | Texto do turno (mensagem do cliente) |
| [03-contrato-rodada1.txt](03-contrato-rodada1.txt) | Edit Fields Rodada 1 | Objetivo e contexto enviados aos especialistas |
| [04-orquestrador-ata-sistema.txt](04-orquestrador-ata-sistema.txt) | Orquestrador - Ata R1 | Mensagem do sistema da ata |
| [05-orquestrador-ata-texto-do-turno.txt](05-orquestrador-ata-texto-do-turno.txt) | Orquestrador - Ata R1 | Briefing + pareceres da Rodada 1 |
| [06-contrato-rodada2.txt](06-contrato-rodada2.txt) | Edit Fields Rodada 2 | Objetivo e ata enviados aos especialistas |
| [07-apresentador-final-sistema.txt](07-apresentador-final-sistema.txt) | Apresentador Final | Mensagem do sistema do estudo final |
| [08-apresentador-final-texto-do-turno.txt](08-apresentador-final-texto-do-turno.txt) | Apresentador Final | Briefing + ata + pareceres finais |

## Notas

- Os textos do turno da ata e do Apresentador começam com `==` no n8n; a segunda `=` aparece como caractere literal no início do prompt.
- O Triador substitui o briefing original pelo resumo; os especialistas recebem apenas esse resumo (LC07).
- Os prompts internos de cada especialista ficam nos respectivos subworkflows.
