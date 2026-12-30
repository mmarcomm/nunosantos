# O caminho até ao contacto — segunda visita

**30 de dezembro de 2026.** Tema de quarta-feira. A primeira visita foi a 16 de dezembro
(`2026-12-16-caminho-contacto.md`), e uma das suas conclusões já foi corrigida a 24 de dezembro.

A 16 de dezembro contei **quantos** campos os formulários pedem. Nunca li **o que perguntam**.
É esse o buraco que hoje se fecha: não o tamanho do formulário, mas o conteúdo das perguntas.

Importa porque o Nuno não recebe formulários. Recebe mensagens de WhatsApp com um texto já
escrito por nós. Esse texto é o nosso formulário — e o que ele pergunta foi decidido sem
olhar para o que o mercado pergunta.

---

## Como medi

Dezassete negócios de jardinagem e paisagismo, em cinco geografias:

| geografia | negócios |
|---|---|
| Algarve | Nuno Santos, Tavira Services, The Gardener & Company, Jardim Vista |
| Portugal (norte) | Neoturf, Landlab, Like Garden |
| Irlanda | Evergreen, Lotus, Tully |
| Reino Unido | Garden Builders, Dan Pearson Studio, Rolling Stone |
| Estados Unidos | Anderson, Chapel Valley, Highlands, Lifescape |

Para cada um: descarreguei a página inicial com `curl`, procurei nela a ligação para a página
de contacto, descarreguei-a também, e depois **abri as duas no Chromium** e li os campos do DOM
já construído — `input`, `select` e `textarea` —, iframes incluídos, com a etiqueta que cada um
mostra ao visitante (`<label>`, `aria-label`, `placeholder`, ou o texto imediatamente à volta).
Desdupliquei por nome de campo, porque uma página que serve o mesmo formulário duas vezes, uma
para telemóvel e outra para computador, conta uma vez só.

Só conta como campo o que está **visível** no primeiro ecrã do formulário. Contei à parte o que
existe no DOM mas está escondido.

**Excluí da contagem a Land & Houses Algarve.** Li-a, tem catorze campos na página de contacto,
mas é uma agência imobiliária: o formulário pergunta tipo de imóvel, zona e escalão de preço de
compra. Não é um pedido de orçamento de jardinagem e misturá-lo falsearia tudo.

### Três coisas que o método apanhou e que teriam dado números errados

1. **O Lifescape não tem 26 campos.** A leitura crua do DOM dá 26, com 18 obrigatórios. Mas é um
   formulário **condicional**: mostra **6 campos**, e só depois de se escolher o ramo em
   «Interested In» é que aparecem os restantes — fiz isso no browser e passa a **12**. Os outros
   catorze pertencem a ramos que nunca aparecem ao mesmo tempo. É exactamente o erro que cometi a
   23 de dezembro com o Tagus Property, onde contei o mesmo formulário duas vezes.
2. **O Rolling Stone não tem 20 campos obrigatórios em 10 campos.** Era o que a leitura estática
   do HTML dava, por contar o formulário duplicado. No DOM real são **10 campos, 8 obrigatórios**.
3. **O que parecia um formulário na página inicial do Highlands era o cursor de um vídeo** — um
   `<input type="range">` chamado «Seek». Teria entrado na conta como campo de formulário.

### O que não consegui ler

- **The Gardener & Company**: `/en/contact` devolve 404. O formulário que medi está na página
  inicial, `/en/home`.
- **Dan Pearson Studio**: `/contact` devolve 404, e o sitemap de páginas tem cinco entradas,
  nenhuma de contacto.
- **Garden Builders**: `/contact/` devolve 200 mas serve a página inicial (confirmei pelo
  `<title>`). O sitemap de páginas tem quinze entradas, nenhuma de contacto.

---

## A primeira descoberta: há cinco perguntas em que o mercado concorda, e nós fazemos três

Dos treze negócios com formulário:

