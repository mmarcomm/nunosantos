# A prova que um estranho pode conferir

Pesquisa do dia — terça-feira, 29 de dezembro de 2026. Tema da rotação: confiança e prova.
Segunda vez; fi-lo a [15 de dezembro](2026-12-15-confianca-e-prova.md).

Nesse dia contei sete tipos de prova em catorze sites e montei uma distinção que achei
importante: **verificável contra alegado**. Contei o que cada site **diz de si** — anos de
casa, prémios, citações de clientes — e deixei a outra metade por fazer. Nunca fui ver se
alguma dessas coisas existe num sítio onde um estranho a possa conferir.

É isso hoje. Vinte páginas, dezanove negócios, cinco geografias, descarregadas esta manhã.

![A prova que um estranho pode conferir](2026-12-29-prova-de-terceiros.png)

---

## O que conta como prova verificável, e porquê

Uma frase na página — *«clientes satisfeitos há anos»* — é uma afirmação do próprio. Uma
ligação para um perfil no Houzz, no Yelp ou no Google é outra coisa: quem lê **sai do
site** e vê o que outras pessoas escreveram, sem ter de acreditar em ninguém.

Procurei cinco coisas no HTML de cada página:

1. ligação a um **perfil de avaliações** onde se leiam opiniões de clientes;
2. **avaliações embebidas** na própria página, por um serviço de terceiros;
3. **JSON-LD** com `aggregateRating` ou `Review` — a forma legível por máquina, que é a que
   põe estrelas no resultado de pesquisa;
4. **número de registo** da empresa;
5. **organismo, certificação ou associação** nomeada.

## Descoberta nº 1: o mercado inteiro está fraco nisto

| | de 20 páginas |
|---|---:|
| Ligação ao Facebook | 13 |
| **Perfil de avaliações, aberto a qualquer um** | **5** |
| Organismo ou certificação nomeada | 2 |
| Avaliações embebidas na própria página | 1 |
| Nº de registo da empresa, na página inicial | **0** |
| **JSON-LD com classificação ou avaliação** | **0** |

Os cinco que ligam a um perfil a sério:

| site | onde |
|---|---|
| Garden Builders (Londres) | `g.page/r/CVewoMD1pSegEBM/review` e `houzz.co.uk/pro/gardenbuilders` |
| Lifescape (Denver) | `maps.app.goo.gl/Zrcmv1SLWy8JERDN6` e um perfil no BBB |
| Highlands (Denver) | `yelp.com/biz/highlands-landscaping-and-fencing-services-arvada-2` |
| Lotus (Wicklow) | `houzz.ie/pro/vyvian10` |
| Rolling Stone (Sydney) | `houzz.com.au/pro/deanherald/dean-herald-rolling-stone-landscapes` |

A Garden Builders é a única que liga **directamente ao sítio de escrever uma avaliação** —
não ao perfil, ao formulário. É um detalhe e é o melhor que vi em dezanove dias.

**Treze dos vinte ligam ao Facebook.** Uma página de empresa no Facebook não é um perfil
de avaliações: é um sítio onde a empresa publica. Separei as duas coisas de propósito, e a
separação é o que torna o número pequeno: **sete dos vinte ligam a terceiros e o terceiro
é só o Facebook.**

## Descoberta nº 2: no Algarve é zero em sete

