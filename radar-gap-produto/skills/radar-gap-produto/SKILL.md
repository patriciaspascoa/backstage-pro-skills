---
name: radar-gap-produto
description: Skill para caçar gaps reais de mercado e gerar ideias de produto por nível de ticket (baixo, médio, alto), ancoradas em sinais que estão acontecendo agora no nicho do usuário, não em achismo. Use quando mencionar: gap de produto, radar de produto, ideia de produto, o que criar de produto, nível de ticket, produto pra vender, oportunidade de produto, o que está faltando no mercado, expandir portfólio.
---

# Radar de Gap de Produto

Skill de análise externa de mercado: mapeia dores recorrentes, formatos de oferta, faixas de preço observadas e lacunas de oportunidade no nicho informado. Não acessa nem cruza com portfólio, funil, BASE ou ofertas existentes da usuária.

## Ferramentas

- Apify (opcional, preferencial): actors de scraping de Instagram e TikTok para perfis, comentários e hashtags
- Extensão Claude para Chrome (opcional, fallback para Instagram)
- Busca web (fallback universal via newsletters e portais)

## Etapa 0 — coletar contexto

Se ainda não souber, pergunte antes de rodar a etapa 1:

- nicho
- público (quem é, faixa etária, momento de negócio)
- qual método de acesso a dados está disponível agora:
  a) Apify conectado (MCP configurado na sessão)
  b) Extensão Claude para Chrome com Instagram aberto e logado no navegador
  c) Nenhum dos dois, vou colar os dados manualmente

Guarde essas respostas e reaproveite nas próximas execuções dentro da mesma conversa, sem perguntar de novo.

## Etapa 1 — caça ao gap de mercado

Use o método informado pela usuária na Etapa 0:

- **Apify (a):** use os actors de scraping de Instagram e TikTok para coletar comentários, views e hooks reais de perfis e hashtags do nicho. Se a chamada ao Apify retornar erro ou timeout, informe à usuária e pergunte se quer tentar o método b ou c antes de continuar.
- **Chrome (b):** navegue pelos perfis grandes do nicho e leia comentários e legendas diretamente. Informe que a cobertura será menor que com Apify.
- **Manual (c):** use busca web em newsletters, portais e fóruns do nicho. Avise no início da entrega que a leitura de Instagram e TikTok ficou mais fraca por falta de scraping estruturado.

Em qualquer dos dois casos, procure sinais dos últimos 7 dias:

- reclamação repetida sobre ferramenta, método ou curso que já existe
- pergunta que se repete nos comentários de perfis grandes sem resposta satisfatória
- oferta saturada, todo mundo vendendo igual, enquanto uma fatia da demanda fica sem solução
- mudança de plataforma, ferramenta ou comportamento que abre brecha nova
- squeeze de preço, gente pagando caro por solução ruim ou sem opção no ticket que cabe no bolso dela

Ignorar gap genérico. O gap precisa ser nomeável, com gente reclamando ou perguntando sobre aquilo especificamente. Sem Apify, cada rodada é isolada e sem memória do que já apareceu antes, então trate a leitura de tendência como um retrato do dia, não como confirmação de que algo está subindo ao longo do tempo.

## Etapa 2 — entregar 6 ideias de produto

Ideias geradas a partir exclusivamente do que o mercado mostra. Não recomendar lançamento, sequência de produtos nem encaixe no negócio da usuária.

Baixo ticket (2): porta de entrada, prova de conceito, resolve algo pequeno de verdade.
Ticket médio (2): produto de transição, resolve uma dor específica de forma mais completa.
Ticket alto (2): mentoria, consultoria ou acompanhamento de alta transformação.

Formato de cada ideia:

- nome de trabalho
- dor ou gap exato que resolve, na linguagem real observada no mercado
- formato de entrega mais comum para esse tipo de solução no nicho
- esboço da oferta em 3 a 5 bullets
- faixa de preço observada no mercado para soluções equivalentes
- sinal de mercado que originou a ideia, com fonte ou link
- urgência observada: alta, média ou perene
- nível de evidência: forte (vários sinais convergentes com fonte), moderado (poucos sinais ou fonte única), fraco (hipótese, sinal isolado sem confirmação)

## Output

Após entregar as ideias na conversa, salvar o resultado em arquivo markdown.

**Onde salvar:**
- Na primeira vez que rodar, pergunte à usuária em qual pasta quer salvar os relatórios. Salve a resposta e reutilize nas próximas rodadas sem perguntar de novo.
- Sugestão de caminho padrão: uma pasta chamada `Laboratório de Produtos` dentro da pasta de projetos da usuária.
- Se a pasta não existir, crie antes de salvar.

**Nome do arquivo:** `radar-gap-produto-AAAA-MM-DD.md` com a data da rodada.

Ao final, informar o caminho completo do arquivo salvo.

## Regras

Nada de ideia genérica. Toda ideia ancorada em sinal real do nicho. Se não achar gap de verdade em algum nível de ticket, dizer isso com honestidade em vez de inventar.

Não acessar nem mencionar portfólio, funil, BASE, produtos existentes, preços próprios, ofertas futuras ou sequência de produtos da usuária. A avaliação de se uma oportunidade serve para o negócio dela é feita em etapa separada, depois que o radar estiver completo.

Não propor lançamento, escada de produtos, prioridade de oferta nem reposicionamento de nada que já existe.

*Base: radar de gap de mercado e ideias de produto por ticket*
