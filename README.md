# NovaPay — Três Arquiteturas para Crescer 10× e Modelo de Custos na AWS conduzidos com Agentes de IA

**Papel:** Cloud Architect

Projeto prático baseado em um cenário real de fintech: três opções de arquitetura para uma plataforma de pagamentos,
implantada na minha própria conta AWS, crescer dez vezes, projetadas e com preço calculado dirigindo um time de agentes
de IA (Claude Code).

| (a) Manter o servidor legado, maior | (b) Aposentar: pagamentos serverless | (c) (b) + uma segunda região |
|---|---|---|
| ![a](design-a.png) | ![b](design-b.png) | ![c](design-c.png) |

## O problema
A CTO (a stakeholder neste cenário) esperava dez vezes mais lojistas e pediu opções com preço, num brief de uma página.
Todo repasse aos lojistas dependia de um único servidor legado: o núcleo serverless cresce sozinho, esse servidor não.

## O que eu fiz
- Transformei o brief da CTO numa spec no repositório, fiz o agente devolver as perguntas em aberto e escrevi
  checagens de "pronto quando" que eu conseguia conferir.
- Fiz de "leia o brief primeiro" uma regra do time no `CLAUDE.md`.
- Dirigi o agente `cloud-architect` para projetar e desenhar três opções como código, lado a lado, somente leitura.
- Dirigi o agente `cost-analyst` para colocar preço em cada opção no tamanho de hoje e em 10× com a AWS Price List,
  cada preço unitário com a fonte e cada premissa escrita; questionei um número e conferi eu mesmo.
- Escrevi um registro de decisão (ADR, status "proposed") e uma recomendação de uma página para a CTO.
- Transformei o procedimento numa skill reutilizável, a `/design-option`, e provei que ela se repete numa quarta opção.

## Resultados
| Opção | $/mês em 1× | $/mês em 10× | Do que abre mão |
|---|---|---|---|
| (a) Manter o servidor legado, maior | $48.63 | $466.66 | Continua a ser um ponto único de falha e, em 10×, a rodada de ~6 h termina depois do prazo das 22:00 |
| (b) Aposentar: pagamentos serverless | $46.88 | $460.87 | Exige código novo, com pagamentos em lotes e em paralelo, para cumprir o prazo das 22:00; continua numa só região |
| (c) (b) + uma segunda região | $49.07 | $482.74 | Custa mais ~$22/mês do que a (b) em 10×, exige o mesmo código novo e permissões e operação numa segunda região |

Preços de lista da AWS em eu-north-1 (segunda região provisória: eu-west-1), sem nível gratuito. Os valores em 10× são uma projeção a partir de uma amostra de 311 pagamentos, não uma medição.

- **Recomendação:** opção (b), aposentar o servidor legado e passar os pagamentos para serverless, porque elimina o ponto único de falha e é a mais barata em 10× ($460.87/mês, dentro do teto de $3.000), registada num ADR com o que abrimos mão; a decisão continua com a CTO.
- **Uma skill reutilizável:** a `/design-option` projeta, desenha, coloca preço em 1× e 10× e acrescenta uma opção nova
  ao registro de decisão, do mesmo jeito toda vez.

## Evidências
| O que mostra | Print |
|---|---|
| O brief e o "pronto quando" | ![brief](01-brief-pronto-quando.png) |
| A tabela de preços em 1× e 10× | ![preços](03-precos.png) |
| O registro de decisão | ![adr](04-adr.png) |
| A página única para a CTO | ![página](05-pagina-unica.png) |
| A skill | ![skill](06-skill.png) |

## Como funciona
1. O brief da CTO mora no repositório como uma spec, com checagens de "pronto quando".
2. Os agentes leem o brief primeiro (uma regra no `CLAUDE.md`), projetam, desenham e colocam preço, somente leitura.
3. Eu reviso cada plano, questiono os números e aprovo.
4. O registro de decisão e a página única vão para a CTO; o procedimento fica salvo como uma skill.

## O que eu aprendi
- **Projetar a partir de um brief escrito:** aprendi a importância de ter tudo por escrito. O brief guarda o que a CTO pediu, sem alterações, e a spec junta as respostas dela e define quando o trabalho está feito. Assim, qualquer pessoa pode conferir o desenho sem depender da memória de uma conversa.
- **Pôr preço em 1× e 10×:** o servidor legado era o maior risco, mas não o maior custo. Em 10×, as três opções ficam a ~$22/mês umas das outras e o que mais pesa é a Lambda da API, por isso a decisão foi sobre risco, não sobre preço.
- **Transformar um procedimento numa skill:** depois de funcionar uma vez, o processo ficou repetível. A `/design-option` avaliou uma quarta opção com os mesmos passos e o mesmo formato, sem eu ter de os explicar de novo.

## Tecnologias
AWS (Lambda, API Gateway, DynamoDB, EventBridge Scheduler, CloudFront, EC2, Price List) · Python `diagrams` ·
skills do Claude Code · agentes de IA · Git/GitHub

---
Jorge Roque Matias · https://www.linkedin.com/in/jorgermatias/

Construído na prática durante o AI Agents Bootcamp (The Cloud Bootcamp).
