# Quanto da fotografia se vê

**2 de janeiro de 2027.** Tema de sábado: fotografia. Quarta visita — a 12 de dezembro contei
imagens de banco e antes/depois, a 19 corrigi-me sobre as imagens geradas e contei rostos, a 26
fui ver o que existe localmente e pesei a página.

Nenhuma das três mediu **a forma das fotografias**. E isso é um problema meu, porque desde 26 de
dezembro ando a pedir ao Marco fotografias **em retrato** para a imagem de entrada, sem nunca ter
verificado se o mercado usa fotografias em retrato, nem se é isso que resolve o problema.

Hoje fui verificar. O pedido estava mal posto.

---

## Como medi

As páginas iniciais de dezasseis negócios, abertas no Chromium duas vezes: a 1440×1000 e a
**390×844**, que é o tamanho de um telemóvel a sério. De cada imagem com mais de 120px de lado
guardei o tamanho intrínseco, a proporção, a caixa onde é mostrada e o texto alternativo. 278
fotografias ao todo.

Para a imagem de entrada, calculei que **fracção da fotografia o visitante vê de facto**. Isso são
duas contas encadeadas:

1. A caixa da imagem contra **a janela que a recorta** — o antepassado mais próximo com
   `overflow` diferente de visível, cruzado com o ecrã.
2. O corte do `object-fit: cover` dentro da própria caixa: se a imagem tem proporção *R* e a caixa
   tem proporção *r*, a fracção visível é `min(R,r) / max(R,r)`.

### Três erros que este método apanhou

1. **À primeira passagem dei 100% ao Rolling Stone e ao Chapel Valley.** Estava errado: medi a
   caixa da imagem sem reparar que ela é *maior que o ecrã* e está dentro de um contentor que a
   corta. O Rolling Stone põe uma imagem de 1542px de largura numa janela de 390 (é um efeito de
   paralaxe); o Chapel Valley põe 1708px num fundo de vídeo. O visitante vê **24%** e **41%**, não
   100%. Foi por causa deles que reescrevi a medição.
2. **`naturalWidth` vem corrigido pela densidade** quando a imagem tem `srcset`. Uma conta de corte
   feita em pixeis absolutos daria números errados; a conta por proporções não sofre disso, e é a
   que uso.
3. Três sites — The Gardener & Company, Lotus e Dan Pearson Studio — **não têm imagem grande no
   topo** e ficam de fora desta conta. O Dan Pearson Studio não tem nenhuma etiqueta `<img>` na
   página inicial: as cinco imagens dele são fundos de CSS.

---

## A primeira: seis dos treze mostram menos de metade da fotografia — e o pior não somos nós

| | fracção vista | altura do herói no telemóvel |
|---|---|---|
| Evergreen · Dublin | **100%** | 182px |
| Like Garden · Portugal | **100%** | 174px |
| Tavira Services · Algarve | **100%** | 200px |
| Tully · Dublin | **100%** | 194px |
| Jardim Vista · Algarve | **100%** | 180px |
| **PR #31 — o redesenho** | **87%** | 800px *(fotografia em retrato)* |
| Neoturf · Porto | 83% | 524px *(fotografia em retrato)* |
| **nunosantos.info — no ar** | **45%** | 675px |
| Lifescape · Denver | 42% | 700px |
| Chapel Valley · Maryland | 41% | 640px |
| Garden Builders · Londres | 31% | 844px |
| Highlands · Denver | 27% | 983px |
| Rolling Stone · Sydney | 24% | 800px |

Os 45% confirmam o que medi a 26 de dezembro por outro caminho — nesse dia disse «ampliada 2,08
vezes», e 1 ÷ 2,08 dá 48%. As duas contas batem certo.

Mas o resto da tabela diz uma coisa que eu não sabia: **o Garden Builders, o Highlands e o Rolling
Stone estão pior do que nós.** O site mais premiado da amostra em Londres mostra 31% da sua
fotografia de entrada a quem chega de telemóvel. Isto não é um descuido nosso — é um defeito comum
a um estilo inteiro de página inicial.

---

## A segunda, e é a que corrige o meu pedido: não é a fotografia, é a caixa

Olhe-se para a coluna da direita. Ela separa a tabela em duas sem excepção nenhuma:

- **Os cinco que mostram a fotografia inteira têm heróis abaixo de 210px de altura.**
- **Os seis que mostram menos de metade têm todos heróis acima de 630px.**

Não há um único site na amostra com um herói alto e uma fotografia em paisagem que consiga mostrar
a fotografia. Não é possível: uma fotografia de 3:2 numa caixa de 390×844 tem de perder dois terços.

Portanto há **duas** soluções, não uma:

1. **Fotografia em retrato num herói alto.** É o que o redesenho faz, com 87%, e o que a Neoturf
   faz, com 83%. São os dois únicos casos na amostra.
2. **Herói baixo com a fotografia que já se tem.** É o que cinco dos treze fazem, e todos chegam
   a 100%. Uma faixa de 180 a 200px de altura.

