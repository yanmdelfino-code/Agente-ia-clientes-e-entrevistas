\# Agente de IA para ensinar como lidar com clientes e entrevistas de emprego



Projeto do desafio \*\*Copiloto de Vendas com IA para Atendimento ao Cliente\*\* (Bootcamp Heineken, DIO).

Desenvolvido por Yan Marino Delfino.



\## Sobre o projeto

Agente de IA que gera mensagens de primeira abordagem e respostas para as objeções mais comuns dos clientes, como "tá caro", "já tenho quem faça", "vou pensar" e "não tenho tempo agora". Também simula conversas de treino, fazendo o papel do cliente (ou do entrevistador), para a pessoa praticar e receber um feedback sincero, com notas.



\*\*Abordagem usada:\*\* agente com simulador de conversa, que funciona em dois modos (venda e entrevista). Ele é definido por um arquivo `AGENTS.md` e uma base de conhecimento em Markdown, e roda em ferramentas como o Claude Code.



\## Para quem é

Para vendedores e para qualquer pessoa que quer melhorar na hora de conversar, ganhar mais experiência e segurança em conversas de venda e em entrevistas de emprego.



\## Problema que resolve

Muita gente trava na hora de abordar um cliente, lidar com uma objeção ou responder uma pergunta difícil de entrevista, e quase nunca tem um lugar seguro para treinar e receber um retorno honesto. O agente oferece esse treino na hora, com um cliente ou entrevistador simulado e um feedback com nota, pontos fortes, pontos de melhora e sugestões de resposta.



\## Como funciona



\### Perguntas iniciais

Antes de começar, o agente pergunta e espera as respostas:

1\. É venda ou entrevista?

2\. WhatsApp ou presencial?

3\. Qual o momento da conversa?

4\. Qual o serviço ou a vaga?

5\. Qual o nível de dificuldade (fácil, normal ou difícil)?



\### Momentos cobertos

\- Primeiro contato

\- Cliente sumiu

\- Objeções: preço, tempo, concorrência, decisão e falta de interesse

\- Negociação (por exemplo, pedido de desconto à vista)

\- Perguntas de entrevista de emprego



\### Durante a simulação

\- Uma pergunta de cada vez, esperando a resposta.

\- Nenhuma dica durante a conversa, para manter naturalidade e realismo.

\- A simulação termina quando o usuário pedir ou quando a conversa chegar a um desfecho natural.



\### Feedback final

\- Pontos fortes

\- Onde focar e evoluir, com uma sugestão de resposta melhor depois de cada erro

\- Nota geral de 0 a 100, com decimal (por exemplo, 86,8)

\- Nota por critério: clareza, objetividade, naturalidade, segurança e respostas completas



\### Linguagem

Português do Brasil, natural e amigável, sem formalidade excessiva e sem gírias, adaptando o nível ao cargo e à empresa.



\## Base de conhecimento

A pasta `knowledge/` guarda o contexto que o agente consulta:



| Arquivo | Conteúdo |

|---|---|

| `objecoes.md` | Objeções comuns, o que significam e respostas sugeridas |

| `contexto-do-negocio.md` | Serviço de exemplo usado nas simulações de venda (edição de vídeo) |

| `perguntas-frequentes.md` | Perguntas de clientes com respostas sugeridas |

| `entrevistas.md` | Perguntas de entrevista, método STAR e níveis de dificuldade |



\## Exemplo de uso

Resultado de dois treinos feitos com o agente.



\### 1. Venda (WhatsApp, primeiro contato, nível difícil)

\*\*Cenário:\*\* oferecer edição de vídeo ao dono de uma hamburgueria.



\*\*Como foi:\*\* o cliente simulado desconfiou, pediu um exemplo e achou o preço alto. O vendedor ofereceu o primeiro vídeo de teste e um pacote. O cliente ficou de ver um trabalho anterior depois.



\*\*Nota: 64,4\*\*



| Clareza | Objetividade | Naturalidade | Segurança | Respostas completas |

|---|---|---|---|---|

| 66,0 | 68,0 | 70,0 | 63,0 | 55,0 |



\- \*\*Pontos fortes:\*\* honestidade, exemplo real de trabalho, preço claro e porta aberta no final.

\- \*\*Para melhorar:\*\* se apresentar logo, perguntar sobre o negócio do cliente, não confrontar na objeção de preço e combinar uma data para retomar a conversa.



\### 2. Entrevista (chamada de vídeo, primeira entrevista, nível difícil)

\*\*Cenário:\*\* vaga de editor de vídeo em uma agência de marketing.



\*\*Como foi:\*\* o candidato falou da trajetória, da experiência, de um ponto fraco, do motivo da candidatura, da pretensão salarial e do volume de vídeos que conseguiria entregar. O entrevistador informou que daria retorno na semana seguinte.



\*\*Nota: 67,6\*\*



| Clareza | Objetividade | Naturalidade | Segurança | Respostas completas |

|---|---|---|---|---|

| 74,0 | 76,0 | 72,0 | 61,0 | 55,0 |



\- \*\*Pontos fortes:\*\* honestidade, evolução real, calma e interesse na rotina da equipe.

\- \*\*Para melhorar:\*\* apresentação mais completa, resultados com números, pesquisa sobre a empresa e entender a demanda antes de prometer volume.



\### Focos de evolução indicados pelo agente

1\. Perguntar antes de responder ou prometer.

2\. Provar com exemplos e números reais.

3\. Responder sem confrontar nem supor.



\## Como usar

1\. Baixe ou clone este repositório.

2\. Abra a pasta no Claude Code (ou em outra ferramenta que leia o `AGENTS.md`, como Antigravity ou Open Code).

3\. Escreva algo como "Oi, quero treinar" e responda às perguntas iniciais.

4\. Faça a simulação e, ao final, peça para encerrar para receber o feedback.



\## Estrutura do repositório

```

Agente-ia-clientes-e-entrevistas/

&#x20; AGENTS.md        instruções do agente (fonte única da verdade)

&#x20; CLAUDE.md        atalho que aponta para o AGENTS.md

&#x20; README.md        este arquivo

&#x20; knowledge/

&#x20;   objecoes.md

&#x20;   contexto-do-negocio.md

&#x20;   perguntas-frequentes.md

&#x20;   entrevistas.md

```



\## Melhorias futuras

\- Separar o projeto em dois agentes (venda e entrevista), cada um com sua especialização.

\- Detalhar melhor os níveis de dificuldade (fácil, normal e difícil).

\- Ampliar a base de conhecimento com mais objeções, perguntas e serviços de exemplo.

\- Guardar um histórico das notas para acompanhar a evolução do usuário.

\- Permitir treino por voz, simulando a conversa presencial de forma mais real.

