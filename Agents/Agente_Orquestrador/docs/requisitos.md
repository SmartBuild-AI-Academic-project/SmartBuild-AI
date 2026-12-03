# Requisitos

## Requisitos funcionais

| ID | Requisito | Prioridade |
|---|---|---|
| RF01 | Receber o briefing pelo Chat Trigger. | Alta |
| RF02 | Decidir se o briefing atende ao mínimo (tipo de edificação, terreno ou área/ambientes e orçamento). | Crítica |
| RF03 | Perguntar ao cliente, em até 4 perguntas curtas, quando faltarem dados. | Alta |
| RF04 | Organizar o briefing em tópicos copiando números exatos. | Alta |
| RF05 | Acionar 6 especialistas na Rodada 1 com o contrato de 5 campos. | Crítica |
| RF06 | Reunir os pareceres da Rodada 1 em uma lista. | Alta |
| RF07 | Emitir ata diretiva (≤ 200 palavras) com síntese, conflitos e ordens. | Crítica |
| RF08 | Acionar os 6 especialistas na Rodada 2 com a ata como contexto. | Crítica |
| RF09 | Reunir os pareceres finais. | Alta |
| RF10 | Redigir o Estudo Preliminar em Markdown com as 6 seções. | Crítica |
| RF11 | Devolver o resultado ao chat. | Alta |

## Requisitos não funcionais

| ID | Requisito | Prioridade |
|---|---|---|
| RNF01 | Não inventar cifras, medidas ou parâmetros legais. | Crítica |
| RNF02 | Responder em português brasileiro. | Alta |
| RNF03 | Operar com modelo local de contexto reduzido (limites de tokens por etapa). | Alta |
| RNF04 | Tolerância a falha de um subworkflow sem interromper o fluxo. | Média |
| RNF05 | Arquitetura modular: um subworkflow por especialista. | Média |
| RNF06 | Confidencialidade dos dados do projeto e das credenciais. | Crítica |
| RNF07 | Formato fixo do estudo final. | Alta |
