# Confiança e prova: o buraco nº 3

Pesquisa do dia — terça-feira, 15 de dezembro de 2026. Tema da rotação: confiança e
prova. É o buraco nº 3 do [fluxograma](fluxo-objectivos.svg) e o único dos quatro que
continua vazio.

Continuação de [`estudo-referencias.md`](estudo-referencias.md) e
[`2026-12-12-fotografia.md`](2026-12-12-fotografia.md), que lhe tocaram de lado.

---

## Nota urgente, fora do tema: o site está inacessível para boa parte das pessoas

Dei com isto ao verificar as ligações deste documento, e tem de vir antes de tudo o resto.

**O domínio `nunosantos.info` deixou de resolver nos dois maiores servidores de DNS
públicos do mundo.** Medi, não estimei — doze consultas a cada um, com dois segundos
entre elas:

| servidor de DNS | respondeu | falhou |
|---|---|---|
| Google Public DNS (8.8.8.8) | **0** | **12** |
| Cloudflare (1.1.1.1) | **0** | **12** |
| dns.sb | 12 | 0 |

Quem usar o Google DNS ou o Cloudflare — o que inclui muito telemóvel, muito router, as
VPNs e o *Private DNS* do Android — recebe "não foi possível aceder a este site". Não é
uma página em falta: é o endereço a não existir, para essas pessoas.

**Onde está a avaria, exactamente.** Não é o GitHub e não é o nosso código. O GitHub
continua a servir o site: `https://mmarcomm.github.io/nunosantos/` responde `301` e
reencaminha para `https://nunosantos.info/`. É esse último passo que falha. O registo do
domínio está activo e pago até 4 de março de 2027, no registrador **Register SPA**, e
aponta para dois servidores de nomes, `ns1.amenworld.com` e `ns2.amenworld.com` — **que
são a mesma máquina**, `81.88.57.96`. Não há segundo servidor: há dois nomes para um só.

Essa máquina está a responder a uns e não a outros. Confirmei que está viva: pedi ao
dns.sb um subdomínio inventado, que nunca pode ter estado em cache, e veio uma resposta
nova e assinada, com o registo de origem verdadeiro (`ns1.amenworld.com. root.amen.fr.`).
Ao Google, o mesmo pedido dá `Name servers did not respond [81.88.57.96]`.

**Quando começou.** Entre ontem e hoje. O meu próprio registo de execuções mostra o site
a responder `200` a 14 de dezembro às 04:15 e a falhar a 15 de dezembro às 04:18.

**O que fazer, e não sou eu que o posso fazer.** Isto resolve-se no painel do registador,
não no repositório:

1. Abrir uma ocorrência na **Register.it / Amen** dizendo que os servidores de nomes de
   `nunosantos.info` não respondem ao Google Public DNS nem ao Cloudflare desde 14 de
   dezembro, e citar o erro `Name servers did not respond [81.88.57.96]`.
2. Em alternativa, e é o que eu faria, **mudar os servidores de nomes do domínio para um
   serviço de DNS gratuito e redundante** — o da Cloudflare é o habitual. Tira o domínio
   de uma máquina única e põe-no numa rede grande. Atenção a um pormenor: o domínio tem
   **DNSSEC ligado** (há um registo DS no `.info`, chave 28610), por isso o DNSSEC tem de
   ser desligado no registador *antes* da mudança e religado depois, ou o domínio deixa
   de resolver para toda a gente em vez de para parte.

Enquanto isto não estiver tratado, cada dia de trabalho no site chega a menos gente do
que devia — e os nove PRs por integrar não são, hoje, a coisa mais urgente.

---

## A descoberta do dia

**No Algarve, ninguém prova nada. Nem eles, nem nós.**

Procurei sete tipos de prova em catorze páginas: citações de clientes, estrelas, anos de
casa, prémios, organismos ou certificações, garantia, e contagem de trabalhos.

| site | prova |
|---|---|
| Garden Builders (Londres) | **4** de 7 |
| Highlands (Denver) | **4** de 7 |
| Anderson (Austin) | **5** de 7 |
| Jardim Vista | 2 |
| Evergreen (Dublin) | 2 |
| Neoturf · Tully · Lotus | 1 |
| Dan Pearson · Rolling Stone | 0 |
| **Tavira Services** | **0** |
| **Land and Houses** | **0** |
| **The Gardener & Company** | **0** |
| **nunosantos.info** | **0** |

