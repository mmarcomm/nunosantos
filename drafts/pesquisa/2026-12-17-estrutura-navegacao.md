# Estrutura e navegação

Pesquisa do dia — quinta-feira, 17 de dezembro de 2026. Tema da rotação: estrutura e
navegação — uma página ou muitas, páginas de serviço, o que põem no menu.

Continuação de [`estudo-referencias.md`](estudo-referencias.md), que separou os sites em
duas escolas mas não contou páginas nem menus, e de
[`2026-12-11-seo-local.md`](2026-12-11-seo-local.md), de onde vem a pergunta de hoje:
páginas por localidade servem para alguma coisa?

![Uma página, nenhum menu](2026-12-17-estrutura-navegacao.png)

---

## A descoberta do dia: o concorrente já construiu a estrutura — e deixou o nosso canto vazio

A **Tavira Services** é a concorrente mais directa que temos: trabalha em Tavira, Cabanas,
Santa Luzia e Conceição, e dirige-se aos mesmos proprietários estrangeiros.

Li-lhes o sitemap. Tem **98 páginas**, e **77 são artigos com o nome de uma terra no
endereço**, em duas línguas:

| categoria | inglês | português |
|---|---|---|
| limpezas | 11 | 11 |
| canalizadores | 11 | 9 |
| reparações | 8 | 8 |
| pinturas | 6 | 6 |
| piscinas | 3 | 3 |
| **jardins** | **0** | **0** |

Quarenta artigos em inglês, trinta e sete em português, cinco categorias — e **nem um
sobre jardins**. O mais próximo está arquivado em canalizações:
`/articles/plumbing/garden-irrigation-spring-check-algarve/`.

São títulos como `house-cleaning-prices-tavira-2026`,
`cleaning-cabanas-conceicao-santo-estevao`, `end-of-season-deep-clean-holiday-let-tavira`.
Preço, terra, ano. É exactamente a máquina que descrevi a 11 de dezembro a propósito do
SEO local, montada por alguém a quinze quilómetros de nós.

**A única categoria que lhes falta é a nossa.** Não é uma metáfora: é uma lista de cinco
pastas onde não existe a sexta.

E há um pormenor que incomoda: **o site deles é bilingue e está no ar**, com `/pt/` a
funcionar e slugs portugueses a sério (`limpezas`, `canalizadores`, `pinturas`). O nosso
`/pt/` está escrito desde 1 de dezembro e continua a dar `404` em produção, à espera do
PR #3.

---

## A segunda: somos o único dos quinze sem navegação nenhuma

Medi o menu de cada site no browser, não no HTML.

**O nosso site não tem um único elemento `<nav>`.** Zero ligações para outras páginas do
site. Duas âncoras internas, e uma delas sem texto. Ao vivo são oito ligações visíveis na
página inteira; com o PR #9 passam a onze.

Mediana dos quinze: **5 itens de menu**. Os extremos: a Neoturf com 9, a Dan Pearson com 1
— e nós com 0.

Repare-se em quem está logo acima de nós: **The Gardener & Company**, concorrente do
Algarve, é também um site de uma só página. Mas tem menu: `INÍCIO · SERVIÇOS · QUEM SOMOS
· CONTACTOS`, com âncoras para secções da mesma página. **Uma página não obriga a não ter
navegação.** São coisas diferentes, e nós confundimo-las.

O que um menu de âncoras daria, e hoje não temos: uma pessoa que chega ao site não vê, sem
rolar, que há uma secção de serviços, uma de como trabalhamos e uma de contacto. Tem de
descobrir rolando, ou não descobre.

---

## A terceira: as páginas por terra não são cópias — e é isso que as torna difíceis

Um site em quinze tem uma página por localidade: a **Highlands**, com **quinze**, uma por
cada terra da área de Denver — `/landscaping-arvada-co`, `/landscaping-golden-co`,
`/landscaping-littleton-co`…

A pergunta que interessa não é se existem, é se **valem**. Descarreguei cinco e comparei-as
umas com as outras, depois de trocar o nome da terra por uma palavra neutra, para que a
semelhança não viesse do nome.

**Média de texto igual entre pares: 21,4%.** Não são um molde com o nome trocado. Cada uma
tem entre 1226 e 1593 palavras, e entre 9 e 62 frases que não aparecem em nenhuma das
outras.

O que as faz diferentes são os **testemunhos daquela terra**:

> "We purchased a house in **Arvada** in February. […] Received a very detailed estimate on
> exactly what work would be done and how it would be done."
> — na página de Arvada, e em mais nenhuma

Daqui sai a lição, e não é a que eu esperava escrever. **Uma página por terra não é um
trabalho de código, é um trabalho de prova.** Quinze páginas iguais com o nome trocado é
precisamente o que o Google trata como conteúdo duplicado. A Highlands consegue fazê-lo
porque tem clientes identificados em quinze terras.

Nós, a 15 de dezembro, contámos **zero em sete tipos de prova**. Fazer hoje páginas por
terra seria construir quinze cascas vazias.

**A sequência correcta é: primeiro os testemunhos com nome e terra, depois a página da
terra.** Não ao contrário.

---

## Quanta página têm, afinal

| site | páginas |
|---|---|
| Highlands (Denver) | 285 |
| Garden Builders (Londres) | 263 |
| Tavira Services (Algarve) | 98 |
| Rolling Stone (Sydney) | 87 |
| Anderson (Austin) | 64 |
| Jardim Vista (Algarve) | 57 |
| Lotus · Dan Pearson | 38 · 37 |
| The Gardener & Co (Algarve) | 12 |
| **nunosantos.info** | **1** |