| pergunta | pede | obrigatória em |
|---|---|---|
| Nome | **13 de 13** | 11 |
| Email | **13 de 13** | 12 |
| Uma caixa de texto livre | **13 de 13** | 3 |
| Telefone | **11 de 13** | 9 |
| Onde fica a propriedade | **10 de 13** | 6 |
| Que trabalho quer | 8 de 13 | 2 |
| Orçamento | 4 de 13 | 1 |
| Como nos conheceu | 4 de 13 | 3 |
| Fotografias do jardim | 3 de 13 | 0 |
| Para quando | **1 de 13** | 1 |

Cinco perguntas são praticamente universais: **nome, email, uma caixa livre, telefone e onde fica
a propriedade**. Depois há uma descida abrupta.

E aqui está o que não esperava: **as três perguntas que mais ajudariam alguém a orçamentar um
jardim são as três mais raras.** Orçamento, 4 em 13. Fotografias, 3 em 13. Para quando, 1 em 13 —
só o Rolling Stone pergunta quando o cliente quer a obra feita, e torna-a obrigatória.

Um orçamento de jardinagem depende do tamanho do terreno, do estado em que está e da frequência
da manutenção. Nenhuma dessas três coisas é perguntada de forma estruturada por mais de 8 dos 13.
O que o mercado recolhe é **quem é a pessoa e como lhe telefonar**, e deixa o resto para a visita.

Isto reenquadra uma coisa que escrevi a 16 de dezembro. Nesse dia chamei «portagem» aos
formulários longos e tratei o número de campos como um custo. É verdade, mas é meia verdade: a
maioria destes formulários não é longa por pedir muito sobre o jardim — é longa por pedir muito
sobre a **pessoa** (morada completa, código postal, estado, país). O Highlands pede seis campos
só para a morada.

### O que isto diz sobre a nossa mensagem já escrita

| versão | o que pergunta | das 5 |
|---|---|---|
| `nunosantos.info`, em produção hoje | *Location · Approximate size · What I need* | **3** |
| PR #9 e o redesenho do PR #31 | *I'd like · Location* | **2** |

A versão que está no ar **faz mais uma pergunta** do que a que está por integrar. A versão mais
recente foi escrita a 7 de dezembro a pedido teu, com o texto exacto que indicaste, e nesse
processo perdeu-se o «Approximate size».

Nota honesta: **«tamanho aproximado» não é perguntado por nenhum dos treze.** Portanto não posso
dizer que a versão em produção segue o mercado — ela faz uma pergunta que o mercado não faz.
Posso dizer que faz mais uma pergunta útil para orçamentar, e que o mercado, nesse ponto
específico, talvez esteja simplesmente a deixar dinheiro em cima da mesa.

O que falta à mensagem, das cinco universais, é o **nome de quem escreve**. O WhatsApp entrega o
número de telefone automaticamente, portanto telefone e «como contactar» estão resolvidos à
nascença — é a grande vantagem estrutural deste canal. Mas o Nuno recebe «Olá Nuno, gostaria de:»
sem saber com quem fala.

---

## A segunda: quatro dos dezassete não têm formulário nenhum — e dois deles são os mais prestigiados

| quem | como se contacta |
|---|---|
| **Nuno Santos**, Algarve | WhatsApp com mensagem já escrita; um toque, sem navegar |
| **Neoturf**, Porto | morada, email, dois telefones e um **fax**; a página assina «© NEOTURF 2017» |
| **Garden Builders**, Londres | telefone e email; nenhuma página de contacto nas 15 do sitemap |
| **Dan Pearson Studio**, Londres | nenhuma página de contacto nas 5 do sitemap |

Isto desfaz a ideia de que um formulário é obrigatório. O Dan Pearson Studio é provavelmente o
nome mais conhecido de toda a amostra e **não tem sequer uma página de contacto**. O Garden
Builders, que a 16 de dezembro medi com o botão de contacto a 7247px de altura, também não tem.

A leitura razoável é que estes dois trabalham por recomendação e por encomenda grande, e que um
formulário lhes traria pedidos que não querem. É uma escolha, não um descuido.

A Neoturf é outra coisa. É a empresa portuguesa mais citada em listas do sector, e a sua página
de contactos é uma morada, dois números e um fax, com o rodapé parado em 2017.