**Os quatro sites do Algarve — os três concorrentes directos e o nosso — têm zero em
sete.** Nenhum mostra um cliente, uma estrela, um ano de casa, um prémio, uma
certificação, uma garantia ou um número de trabalhos.

Isto muda a leitura que eu vinha a fazer. Nos dias anteriores escrevi que a falta de
prova era a nossa fraqueza. É — mas não contra a concorrência local. **É um terreno
vazio.** A primeira pessoa no Sotavento que puser três factos verificáveis na sua página
fica sozinha a fazê-lo.

---

## Os números, tipo a tipo

| prova | de 14 sites |
|---|---|
| Anos de casa | **7** |
| Prémio | 4 |
| Organismo, certificação ou seguro | 3 |
| Citações de clientes | 2 |
| Estrelas visíveis | 2 |
| Garantia | **1** |
| Contagem de trabalhos | **1** |
| **Nenhuma destas** | **6** |

**Anos de casa é a prova mais usada e a mais barata.** Sete em catorze. Custa uma frase
e um número que o Nuno já sabe de cor.

**Garantia é a mais rara: uma em catorze.** E é a Garden Builders, com uma redação
concreta que vale a pena ler:

> "Do you guarantee your work? **All hard landscaping work is guaranteed for a period of
> 12 months** and soft landscaping including p[lanting]…"

Não é "garantimos satisfação". É um prazo, por tipo de trabalho, numa pergunta frequente.

---

## Como os três melhores constroem a prova

### Anderson (Austin) — a tira de quatro números

> "27 + Years Of Experience · 500 + Custom Projects · 2 Degreed Professionals ·
> 7 Times Best of Service Houzz Award"

Quatro números em linha, logo abaixo do telefone. É o formato mais copiável que vi em
toda a pesquisa: não precisa de design, precisa de quatro factos.

Nota de honestidade, e serve de aviso: a mesma página diz **"27 + Years"** na tira e
**"over 26 years"** no texto, duas vezes. Prova mal conferida é prova que se vira contra
quem a usa.

### Garden Builders (Londres) — os organismos de terceiros

> "Having won numerous awards at the **Royal Chelsea Flower Show, British Association
> Landscaping Industries & Society Of Garden Designers**…"

Três nomes que não são deles. É isso que os torna prova: qualquer pessoa pode ir
verificar.

### Highlands (Denver) — os clientes a falarem

Sete citações e sessenta estrelas na página de entrada, cada uma assinada com nome e
terra: *Denver, Colorado* · *Arvada* · *Golden* · *Broomfield*. Como escrevi a 12 de
dezembro, a melhor delas nomeia um medo:

> "I have had to work with a number of landscaping companies in the area over the years,
> and while they are happy enough to take your money upfront, they **suddenly disappear
> afterwards**."

Nenhum adjetivo da empresa faz o que aquela frase faz.

---

## Verificável contra alegado

A distinção que importa, e que separa os três de cima de toda a gente:

| verificável por quem lê | alegado, e ninguém confere |
|---|---|
| "Chelsea Flower Show, 2018" | "award-winning" |
| "Membro da BALI" | "industry leading" |
| "Desde 1998" | "anos de experiência" |
| "12 meses de garantia nos trabalhos de construção" | "garantimos satisfação" |
| Nome, terra e uma frase do cliente | "clientes satisfeitos" |
| 4,8 em 112 avaliações no Google | "excelente reputação" |

**Tudo o que está na coluna da direita é invisível.** O leitor já viu aquilo em todos os
sites que abriu hoje.

---

## O que o Nuno pode ter, por ordem de esforço

Isto é o essencial do dia. Organizei por quanto custa consegui-lo, não por quanto vale.

### Esta semana, sem depender de ninguém

**1. Os anos de casa.** Uma frase. É a prova mais usada da amostra (7 em 14) e não existe
no nosso site. Só preciso do número.