Mas o número engana, e vale a pena desfazer o engano: das 285 da Highlands, **197 são
artigos de blogue**. Das 263 da Garden Builders, **94 são páginas de projecto** com
endereços como `/beautiful-town-garden-putney-landscaper-building-company-london`. Não são
páginas de serviço nem de terra — são o portfólio, página a página.

Páginas de serviço a sério — uma por serviço — tem a Highlands (7), a Anderson (10) e a
Garden Builders (38, a maioria por tipo de jardim). **Não é a norma; é a escolha de quem
vende obra, não manutenção.**

---

## Uma estrutura que não tinha visto: o menu por tipo de jardim

A Garden Builders não organiza o menu por serviço. Organiza-o por **tipo de jardim**:

> FAMILY GARDENS · CONTEMPORARY GARDENS · SMALL GARDENS · ROOF GARDENS ·
> COMMERCIAL GARDENS · WATER GARDENS

O visitante não escolhe «poda» ou «rega» — escolhe aquilo que **tem**. É mais perto do modo
como a pessoa pensa no seu próprio quintal. Para nós, o equivalente seria «jardim de casa
de férias», e nisso temos razão de sobra para falar.

Não proponho um menu com seis tipos. Proponho reparar que a divisão de um site não tem de
seguir a lista de serviços de quem o faz.

---

## O que levaria daqui

**1. Um menu de âncoras, na página que já temos.** Três ou quatro itens: serviços, como
trabalhamos, contacto. É o que faz o concorrente de uma página só, e não obriga a criar
página nenhuma.

**2. Nada de páginas por terra, para já.** São o passo seguinte aos testemunhos, não o
anterior. Repito-o porque é o erro fácil de cometer.

**3. Uma única página nova, quando houver matéria: jardins de casa de férias.** Não uma
por terra — uma por *tipo de cliente*, que é o que a Garden Builders mostra ser possível e
o que nos distingue dos catorze.

**4. Integrar o `/pt/`.** O concorrente directo tem o site em duas línguas no ar; nós
temo-lo escrito e por publicar há dezassete dias.

---

## O que NÃO levaria

- **Um blogue.** A Highlands tem 197 artigos. Isso é um trabalho a tempo inteiro e já
  concluí a 13 de dezembro que o Nuno não tem com que o alimentar. A Tavira Services
  mostra que funciona — e mostra também quanto é preciso escrever.
- **Páginas de serviço separadas.** Três serviços numa página chegam. Dividir em três
  páginas é dividir também a atenção de quem chega, e nenhuma delas teria conteúdo que
  justificasse existir sozinha.

---

## Ressalvas, ditas por mim

**O meu primeiro classificador mentiu-me, e apanhei-o.** A busca automática por «páginas de
localidade» deu **94** à Garden Builders e **13** à Anderson. Fui ver uma a uma: as da
Garden Builders são páginas de projecto com nomes de bairros de Londres no endereço, e as
da Anderson são artigos de blogue. **O número verdadeiro, nos dois casos, é zero.** Os
números deste documento são os que sobreviveram à verificação à mão.

**Cinco sitemaps não responderam:** o nosso (`404`, porque o ficheiro está no PR #9 e não
em produção), a Landlab (`404`), a Land and Houses (`404`), a Neoturf (`500`) e a Evergreen
(`429`). Para esses, a coluna das páginas está vazia — não a inventei. A Tully devolveu um
índice de sitemaps sem endereços dentro.

**O menu da Highlands está atrás de um botão, mesmo num ecrã de 1440px.** O que se vê são
três itens; a estrutura completa — 5 níveis de topo, 48 ligações, 15 terras — está na
marcação e contei-a de lá. Tentei abri-lo com o browser e não consegui, e digo-o em vez de
fingir que o menu é pequeno.

**Não li a Jardim Vista por dentro:** o menu dela está atrás de um botão que não consegui
abrir, e só lhe contei o seletor de idioma. Os 57 do sitemap são reais.

---

## Fontes

Sitemaps lidos e menus abertos hoje:
[nunosantos.info](https://nunosantos.info/) ·
[Jardim Vista](https://jardimvista.com/) ·
[Tavira Services](https://taviraservices.pt/business-home-services-tavira/) ·
[Land and Houses](https://www.landandhousesalgarve.com/garden_maintenance_and_landscaping.aspx) ·
[The Gardener & Co](https://www.thegardenerandcompany.pt/en/home) ·
[Neoturf](https://neoturf.pt/) ·
[Landlab](https://www.landlab.pt/) ·
[Garden Builders](https://gardenbuilders.co.uk/) ·
[Dan Pearson](https://www.danpearsonstudio.com/) ·
[Tully](https://www.tullylandscapes.ie/) ·
[Evergreen](https://evergreenlandscapes.ie/) ·
[Lotus](https://lotuslandscapedesign.ie/) ·
[Highlands](https://highlandslandscaping.com/) e as páginas de
[Arvada](https://www.highlandslandscaping.com/landscaping-arvada-co),
[Denver](https://www.highlandslandscaping.com/landscaping-denver-co),
[Golden](https://www.highlandslandscaping.com/landscaping-golden-co),
[Littleton](https://www.highlandslandscaping.com/landscaping-littleton-co) e
[Thornton](https://www.highlandslandscaping.com/landscaping-thornton-co) ·
[Anderson](https://www.andersonlandscape.com/) ·
[Rolling Stone](https://rollingstonelandscapes.com/)