Somos o quarto. E, dos quatro, somos o único cujo canal **leva mesmo a uma conversa num toque**.

---

## A terceira: só cinco dos dezassete deixam enviar a partir da página inicial

Medi também as páginas iniciais, para saber se é preciso navegar antes de poder escrever.

| tem formulário de pedido na própria página inicial | não tem |
|---|---|
| Tavira Services (5 campos) · The Gardener & Company (5) · Evergreen (4) · Lotus (6) · Anderson (**21**) | os outros doze |

**Cinco em dezassete.** Os restantes obrigam a um clique de navegação, carregar outra página, e só
depois escrever.

Três coisas a reter daqui:

- O **Anderson** põe vinte e um campos visíveis na página inicial — mais do que na sua própria
  página de «design questionnaire», que tem dez.
- Dois dos cinco são do **Algarve**: o Tavira Services e o The Gardener & Company. Localmente, pôr
  o formulário na primeira página é o padrão maioritário (2 dos 3 algarvios com formulário).
- O Landlab e o Like Garden têm uma caixa de email na página inicial, mas é **newsletter**, não
  pedido de orçamento. Contei-as como não tendo.

Nós não temos formulário em página nenhuma, mas o botão está no cabeçalho e leva ao WhatsApp
directamente: **zero navegações**. Continua a ser o caminho mais curto da amostra, e isso não
mudou desde 16 de dezembro.

---

## Três coisas que vale a pena citar textualmente

**O Tavira Services pergunta onde é o trabalho com uma lista de sete aldeias**, não com uma caixa
de texto:

> Tavira · Cabanas de Tavira · Santa Luzia · Conceição · Luz de Tavira · Santo Estêvão · Other

É o nosso concorrente mais directo e resolveu assim o problema de saber se o trabalho cai na área
servida. A nossa mensagem diz apenas «Location:» e deixa o cliente adivinhar o que escrever.

**O Tully, em Dublin, é o único que pede fotografias e plantas com instruções:**

> Upload some photos of your garden or space (max 2)
> Upload any plans of your site and house

**E o Rolling Stone, em «como nos conheceu», já lista um assistente de IA entre as oito opções:**

> Past Client or Friend Referral · Google · LinkedIn · Signage · Print media · Social media ·
> **AI assistant (e.g. Chat GPT, Claude)** · Architect or Builder

Verifiquei o valor no HTML:
`value="AI assistant (e.g. Chat GPT, Claude) "`. É a primeira vez que vejo isto num formulário
deste sector, e é o único sinal em toda a amostra de que alguém está a medir pedidos vindos daí.

---

## Uma coisa escondida em dois sítios

Dois formulários têm campos que existem no DOM mas não aparecem no primeiro ecrã:

- O **Anderson** pergunta «tem orçamento definido?» com sim/não, e tem um campo de **escalão de
  orçamento** escondido, que presumo aparecer ao escolher «sim».
- O **Landlab** tem um campo **«Localização»** escondido, que presumo ligado à escolha em
  «Assunto».

Não cliquei nestes dois para confirmar — confirmei o do Lifescape, que era o que distorcia um
número que eu ia publicar. Registo os outros como presentes mas não verificados.

---

## O que levaria daqui

**1. Pôr o nome na mensagem já escrita.** É a única das cinco perguntas universais que falta e
que o WhatsApp não resolve sozinho. Uma linha.

**2. Trocar «Location:» por uma lista de localidades**, como o Tavira Services faz. Numa mensagem
de WhatsApp isso é uma linha com as opções separadas, e quem escreve apaga as que não servem.
Resolve o problema de saber se o trabalho cai entre Vila Real de Santo António e Faro antes de
alguém se deslocar.

**3. Repor «tamanho aproximado»**, que a versão em produção tem e a versão por integrar perdeu.
Com a ressalva acima: nenhum dos treze pergunta isto, por isso é uma aposta, não uma imitação.

**4. Pedir uma fotografia.** Só 3 dos 13 pedem, mas nós temos uma vantagem que eles não têm:
**no WhatsApp anexar uma fotografia é trivial** e já está na mão de quem escreve. Num formulário
é um campo de upload que as pessoas evitam. Esta é a única recomendação em que a diferença de
canal inverte o que o mercado faz.

