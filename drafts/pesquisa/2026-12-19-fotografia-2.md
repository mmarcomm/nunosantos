# Fotografia, segunda volta: o rosto que já temos

Pesquisa do dia — sábado, 19 de dezembro de 2026. A rotação voltou ao tema de
[12 de dezembro](2026-12-12-fotografia.md). Não repito o que lá está: a contagem de
imagens por site, as duas escolas, o tamanho dos ficheiros originais, o JPEG de 11,5 MB da
Highlands.

Hoje fiz o que nesse dia não fiz: **descarreguei as fotografias e olhei para elas, uma a
uma.** Setenta e seis, de dez sites. É disso que vem tudo o que se segue.

![A fotografia que já temos](2026-12-19-fotografia-2.png)

---

## Uma correcção ao que escrevi a 12 de dezembro

Nesse dia escrevi, em título: **«Zero imagens de banco, em treze sites.»** Está errado, e
de uma maneira que não previ — não encontrei fotografia de banco, encontrei coisa pior.

As imagens da **Tavira Services**, a concorrente que trabalha nas nossas terras, **não são
fotografias**. Examinei três ao detalhe, ampliadas:

- **A do jardim** (um homem a passar a roçadora diante de uma casa algarvia): a mão
  direita dele não existe onde devia agarrar a máquina; a cabeça da roçadora é um borrão
  cinzento sem resguardo nem fio; o punho do acelerador é um volume laranja sem forma; um
  cabo sai-lhe da cintura e acaba no nada; a chaminé à esquerda tem uma estrutura
  impossível, duplicada.
- **A do canalizador** (homem de camisola da selecção portuguesa debaixo de um lava-loiça):
  a mão em primeiro plano tem os dedos fundidos numa pá; a chave inglesa é uma mancha
  vermelha que se funde com o tubo; o sifão não liga a lado nenhum; a torneira por cima
  aparece duplicada.
- **A da piscina** (homem com uma vara comprida): **a vara atravessa a mão dele** e sobe
  até ao céu sem ponta; o rosto é um borrão; os chapéus-de-sol repetem-se com geometrias
  diferentes; cadeiras cujas pernas não chegam ao chão.

E, no mesmo servidor, um ficheiro irmão chamado **`cropped-Code_Generated_Image-3.png`**.

Não posso provar com que ferramenta foram feitas e não fiz pesquisa inversa de imagem.
Mas estes defeitos não acontecem em fotografias. Digo o que vi e deixo o leitor concluir.

**Porque é que isto nos interessa.** A Tavira Services é o concorrente mais sofisticado do
Sotavento: tem 98 páginas, é bilingue, tem SEO local a sério — e ilustra o trabalho com
imagens que ninguém tirou. As do Nuno são de jardins verdadeiros em terras verdadeiras, e
isso deixou de ser o mínimo exigível para passar a ser uma diferença.

---

## A descoberta do dia: o único rosto da amostra está na nossa página de entrada

Ao olhar para as nossas três fotografias, vi uma coisa que nunca tinha reparado e que
contradiz o que eu próprio andei a dizer.

**Há um homem na fotografia do hero.** Sentado num murete ao lado de um banco azul, de
roupa de trabalho, a comer uma sandes tirada de um saco de papel, debaixo da alfarrobeira
podada, com as colinas do Sotavento atrás. É a imagem mais humana de toda a amostra — e já
é nossa.

**E o recorte deita-o fora.** Medi:

| onde | caixa | o que acontece |
|---|---|---|
| Telemóvel, 375px | 375 × 603 | a imagem é cortada à largura; **ele fica de fora** |
| Computador, 1440px | 1440 × 774 | fica no canto inferior direito, **meio cortado**, por baixo do número de telefone e sob o véu escuro |

A regra é `object-fit: cover` com `object-position: 50% 54%`. Num telemóvel isso mostra
pouco mais do que a faixa central da fotografia, e ele está a cerca de 86% da largura.

Desde 12 de dezembro ando a pedir ao Marco «fotografias de pessoas a trabalhar» e «um
retrato do Nuno». Continuo a pedir — mas tinha uma à frente dos olhos e não a vi.

**Duas ressalvas, que são importantes.** Primeira: **não sei quem é este homem.** Pode ser
o Nuno, um colega ou o dono da casa. Segunda: a fotografia já está publicada, mas
destacá-la é outra coisa — se a pessoa for identificável, deve ser ela a dizer que sim.
É uma pergunta para o Marco, não uma decisão minha.

---

## Quem mostra pessoas, contado olhando

Setenta e seis fotografias, vistas uma a uma. Excluí logótipos, selos e ícones.

| site | com pessoa | de | que tipo |
|---|---|---|---|
| Tavira Services (Algarve) | **7** | 8 | geradas, não fotografadas |
| The Gardener & Co (Algarve) | 2 | 11 | equipa a trabalhar: um camião, uma giratória a plantar uma palmeira |
| Rolling Stone (Sydney) | 2 | 12 | uma reunião a preto e branco, uma gala de prémios |
| Dan Pearson (Reino Unido) | 2 | 5 | figuras pequenas numa paisagem |
| Highlands (Denver) | 1 | 10 | a equipa inteira alinhada à porta do escritório |
| Lotus (Wicklow) | 1 | 5 | **retrato do dono**, de casaco, a sorrir |
| **nunosantos.info** | **1** | 3 | **o homem a almoçar — recortado fora** |
| Garden Builders (Londres) | 0 | 12 | — |
| Tully (Dublin) | 0 | 9 | — |
| Jardim Vista (Algarve) | 0 | 1 | — |

**Dezasseis das setenta e seis têm pessoas. Tirando as geradas, nove.** Doze por cento.