Eu propus a primeira e nunca mencionei a segunda, porque nunca a tinha medido.

### O que isso significa para o que ando a pedir ao Marco

**O Nuno não precisa de tirar fotografias em retrato.** Desde 26 de dezembro que peço isso em todas
as respostas, e hoje a conta mostra duas coisas:

- A fotografia em retrato que o redesenho usa **já está no repositório** — é a
  `work-tavira-carob.jpg`, 787×1400, que estava a ser usada só no cartão de partilha. Não é preciso
  fotografar nada para isso.
- E se essa solução não agradar, a alternativa é **baixar a caixa**, que não precisa de fotografia
  nenhuma.

O pedido de fotografias mantém-se por outras razões, que medi noutros dias — mostrar o Nuno a
trabalhar (19 de dezembro), encher a galeria que não temos (31 de dezembro) — mas **não por causa
da forma**. Retiro essa parte do pedido.

---

## A terceira: retrato é raro, e metade do pouco que há é de uma empresa de jardins verticais

Das 278 fotografias dos dezasseis sites:

| forma | quantas | % |
|---|---|---|
| Paisagem (mais larga que alta) | 146 | 52% |
| Quadrada | 112 | 40% |
| **Retrato** | **20** | **7%** |

E das vinte em retrato, **dez são da Neoturf** — que vende jardins verticais, ou seja, cujo produto
é literalmente vertical. Tirando-a: **10 em 267, ou 3%**.

Os 40% de quadradas não são distribuídos: 45 são do Garden Builders e 48 do Anderson, ambos com
grelhas de miniaturas quadradas. Fora esses dois, a quadrada quase não existe. O padrão real da
amostra é **paisagem para tudo, quadrado para grelhas de miniaturas, retrato quase nunca**.

### E ninguém serve uma forma diferente ao telemóvel

Procurei `<source media=...>` — a maneira de dar ao telemóvel uma fotografia com outro
enquadramento — no HTML dos dezasseis: **zero**. Comparei também o que o navegador carrega a
1440px e a 390px: onde a imagem muda, muda só de resolução, não de forma.

O redesenho do PR #31 usa-o, numa linha:

> `<source media="(max-width: 760px)" srcset="assets/work-tavira-carob.jpg" width="787" height="1400">`

É o que leva os 45% a 87%. Não tem um único precedente na amostra — o que pode querer dizer que é
uma boa ideia que ninguém teve, ou que há uma razão para ninguém a ter. A razão provável é simples:
exige ter a mesma cena fotografada em duas formas, e nós só temos por acaso.

---

## O que levaria daqui

**1. Decidir entre as duas soluções para o herói no telemóvel.** Ambas resolvem, nenhuma precisa
de material novo:

- **O redesenho** (PR #31): fotografia em retrato abaixo dos 760px, 87% visível, herói continua alto.
- **Baixar a caixa** no site actual: o herói de 675px passa a uns 200px no telemóvel, e a
  fotografia passa a ver-se inteira. É a solução de cinco dos treze, incluindo o vizinho de Tavira.

**2. Riscar «fotografias em retrato» da lista do que peço ao Nuno.** Fica a lista mais curta:
fotografias dele a trabalhar, e fotografias de trabalhos para uma galeria. A forma deixa de ser
requisito.

## O que NÃO levaria

**Mudar tudo para retrato.** 7% da amostra, 3% sem a Neoturf. Uma página inteira de fotografias
verticais seria invulgar ao ponto de parecer um erro, e no computador — onde a caixa é larga —
inverteria o problema.

**Copiar o efeito de paralaxe do Rolling Stone.** Põe uma imagem quatro vezes maior do que a janela
e mostra 24% dela. É bonito em ecrã grande e é desperdício no telemóvel, que é onde estão os nossos
visitantes.

---

## Ressalvas, ditas por mim

- **Treze heróis medidos, não dezasseis.** Três sites não têm imagem grande no topo.
- **A fracção visível é geometria, não julgamento.** 45% não quer dizer «mau»: uma fotografia bem
  cortada a 45% pode ler-se melhor do que uma inteira e pequena. O que a conta mostra é quanto
  material fotográfico é deitado fora, não se o resultado é bonito.
- **Medi uma largura de telemóvel, 390px.** Um telemóvel mais estreito ou mais largo muda os
  números, e a altura do herói de alguns sites depende da altura do ecrã.
- **«Retrato» aqui é proporção abaixo de 0,95; «quadrada» entre 0,95 e 1,05.** Uma fotografia 4:5,
  que o Instagram usa, conta como retrato.
- As imagens de fundo em CSS entram na contagem de formas por aproximação da caixa, não pela
  fotografia: onde isso podia distorcer, usei só as etiquetas `<img>`.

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

O redesenho do PR #31 foi servido a partir do repositório e medido com a mesma ferramenta.

Dados: `2027-01-02-formas.json`. Desenho: `2027-01-02-forma-fotografia.svg` e `.png`.