| site | prova de terceiros |
|---|---|
| Tavira Services | nenhuma |
| Land and Houses | nenhuma (só Facebook) |
| The Gardener & Company | nenhuma |
| Jardim Vista | nenhuma (só Facebook) |
| Family Garden | nenhuma |
| nunosantos.info (ao vivo) | nenhuma |
| nunosantos.info (PR #9) | nenhuma |

**Sete sites do Sotavento e arredores, zero perfis de avaliações.** Nós incluídos, nas duas
versões.

Isto corta nos dois sentidos, e digo os dois. Estamos tão nus quanto eles — mas **ninguém
chegou lá primeiro**, e a primeira empresa de jardinagem do Sotavento com um punhado de
avaliações do Google visíveis fica sozinha num sítio onde não há concorrência.

## Descoberta nº 3: os nossos dados estruturados estão entre os cinco melhores de vinte

Esta é a boa notícia do dia, e não esperava encontrá-la.

Só **cinco das vinte páginas** declaram a empresa de forma legível por máquina. Duas dessas
cinco são as nossas:

| site | entidade declarada |
|---|---|
| Garden Builders | `LandscapingBusiness`, `Organization` |
| Lifescape | `LocalBusiness`, `Organization` |
| Rolling Stone | `GeneralContractor`, `Organization` |
| **nunosantos.info (ao vivo)** | `LandscapingBusiness` |
| **nunosantos.info (PR #9)** | `LandscapingBusiness` |

E o nosso é detalhado: nome, descrição, telefone, email, imagem, morada com localidade,
região e país, **três concelhos servidos** (`areaServed`) e **três serviços oferecidos**
(`makesOffer`). Usamos o mesmo tipo — `LandscapingBusiness` — que a Garden Builders, que é
o melhor site da amostra inteira.

**Falta-lhe um campo: `aggregateRating`.** É o que produz estrelas no resultado de pesquisa.
E **nenhuma das vinte páginas o tem** — nem a Garden Builders, nem a Lifescape.

Mas não se inventa. O `aggregateRating` tem de corresponder a avaliações reais e visíveis;
preenchê-lo sem elas é exactamente o tipo de marcação que o Google despromove. A ordem é:
**primeiro as avaliações, depois o campo.** Não há atalho de código aqui, e é por isso que
este é o relatório que menos posso resolver sozinho.

## Três erros meus, apanhados durante o trabalho

Hoje o detector falhou três vezes e as três foram apanhadas antes de publicar. Registo-as
porque o padrão se repete e porque os números teriam ficado inflacionados.

1. **`g.page` casou com `G.pageX`.** O Family Garden apareceu com uma ligação ao Google
   Maps. Fui ver onde: era JavaScript minificado do Google Sites — `this.clientX=G.clientX
   !==void 0?G.clientX:G.pageX`. O site está *alojado* no Google, por isso a plataforma
   semeia o HTML com estes nomes. **O Family Garden não liga a perfil nenhum.**
2. **Um «ideabook» não é um perfil profissional.** A Evergreen tinha uma ligação ao Houzz,
   mas para `houzz.com/ideabooks/users/brendanpeoples1` — uma pasta de imagens guardadas,
   sem avaliações. Saiu da contagem.
3. **«Elfsight» era o nome de uma classe de CSS.** A Garden Builders parecia ter um widget
   de avaliações; o que tinha era `class="resmodalelfsight …"` num item de menu. O único
   widget verdadeiro da amostra é o da Anderson, um `trustindex-google-widget.css`.

Com os três corrigidos, o número de sites com perfil de avaliações baixou de sete para
**cinco**, e o de widgets de dois para **um**.

## Dois sites do meu próprio corpus morreram

Ao descarregar, dois endereços que citei em estudos anteriores já não servem um site:

- **juniperlandscape.com** devolve 200 com 114 bytes: `<script>window.onload=function(){
  window.location.href="/lander"}</script>`. É uma página de domínio estacionado.
- **amazonlandscaping.ie** devolve 404 com o título `Squarespace - Website Expired`.

Substituí-os pela **Lifescape** (Denver) e pela **Chapel Valley** (Maryland), e mantive a
Irlanda em três sites. Digo-o em vez de calar: parte do que medi a 12 e a 15 de dezembro
assentava em páginas que hoje não existem.

## O que daqui sai, por ordem de esforço

1. **Criar o perfil do Google Business.** É gratuito, demora uma tarde, e é a única coisa
   deste relatório que muda o resultado. Peço-o desde 12 de dezembro.
2. **Pedir três a cinco avaliações** a clientes que o Nuno já tem. Não é uma campanha: são
   cinco mensagens de WhatsApp.
3. **Só depois, `aggregateRating` no JSON-LD** — e aí ficamos com uma coisa que nenhuma das
   vinte páginas tem.
4. **Ligar o perfil a partir do site**, como a Garden Builders faz, directamente ao
   formulário de escrever.

## O que NÃO levaria

- **Um widget de avaliações.** Um em vinte tem, e um widget sem avaliações é uma caixa
  vazia que piora a página. O widget vem depois das avaliações, nunca antes.
- **Inventar números de registo ou certificações.** Zero em vinte mostram número de
  registo na página inicial, e nenhum organismo português de jardinagem aparece em nenhum
  site do corpus. Não é um sinal que este mercado use.

## Método e limites

Vinte páginas descarregadas com `curl` a 29 de dezembro de 2026 e medidas pelo mesmo
extractor. A versão do PR #9 foi lida da branch, por não estar publicada.

Quatro limites, ditos à cabeça:

- **Só medi a página inicial** de cada negócio. Um número de registo ou um selo de
  associação pode estar numa página de termos que não li; por isso digo «na página
  inicial» e não «em lado nenhum».
- **A ausência de ligação não prova ausência de perfil.** Um negócio pode ter avaliações
  no Google e não lhes ligar a partir do site. O que meço é o que quem lê a página
  encontra sem sair à procura.
- **Não consultei o Google Business nem contei avaliações.** Não tenho forma de o fazer de
  maneira verificável a partir daqui, e preferi não estimar.
- **Dezanove negócios não são um mercado.** São os que consegui ler.

### Ligações citadas (todas verificadas a responder 200 hoje)

[nunosantos.info](https://nunosantos.info/) ·
[Tavira Services](https://taviraservices.pt/business-home-services-tavira/) ·
[Land and Houses](https://www.landandhousesalgarve.com/garden_maintenance_and_landscaping.aspx) ·
[The Gardener & Company](https://www.thegardenerandcompany.pt/en/home) ·
[Jardim Vista](https://www.jardimvista.com/) ·
[Family Garden](https://sites.google.com/view/familygarden/p%C3%A1gina-inicial) ·
[Neoturf](https://neoturf.pt/) · [Landlab](https://www.landlab.pt/) ·
[Like Garden](https://likegarden.pt/) ·
[Evergreen](https://evergreenlandscapes.ie/) · [Tully](https://www.tullylandscapes.ie/) ·
[Lotus](https://lotuslandscapedesign.ie/) ·
[Garden Builders](https://gardenbuilders.co.uk/) ·
[Dan Pearson](https://www.danpearsonstudio.com/) ·
[Rolling Stone](https://rollingstonelandscapes.com/) ·
[Anderson](https://www.andersonlandscape.com/) ·
[Highlands](https://highlandslandscaping.com/) ·
[Lifescape](https://lifescapecolorado.com/) ·
[Chapel Valley](https://www.chapelvalley.com/)

**Não conseguidos:** [juniperlandscape.com](https://juniperlandscape.com/) (domínio
estacionado) e [amazonlandscaping.ie](https://amazonlandscaping.ie/) (404, site expirado).
