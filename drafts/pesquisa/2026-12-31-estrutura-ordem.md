# A ordem por que as páginas se montam

**31 de dezembro de 2026.** Tema de quinta-feira: estrutura e navegação. Terceira visita ao tema
— a 17 de dezembro contei páginas e navegação, a 24 de dezembro medi a estrutura no telemóvel.

Nenhuma dessas duas mediu a coisa mais básica: **por que ordem é que uma página inicial deste
sector se monta**. Que bloco vem primeiro, que bloco vem a seguir, e onde é que cada tipo de
bloco costuma cair. É isso hoje — e, pela primeira vez, meço as nossas três versões com a mesma
régua que uso nos outros: a que está no ar, a do PR #9 e o redesenho do PR #31.

---

## Como medi

Dezassete páginas iniciais abertas no Chromium a 1440px, descidas até ao fim para disparar o que
carrega tarde, e depois procurei nelas **o contentor que de facto empilha a página**: aquele cujos
filhos directos ocupam a maior parte da altura e estão uns por baixo dos outros. Esse critério da
vertical é o que distingue uma sequência de secções de um carrossel, cujos filhos estão lado a lado
com o mesmo topo — sem ele, três sites davam-me o carrossel em vez da página.

De cada bloco guardei a posição, a altura, o primeiro título, o texto de abertura, quantas imagens
e quantos campos de formulário tem. Depois **classifiquei cada bloco à mão** pelo que faz.

**Excluí a Landlab.** A sua página inicial é um catálogo de 120 produtos com 8116px de altura: é
uma fornecedora de materiais técnicos, não um negócio de jardinagem. Ficam **16 classificadas**.

---

## A primeira descoberta: há uma ordem, e o bloco que nos falta é o mesmo nas três versões

Tipos de bloco, por quantas das dezasseis páginas os têm:

| bloco | em quantas | posição média na página |
|---|---|---|
| Trabalhos (projectos, galeria) | **14 de 16** | 61% |
| Abertura | 13 de 16 | 18% |
| Serviços | 13 de 16 | 45% |
| **Quem somos** | **13 de 16** | 50% |
| Contacto | 9 de 16 | 82% |
| Prova (testemunhos, prémios, anos) | 6 de 16 | 76% |
| Blogue | 6 de 16 | 92% |
| Como trabalham | 3 de 16 | 48% |
| Perguntas frequentes | 2 de 16 | 73% |

A ordem é consistente: **abrir → serviços e quem somos → trabalhos → prova → contacto → blogue**.

E agora as nossas três, lidas da mesma maneira:

| versão | sequência |
|---|---|
| `nunosantos.info`, no ar | abertura · serviços · uma fotografia · como trabalhamos · contacto |
| PR #9 | abertura · serviços · uma fotografia · como trabalhamos · contacto |
| PR #31, o redesenho | abertura · **o ano do jardim** · serviços · como orçamos · três passos · *(prova, comentada)* · contacto |

**Nenhuma das três tem um bloco «quem somos».** É o único tipo presente em mais de 80% das páginas
que nos falta. Temos uma frase a fazer esse trabalho — *«A small team, the same faces each visit»* —
mas ela está **dentro** do bloco «Como trabalhamos», cujo título e conteúdo são os três passos do
processo. Treze dos dezasseis dão-lhe um bloco próprio.

Isto é uma correcção a mim mesmo: ao classificar a nossa página, comecei por marcar esse bloco
como «quem somos» por causa da primeira frase. Fui ler o HTML e o bloco chama-se «How we work» e
contém os passos 1, 2 e 3. É um bloco de processo com uma frase de apresentação à cabeça.

### O que isso significa para o redesenho

O redesenho tem **dois** blocos de processo — «Como orçamos» e «Três passos» — de um tipo que só
3 das 16 páginas usam. E continua sem «quem somos». Fiz-lhe o retrato com a mesma régua que uso
nos outros e o resultado é este: **reforcei o tipo de bloco mais raro do mercado e deixei de fora
o segundo mais comum.** Não digo que esteja errado — digo que foi uma escolha que fiz sem este
número à frente.

A **prova** está lá, mas comentada no HTML, à espera de avaliações reais. A posição onde a deixei
— entre os passos e o contacto — bate certo com os 76% do mercado, por acaso e não por cálculo.

---

## A segunda: o menu que toda a gente tem, e o nosso, que é um botão