Juntando as quatro, a mensagem passaria de duas linhas para cerca de cinco. **Não tenho como medir
se isso aumenta ou reduz os pedidos** e digo-o claramente: uma mensagem já escrita longa pode
parecer trabalho de casa na janela de uma conversa. O argumento a favor é que cada uma destas
linhas é uma coisa que o Nuno teria de perguntar de qualquer maneira, e que uma troca de mensagens
a menos é uma visita marcada mais cedo.

## O que NÃO levaria

**Um formulário.** Dos dezassete, quatro não têm nenhum, e dois desses quatro são os nomes mais
conhecidos da amostra. Acrescentar um formulário ao site daria um segundo caminho a competir com
o WhatsApp, mais código para manter, e um sítio novo onde chega spam. O canal actual já entrega o
número de telefone automaticamente, que é a pergunta obrigatória em 9 dos 13 formulários.

**Perguntar o orçamento.** 4 em 13, e nos quatro casos são escalões de obra grande — o Tully começa
em 5 000 € e vai a 100 000 €, o Rolling Stone começa em 250 000 €. São empresas de projecto e
construção de jardim. Para manutenção recorrente de casas de férias, pedir um escalão de orçamento
na primeira mensagem afasta.

---

## Ressalvas, ditas por mim

- **Dezassete não é uma amostra estatística.** São dezassete negócios que escolhi, e a leitura por
  geografia assenta em grupos de dois a quatro. O Reino Unido tem **um único** formulário na
  amostra, por isso a média de 9,0 é literalmente o Rolling Stone, e não deve ser lida como «o
  Reino Unido pergunta mais».
- **A classificação das perguntas é minha.** Escrevi primeiro um classificador automático por
  expressões regulares e **errou em seis dos treze sítios** — meteu o escalão de orçamento do
  Rolling Stone em «que trabalho», a «Área do jardim» do Tully em «onde fica», e a opção
  «Referral» em «outro». Deitei-o fora e classifiquei à mão a partir das etiquetas lidas, que
  ficam registadas no ficheiro de dados.
- **Medi o que o formulário pede, não o que acontece a seguir.** Não submeti nenhum formulário:
  seria enviar pedidos falsos a empresas reais. Portanto não sei o que cada um responde, nem se
  responde.
- **«Obrigatório» é o que o DOM declara**, não o que o servidor valida. O Lotus mostra «(required)»
  em quatro etiquetas e não marca nenhum campo como obrigatório no HTML.

---

## Fontes

Todas verificadas a responder 200 hoje.

| negócio | página lida |
|---|---|
| Nuno Santos | https://nunosantos.info/ |
| Tavira Services | https://taviraservices.pt/contacts/ |
| The Gardener & Company | https://www.thegardenerandcompany.pt/en/home |
| Jardim Vista | https://jardimvista.com/contacts/ |
| Neoturf | https://neoturf.pt/pt/contactos |
| Landlab | https://www.landlab.pt/pt/contactos |
| Like Garden | https://likegarden.pt/contactos/ |
| Evergreen | https://evergreenlandscapes.ie/contact/ |
| Lotus | https://lotuslandscapedesign.ie/contact |
| Tully | https://www.tullylandscapes.ie/contact/ |
| Garden Builders | https://gardenbuilders.co.uk/page-sitemap.xml |
| Dan Pearson Studio | https://www.danpearsonstudio.com/page-sitemap.xml |
| Rolling Stone | https://rollingstonelandscapes.com/contact |
| Anderson | https://www.andersonlandscape.com/design-questionnaire/ |
| Chapel Valley | https://www.chapelvalley.com/contact |
| Highlands | https://highlandslandscaping.com/contact |
| Lifescape | https://lifescapecolorado.com/contact-us/ |
| *(excluída)* Land & Houses Algarve | https://www.landandhousesalgarve.com/contact_us.aspx |

Desenho: `2026-12-30-caminho-contacto-2.svg` e `.png`.