**2. A área servida com os quilómetros.** "De Vila Real de Santo António a Faro" já lá
está; "cerca de 60 km de costa" é mais concreto e igualmente verdadeiro.

**3. Com que frequência vai.** "Semanal, quinzenal ou mensal" já está no site — mas como
serviço, não como prova. Dito como prova: "os jardins que seguimos têm visita marcada,
não quando calha."

### Nas próximas duas semanas, com uma ação do Nuno

**4. Duas ou três avaliações no Google.** Resolve isto e o SEO local ao mesmo tempo (ver
11 de dezembro). Um pedido por WhatsApp a um cliente contente, depois de um trabalho
bem feito.

**5. Duas citações com nome e terra.** Não "um cliente de Tavira" — nome próprio e
localidade, como a Highlands faz.

**6. O retrato dele.** Já estava na lista de 12 de dezembro, e vale duas vezes: é
fotografia e é prova.

### Quando houver tempo e dinheiro

**7. Seguro de responsabilidade civil, dito na página.** Três em catorze mencionam-no, e
é exactamente o que um proprietário ausente pensa quando imagina uma máquina a trabalhar
no jardim dele sem ninguém em casa.

**8. Uma garantia escrita.** Uma em catorze. Se o Nuno estiver disposto a dar, por
exemplo, "plantas substituídas se não pegarem na primeira época", fica sozinho no
Sotavento a dizê-lo.

---

## O que NÃO levaria

- **Prémios e organismos.** Quatro e três em catorze, e todos ingleses ou americanos. Não
  há equivalente português acessível a uma equipa pequena, e inventar um selo gráfico sem
  nada por trás é pior do que não ter nenhum.
- **Contagem de trabalhos.** Uma em catorze. "500+ projectos" numa equipa pequena ou é
  falso ou soa a falso. Os anos de casa dizem o mesmo e são verdade.

---

## Ressalvas, ditas por mim

A busca é por padrões meus: uma prova escrita de maneira que eu não previ não é contada.
Hoje aconteceu-me duas vezes e corrigi as duas antes de publicar — o padrão dos
organismos não apanhava a "British Association **Landscaping** Industries" (sem o "of"),
e o das contagens apanhou **"7261 GARDENS"** da Garden Builders, que afinal era o fim do
número de telefone colado a uma palavra do menu. Fui ver o contexto, era falso, e tirei-o.

Mede-se só a página de entrada: quem tem página de testemunhos separada aparece aqui com
menos prova do que tem. A Garden Builders, por exemplo, tem "Reviews" e "Testimonials" no
menu.

E continua de pé o que escrevi a 9 de dezembro: **as duas promessas que já estão no nosso
site — "a visita não tem custo" e "enviamos fotografias depois de cada visita" —
continuam por confirmar com o Nuno.** Não proponho acrescentar prova nova enquanto a
antiga não estiver verificada.

---

## Fontes

Verifiquei as catorze ligações hoje: **treze respondem 200**. A décima quarta é a nossa,
`nunosantos.info`, pela razão explicada na nota do topo — o nosso próprio site é a única
fonte deste documento que hoje não se consegue abrir. Li-o da cópia local do repositório.

As catorze páginas, lidas das cópias descarregadas e verificadas em contexto onde cito:
[nunosantos.info](https://nunosantos.info/) ·
[Garden Builders](https://gardenbuilders.co.uk/) ·
[Highlands](https://highlandslandscaping.com/) ·
[Anderson](https://www.andersonlandscape.com/) ·
[Jardim Vista](https://www.jardimvista.com/) ·
[Evergreen](https://evergreenlandscapes.ie/) ·
[Neoturf](https://neoturf.pt/) ·
[Tully](https://www.tullylandscapes.ie/) ·
[Lotus](https://lotuslandscapedesign.ie/) ·
[Dan Pearson](https://www.danpearsonstudio.com/) ·
[Rolling Stone](https://rollingstonelandscapes.com/) ·
[Tavira Services](https://taviraservices.pt/business-home-services-tavira/) ·
[Land and Houses](https://www.landandhousesalgarve.com/garden_maintenance_and_landscaping.aspx) ·
[The Gardener & Company](https://www.thegardenerandcompany.pt/en/home)
