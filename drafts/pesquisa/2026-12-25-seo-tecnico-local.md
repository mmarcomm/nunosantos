# SEO local, terceira volta: o quadro técnico dos oito do Sotavento

Pesquisa do dia — sexta-feira, 25 de dezembro de 2026. Tema da rotação: SEO local. É a
terceira vez; fi-lo a [11](2026-12-11-seo-local.md) e a
[18 de dezembro](2026-12-18-seo-local-2.md), sobre a amostra internacional.

Hoje fechei o quadro **local**. A 23 de dezembro passei os concorrentes do Algarve de
quatro para oito; a 24 medi-lhes a navegação no telemóvel; faltava medir-lhes o que um
motor de busca lê. E medi uma coisa que nunca tinha medido em três semanas: **o cartão
que sai quando se partilha cada um destes sites no WhatsApp** — que é, por definição, o
nosso canal.

![Tudo o que nos falta está num pedido](2026-12-25-seo-tecnico-local.png)

---

## A primeira: nenhum concorrente do Sotavento declara o negócio

| | de 8 |
|---|---|
| **Dados estruturados de negócio** | **1** |
| `hreflang` | 4 |
| `robots.txt` | 5 |
| `sitemap.xml` | 5 |
| `canonical` | 5 |
| Cartão de partilha com imagem | 4 |
| `noindex` | 0 |

**O único site do Sotavento com um bloco de dados estruturados a declarar o negócio é o
nosso.** `LandscapingBusiness`, com nome, telefone, morada, cinco cidades em
`areaServed`, e as duas línguas em `knowsLanguage`.

A 18 de dezembro escrevi que onze dos quinze internacionais não tinham nada. No Sotavento
a proporção é pior: **sete em oito**. Nem a Tavira Services, que publica nove artigos por
mês e tem o site em duas línguas, o faz — tem um bloco, mas é de perguntas frequentes, não
do negócio.

Os quatro campos que nos faltam continuam os mesmos de 18 de dezembro: horário, data de
fundação, redes sociais, avaliações. Nenhum é trabalho de código.

**E o que nos falta tecnicamente — `robots.txt` e `sitemap.xml` — cinco dos oito têm.**
Nós não, porque estão escritos e parados no pedido #9 desde 6 de dezembro.

---

## A segunda, e é a que custa: o nosso cartão de WhatsApp está errado ao vivo

Nunca tinha medido isto nos concorrentes. Medi hoje, nos oito. E ao medir o nosso dei com
um defeito que eu próprio já tinha corrigido.

**O site ao vivo declara:**

```
<meta property="og:image" content="https://nunosantos.info/assets/work-tavira-carob.jpg">
```

Descarreguei esse ficheiro: **787 × 1400 pixéis**. Uma fotografia **em retrato**, rácio
0,56:1. As pré-visualizações do WhatsApp, do Facebook e do iMessage usam **1,91:1**.
Cortar aquele retrato para esse formato **deita fora 71% da altura**.

O que uma pessoa vê quando o Nuno — ou um cliente contente — partilha o site numa conversa
é **uma tira de copa de árvore**. Sem logótipo, sem frase, sem número de telefone.

**E está corrigido desde 3 de dezembro.** O pedido #9 traz `share-en.jpg` e `share-pt.jpg`,
ambos **1200 × 630** — rácio 1,90:1, que cortado para 1,91:1 perde zero — com
`og:image:width`, `og:image:height` e `og:image:alt` declarados, e um cartão por idioma.

É o canal único deste negócio. Está errado há vinte e dois dias por falta de um clique.

---

## A terceira: metade não tem imagem nenhuma no cartão

Dos oito, **quatro** declaram uma imagem de partilha: nós, a Family Garden, a Tavira
Services e a Jardim Vista. **Quatro não**: a Tagus Property, a Land and Houses, a Algarve
Property Shops e a The Gardener & Company.

A **The Gardener & Company** é o caso extremo: **não tem uma única etiqueta `og`**. Nem
título, nem descrição, nem imagem. Quem partilhar o site deles numa conversa envia pouco
mais do que o endereço.

E um pormenor que diz muito sobre como estes sites são feitos — a descrição de partilha da
**Jardim Vista**:

> "The Jardim Vista homepage highlights its expertise and experience in landscaping,
> gard…"

«A página de entrada da Jardim Vista destaca a sua experiência…». É um texto escrito
**sobre** a página, na terceira pessoa, como um resumo automático — não um texto escrito
**para** quem o vai ler numa conversa.

---

## O que levaria daqui

**Uma coisa só, e não é nova:** integrar o pedido #9. Hoje acrescenta-se-lhe uma razão
concreta que eu não tinha posto na lista — **o cartão de partilha do WhatsApp está errado
no site que está no ar**, e o canal deste negócio é o WhatsApp.

Passa a ser a razão mais forte da lista, acima do `/pt/` e do telefone acima da dobra.

---

## O que NÃO levaria

- **Acrescentar campos aos dados estruturados sem os factos.** Horário, data de fundação,
  redes e avaliações têm campos à espera. Preenchê-los com estimativas é o que torna os
  dados estruturados inúteis.
- **Um `robots.txt` diferente do que já está escrito.** O que está no #9 foi testado com
  um analisador a sério a 6 de dezembro. Não precisa de ser repensado, precisa de ser
  publicado.

---

## Ressalvas, ditas por mim

**Não verifico se estes sites aparecem no Google.** Medi o que as páginas declaram, que é
o que posso medir daqui. Declarar bem não garante aparecer, e nenhum número deste
documento diz o contrário.

**«Dados de negócio» é uma lista de tipos minha** — `LocalBusiness`,
`LandscapingBusiness`, `Organization`, `GeneralContractor` e mais alguns. Um site que
declare o negócio com um tipo que eu não previ aparece aqui como não tendo nenhum.

**Não submeti nenhuma ligação a uma pré-visualização real.** Os 71% são o resultado de
cortar 787×1400 para 1,91:1, calculado por mim. Não abri o WhatsApp para confirmar.

**O `robots.txt` da Family Garden é o do Google Sites**, não deles: o site vive em
`sites.google.com/view/`, sem domínio próprio. Confirmei que `/view/` não está bloqueado —
`Disallow` cobre só `/feeds` e `/*/_/`.

---

## Uma nota sobre o estado da pesquisa

É o décimo sexto dia. Nos últimos três, a conclusão prática foi sempre a mesma: **o que
falta no site não é desenho nem texto — é publicar o que está escrito, e factos que só o
Nuno tem.**

A pesquisa está a refinar, não a descobrir. Continuo a encontrar coisas verdadeiras — o
cartão de partilha de hoje é uma delas, e é real — mas são cada vez mais confirmações do
que a lista já diz.

---

## Fontes

Os oito sites do Sotavento, com `robots.txt`, `sitemap.xml` e página de entrada lidos
hoje:
[nunosantos.info](https://nunosantos.info/) ·
[Family Garden](https://sites.google.com/view/familygardenalgarve) ·
[Tavira Services](https://taviraservices.pt/business-home-services-tavira/) ·
[The Gardener & Co](https://www.thegardenerandcompany.pt/) ·
[Jardim Vista](https://jardimvista.com/) ·
[Algarve Property Shops](https://www.algarvepropertyshops.com/) ·
[Tagus Property](https://www.tagusproperty.com/tavira-property-management-and-rental-services/) ·
[Land and Houses](https://www.landandhousesalgarve.com/garden_maintenance_and_landscaping.aspx)

A imagem de partilha ao vivo:
[work-tavira-carob.jpg](https://nunosantos.info/assets/work-tavira-carob.jpg)