Isto afina o que escrevi a 12 de dezembro sobre uma «escola das pessoas a trabalhar». Não
é bem uma escola. O que existe são **três coisas diferentes**, e só uma delas é trabalho:

1. **O retrato do dono** — a Lotus. Uma fotografia, um rosto, a olhar para quem lê.
2. **A fila da equipa** — a Highlands. Vinte pessoas de colete fluorescente à porta.
   Impressiona pelo tamanho; não é o que uma equipa de dois pode fazer.
3. **Gente a trabalhar** — só a The Gardener & Company, e são duas fotografias
   desajeitadas, de longe, em que ninguém posou.

Das três, a primeira e a terceira estão ao nosso alcance. A segunda não.

---

## O resto do que medi

**Peso.** Carreguei cada página inteira, a rolar até ao fim, e somei os bytes de imagem:

| site | imagens |
|---|---|
| The Gardener & Co | **9,5 MB** |
| Rolling Stone | 6,7 MB |
| Highlands | 5,9 MB |
| Lotus | 4,9 MB |
| Evergreen · Garden Builders | 3,7 · 3,6 MB |
| Dan Pearson · Tully | 2,8 · 1,6 MB |
| **nunosantos.info** | **0,5 MB** |
| Jardim Vista · Tavira Services | 0,3 · 0,2 MB |

Somos os terceiros mais leves. Mas registo o reverso, porque é honesto: **somos leves em
parte porque temos pouco para mostrar.** Quatro imagens não pesam.

**Formatos.** Cinco em onze servem WebP ou AVIF: nós, Jardim Vista, Tavira Services,
Evergreen e Highlands. Seis continuam só em JPEG e PNG — a Garden Builders serve
**45 JPEG e zero WebP**.

**Texto alternativo, e um sítio onde ele não pode existir.** A **Dan Pearson** não tem uma
única etiqueta `<img>` visível: as seis fotografias são fundos em CSS. A **Rolling Stone**
mostra uma `<img>` e descarrega treze JPEG — o resto também é fundo. Um fundo em CSS
**não aceita texto alternativo**: para um leitor de ecrã e para a pesquisa de imagens,
aquelas fotografias não existem. As nossas quatro têm `alt`, e descritivo
(*«A mature carob tree above a new gravel bed planted with ornamental grasses, in a garden
near Tavira»*).

Mas nenhuma delas menciona a pessoa que lá está.

---

## O que levaria daqui

**1. Reenquadrar o hero, ou escolher outro corte.** O homem a almoçar é a melhor coisa que
temos e desaparece no telemóvel. Isto não precisa de fotografia nova nem de nada do Nuno —
precisa de uma decisão sobre o recorte. É a jogada de maior retorno por menos esforço que
encontrei em dez dias.

**2. Perguntar quem é, e se pode aparecer.** Antes de o destacar.

**3. Um retrato, como o da Lotus.** Continua a ser o que falta. Uma fotografia, de frente,
ao ar livre, sem pose de estúdio.

**4. Corrigir o texto alternativo quando o recorte mudar.** Se a pessoa passar a ser o
assunto, a descrição tem de a incluir.

---

## O que NÃO levaria

- **Imagens geradas.** O concorrente fá-lo e é o que lhe tira credibilidade de perto. Com
  jardins verdadeiros a dez minutos de distância, seria trocar a nossa única matéria-prima
  por uma imitação.
- **Encher a página de fotografias.** A The Gardener & Company serve 9,5 MB e é a mais
  pesada da amostra. O problema das nossas quatro imagens não é o número, é que nenhuma
  mostra ninguém a trabalhar.

---

## Ressalvas, ditas por mim

**Contei olhando, não por programa.** Tentei um detector de rostos e não o usei: a
biblioteca instalada não traz os ficheiros de modelo, e um detector que confunde folhagem
com caras daria números piores do que não ter números. Vi as setenta e seis fotografias em
folhas de contacto e contei à mão. É reproduzível — as folhas estão no processo — mas é um
julgamento meu, não uma medição automática.

**Limitei-me a doze fotografias por site**, as maiores de cada um. A Highlands tem 72
imagens na entrada; vi as doze maiores. Para sites com mais de doze, a contagem de pessoas
é um mínimo, não um total.

**Quatro sites não entraram na contagem visual.** A **Evergreen** não deu nenhuma imagem
acima do meu limiar de 9 KB a partir daqui. A **Neoturf**, a **Landlab** e a
**Land and Houses** continuam em baixo desde ontem — verifiquei outra vez hoje. A
**Anderson** voltou a recusar a ligação.

**Não fiz pesquisa inversa de imagem.** A conclusão sobre a Tavira Services vem dos
defeitos visíveis e do nome de um ficheiro, não de ter encontrado as imagens noutro lado.

**Hoje o desenho é um PNG e não um SVG**, porque contém uma fotografia. É gerado pelo
mesmo tipo de script Python dos outros dias.

---

## Fontes

Páginas carregadas e fotografias descarregadas hoje:
[nunosantos.info](https://nunosantos.info/) ·
[Jardim Vista](https://jardimvista.com/) ·
[Tavira Services](https://taviraservices.pt/business-home-services-tavira/) ·
[The Gardener & Co](https://www.thegardenerandcompany.pt/en/home) ·
[Garden Builders](https://gardenbuilders.co.uk/) ·
[Dan Pearson](https://www.danpearsonstudio.com/) ·
[Tully](https://www.tullylandscapes.ie/) ·
[Evergreen](https://evergreenlandscapes.ie/) ·
[Lotus](https://lotuslandscapedesign.ie/) ·
[Highlands](https://highlandslandscaping.com/) ·
[Rolling Stone](https://rollingstonelandscapes.com/)