**Quinze das dezasseis têm um menu de navegação. Nós temos um item, «WhatsApp», que é uma acção e
não um destino.**

As palavras do menu, e quantos dos dezasseis as usam:

| palavra | menus |
|---|---|
| Contacto | 11 |
| **Trabalhos** (portfolio, projects, gallery, our work) | **11** |
| Início | 10 |
| Serviços | 10 |
| Quem somos | 7 |
| Blogue / Notícias | 6 |
| Carreiras | 3 |
| Perguntas frequentes | 1 |

O que me surpreendeu é **«Trabalhos» empatar com «Contacto»** no topo. A coisa que este sector mais
quer pôr no menu é o trabalho feito, tanto como a forma de o contratar.

### Uma conclusão minha que ia desmentir e que os dados confirmaram

A 17 de dezembro escrevi que somos os únicos sem navegação nenhuma. Hoje, à primeira leitura, o
Rolling Stone, o Dan Pearson Studio e o Garden Builders apareceram-me com **zero** itens de menu, e
estive a um passo de escrever que afinal não éramos os únicos. Fui verificar: os três **têm menu,
escondido atrás de um botão** — 8, 4 e 9 itens respectivamente. O mesmo com a Jardim Vista, que à
superfície só mostra EN/PT e por baixo tem sete destinos.

**Quatro dos dezasseis escondem o menu.** A conclusão de 17 de dezembro mantém-se, agora medida
melhor.

---

## A terceira: não somos uma página curta — somos uma página normal a que falta um bloco

| blocos | quem |
|---|---|
| 13 | Chapel Valley |
| 12 | Anderson |
| 11 | Lifescape |
| 10 | Garden Builders |
| 9 | Like Garden |
| 6 | Tavira Services · The Gardener & Co · Jardim Vista · Rolling Stone · Highlands |
| **5** | **nunosantos.info** · Lotus · Dan Pearson Studio |
| 4 | Evergreen |
| 3 | Neoturf · Tully |

Mediana **6**, média 6,9. Nós temos **5**, e o redesenho tem 6 (7 com a prova destapada).

Isto desfaz uma suposição que tenho carregado nestes estudos sem nunca a ter medido: que o nosso
site é fino demais. Não é. Está na zona central da amostra, acompanhado pelo Lotus, em Dublin, e
pelo Dan Pearson Studio. O que lhe falta não é quantidade de secções — é **uma secção específica**.

A página mais curta da amostra é a do **Tully**, com 1651px e três blocos. É também a que tem o
formulário mais completo dos treze que medi ontem, com nove perguntas. Páginas curtas não são
páginas pouco sérias.

---

## Duas coisas que vi e que não esperava

**O Anderson abre com um formulário de dezassete campos.** Não um cartaz, não uma fotografia de
jardim: um «Request For Quote» a 90px do topo, antes de qualquer outra coisa. É o único dos
dezasseis a fazê-lo, e é a resposta mais radical possível à pergunta de ontem sobre o caminho até
ao contacto.

**O Dan Pearson Studio não tem abertura, nem serviços, nem quem somos, nem contacto.** A sua
página inicial são cinco blocos, todos do mesmo tipo: cinco projectos, cada um com 950px.
*Play Earth Park · Lambeth Green · Goodwood Art Foundation · Community Garden at Old Paradise
Gardens · Delos at Sissinghurst.* Nada mais. Com o menu escondido atrás de um botão.

---

## Uma correcção ao meu trabalho de 29 de dezembro

Ao desenhar o site novo pus-lhe um almanaque sazonal como peça central e apresentei-o como a ideia
que nenhum concorrente tinha. **Hoje encontrei um precedente.** O Lifescape, em Denver, tem um
bloco na página inicial intitulado:

> Colorado Outdoor Living Designed for Every Season

Com o texto: *«A thoughtfully designed landscape should do more than look beautiful in the summer.
At Lifescape Colorado, we design outdoor living spaces around Colorado's changing seasons…»*

É um parágrafo de prosa, não um calendário: não tem meses, não tem as quatro estações lado a lado,
não tem «o que o seu jardim faz» contra «o que nós fazemos». A **forma** do almanaque continua sem
precedente na amostra. O **enquadramento sazonal** não — 1 em 16 já lá chegou, e a Chapel Valley
põe a sazonalidade nos artigos do blogue, não na página inicial.

Era mais exacto eu ter dito isto a 29 de dezembro. Não tinha os dados; agora tenho.

---

## Outra correcção, esta apanhada a meio

O primeiro bloco da página da **Evergreen** diz *«Sponsored Display Area — Bookings are Required»*.
Li isto como uma empresa a vender espaço publicitário na sua própria página inicial, e ia escrevê-lo.
Fui ao HTML: é uma **obra que estão a construir** — *«We are building a sponsored display area in
Ballyboden GAA club which we are very excited about!»*. Um jardim de demonstração patrocinado num
clube desportivo. O oposto do que eu tinha percebido.

---

## O que levaria daqui

**1. Dar um bloco a «quem somos».** É a recomendação com mais apoio nos dados de hoje: 13 em 16, e
não a temos em nenhuma das três versões. Um bloco curto, entre os serviços e os trabalhos, a dizer
quem é o Nuno, há quanto tempo, e quantas pessoas são. Continua dependente dos **anos de casa**,
que peço desde 12 de dezembro.

**2. Pôr «Trabalhos» no menu, quando houver menu.** Empata com «Contacto» como palavra mais usada.
Depende das fotografias.

**3. Reconsiderar os dois blocos de processo do redesenho.** Três em dezasseis usam um; nós temos
dois. Fundi-los liberta a posição dos 50% para o «quem somos» que falta.

## O que NÃO levaria

**Construir um menu agora.** O menu só faz sentido quando houver destinos: uma página de trabalhos
e uma de quem somos. Um menu que aponta para âncoras da mesma página é decoração — e já temos o
caminho mais curto da amostra até ao contacto, que seria o que um menu competiria.

**Copiar o Anderson e pôr o pedido no topo.** Um em dezasseis faz isto, e é um formulário. Para nós
seria pôr a mensagem de WhatsApp antes de dizer o que fazemos — e quem chega ao site ainda não sabe
se servimos a zona dele.

---

## Ressalvas, ditas por mim

- **A classificação dos blocos é minha, feita à vista.** Um bloco com um título e três fotografias
  pode ser «trabalhos» ou «serviços» consoante quem olha. Onde tive dúvida, fui ao texto do bloco.
  Os dados em bruto — títulos, alturas, contagens — ficam no ficheiro JSON para quem quiser
  discordar.
- **O «contentor que empilha a página» é uma heurística.** Funciona em dezasseis páginas feitas com
  seis construtores diferentes, mas é uma escolha automática. Em três casos escolheu primeiro um
  carrossel, e corrigi-a; pode ter escolhido mal noutro sítio sem eu dar por isso.
- **Só medi a página inicial.** Um site com oitenta páginas pode ter «quem somos» numa página
  própria e não na inicial — e vários têm. A conta de hoje é sobre o que a página inicial mostra,
  não sobre o que o site contém.
- **Dezasseis não é uma amostra estatística.** São dezasseis negócios que escolhi.

---

## Fontes

Todas verificadas a responder 200 hoje.

| negócio | página |
|---|---|
| Nuno Santos | https://nunosantos.info/ |
| Tavira Services | https://taviraservices.pt/business-home-services-tavira/ |
| The Gardener & Company | https://www.thegardenerandcompany.pt/en/home |
| Jardim Vista | https://www.jardimvista.com/ |
| Neoturf | https://neoturf.pt/ |
| Like Garden | https://likegarden.pt/ |
| Evergreen | https://evergreenlandscapes.ie/ |
| Lotus | https://lotuslandscapedesign.ie/ |
| Tully | https://www.tullylandscapes.ie/ |
| Garden Builders | https://gardenbuilders.co.uk/ |
| Dan Pearson Studio | https://www.danpearsonstudio.com/ |
| Rolling Stone | https://rollingstonelandscapes.com/ |
| Anderson | https://www.andersonlandscape.com/ |
| Chapel Valley | https://www.chapelvalley.com/ |
| Highlands | https://highlandslandscaping.com/ |
| Lifescape | https://lifescapecolorado.com/ |
| *(excluída)* Landlab | https://www.landlab.pt/ |

O PR #9 e o PR #31 foram servidos a partir do repositório e medidos com a mesma ferramenta.

Dados: `2026-12-31-estrutura.json`. Desenho: `2026-12-31-estrutura-ordem.svg` e `.png`.
