# O caminho até ao contacto

Pesquisa do dia — quarta-feira, 16 de dezembro de 2026. Tema da rotação: o caminho até ao
contacto — quantos passos, formulário contra mensagem, e o que perguntam antes de
orçamentar.

Continuação de [`estudo-referencias.md`](estudo-referencias.md) e do
[fluxograma](fluxo-objectivos.svg), onde este caminho é o percurso principal e a razão de
ser do site.

![A portagem antes de falar com alguém](2026-12-16-caminho-contacto.png)

---

## Primeiro, a avaria de ontem: resolveu-se

Ontem escrevi que `nunosantos.info` tinha deixado de resolver no Google Public DNS e no
Cloudflare — 0 respostas em 12 consultas a cada um. **Voltei a medir hoje, do mesmo modo:
12 em 12 nos dois.** O site responde `200`.

Não sei se foi resolvido por alguém ou se passou sozinho, e isso importa: **os dois
servidores de nomes do domínio continuam a ser a mesma máquina**, `81.88.57.96`. A causa
não desapareceu, só a consequência. A recomendação de ontem mantém-se de pé.

Aproveitei para confirmar o resto em produção: `/` responde `200`; `/pt/`,
`/robots.txt`, `/sitemap.xml` e `/404.html` continuam todos em `404`. São quinze dias de
trabalho que nunca chegaram ao ar.

---

## Como medi

Abri as quinze páginas de entrada e as quinze páginas de contacto **num browser a sério**,
não no HTML servido. Faz diferença: a Highlands não tem formulário nenhum no HTML que o
servidor manda, e tem **dezasseis perguntas** depois de o JavaScript correr. Se eu tivesse
contado só o HTML, teria publicado que a Highlands não pede nada — e seria o contrário da
verdade.

Contei **perguntas**, não campos: um grupo de cinco botões de escalão de orçamento é uma
pergunta, não cinco. E contei como obrigatória a pergunta que o HTML marca como tal.

---

## A primeira descoberta: somos os únicos com WhatsApp onde se carrega

**Um site em quinze tem uma ligação de WhatsApp em que se pode carregar. É o nosso.**

Isto merece cuidado, porque há um quase-caso. A **Tavira Services**, concorrente directa e
a trabalhar nas nossas terras, escreve «WhatsApp» duas vezes na página de contacto — tem
um campo chamado *"Phone / WhatsApp"* e diz, dentro da caixa de texto:

> "Describe the job — photos help. **You can also WhatsApp us a photo.**"

Mas não há uma única ligação `wa.me` na página. Quem lê tem de copiar um número e abrir a
aplicação à mão. **Eles falam de WhatsApp; nós somos o único sítio onde se carrega e a
conversa abre.**

O objectivo do negócio, escrito no fluxograma, é pedidos de orçamento por WhatsApp ou
telefone. Nesse caminho concreto, estamos sozinhos — e é raro poder escrever isso nesta
pesquisa.

---

## A segunda: a portagem que os outros cobram

Onze dos quinze pedem para preencher um formulário. A **mediana é de 7 perguntas, 4 delas
obrigatórias**.

No topo:

| site | obrigatórias | de |
|---|---|---|
| Highlands (Denver) | **10** | 16 |
| Rolling Stone (Sydney) | **8** | 10 |
| Anderson (Austin) | **7** | 10 |
| Landlab (Portugal) | 6 | 6 |

A Highlands exige **nome, apelido, telefone, e-mail, morada, cidade, estado, código
postal, mensagem e «como nos conheceu»** antes de deixar enviar. Dez campos obrigatórios —
incluindo a morada completa da casa — para fazer uma pergunta a um jardineiro.

**Oito dos onze pedem morada ou código postal; seis tornam-no obrigatório.** Para o nosso
cliente — alguém que está em Inglaterra ou na Alemanha e cuja casa no Algarve está vazia —
escrever a morada completa num formulário para desconhecidos é um pedido pesado.

**Em três dos quinze sites consegue-se chegar a uma pessoa sem preencher nada:** o nosso,
o da Garden Builders e o da Lotus. Em dois não há canal directo nenhum na página de
entrada — nem telefone, nem e-mail, nem WhatsApp: **Jardim Vista** e **Neoturf**.

---

## A terceira: ninguém diz quando responde

Procurei três promessas simples no caminho do contacto:

| o que dizem | de 15 |
|---|---|
| Horário de atendimento | 6 |
| Visita ou orçamento sem custo | 3 |
| **Quando respondem** | **1** |

E essa uma é vaga. É a Tavira Services, com *"We respond promptly in English and
Portuguese"*. **Nenhum dos quinze diz um prazo concreto.** Nem «no mesmo dia», nem «em 24
horas», nem «no próximo dia útil».

É o mesmo padrão de ontem, noutro sítio: um campo vazio que ninguém ocupa. Quem escrever
*"respondo no próprio dia"* — e cumprir — fica sozinho a dizê-lo.

A Garden Builders faz a versão mínima disto, e custa uma linha:

> "GET IN TOUCH — **Monday to Friday: 9am – 5pm** · Call: 020 3982 7261"

O horário ao lado do número responde, sem prometer nada, à pergunta que a pessoa tem na
cabeça: *se eu ligar agora, atende alguém?*

---

## Uma ideia que vale a pena roubar: preparar a visita

A Highlands, que é quem cobra a portagem mais pesada do grupo, tem a seguir a melhor ideia
que encontrei hoje — uma página inteira chamada **"Prepare For Your Estimate"**, com um
lugar no menu:

> "We want to give you the most accurate estimate possible, and **a little preparation
> goes a long way**. […] 1. Define Your Goals and "Must-Haves" […] 2. Gather Inspiration
> (Photos & Styles)"

É a única página dos quinze que trata a visita como uma coisa para a qual o **cliente**
também se prepara. Inverte o papel: em vez de pedir dados, explica como tirar mais partido
do encontro.

Para nós não daria uma página — daria **três linhas** junto ao botão: o que ter à mão
quando o Nuno chegar, e que fotografias ajudam se a pessoa não estiver cá. Resolve o
problema do cliente ausente, que é o nosso cliente.

---

## Um defeito nosso, encontrado a medir

O primeiro botão de contacto da nossa página — o do cabeçalho fixo, o que está sempre à
vista — **não tem nome nenhum para quem usa leitor de ecrã, em telemóvel**.

A prova, medida e não estimada:

- A regra `.head-cta span{display:none}` esconde a palavra «WhatsApp» **abaixo dos 561px**
  de largura, ou seja, em todos os telemóveis. Confirmei a largura exacta percorrendo
  320px a 820px, um pixel de cada vez.
- O ícone tem `aria-hidden="true"`, como deve ter.
- A ligação não tem `aria-label` nem `title`.

Resultado: `display:none` tira o texto da árvore de acessibilidade, o ícone está
escondido de propósito, e não sobra nada. A 375px o texto da ligação é literalmente `""`.
A 768px é `"WhatsApp"`.

Está assim **no site ao vivo e também no PR #9**. Não lhe toquei — hoje é dia de pesquisa
— mas fica registado: é uma linha de código, e é no botão mais importante do site.

**O que o PR #9 já resolve, a bem:** no site ao vivo o número de telefone só existe no
rodapé, a **3720px** do topo. No PR #9 passa a três ligações, uma delas **acima da dobra**,
a 607px. Quem prefere telefonar a escrever deixa de ter de percorrer a página inteira.

---

## O que levaria daqui

**1. Dizer quando se responde.** Uma frase ao lado do botão. É a coisa mais barata do
documento e **catorze dos quinze não a têm**. Precisa de uma decisão do Nuno sobre o que
consegue cumprir, não de código.

**2. Dizer o horário.** Seis em quinze dizem-no; nós não. «Segunda a sábado, 8h–18h», ou o
que for verdade.

**3. Continuar sem formulário.** Esta pesquisa não encontrou razão nenhuma para
acrescentar um. O caminho curto é a nossa vantagem medida, não uma falta.

**4. Pedir fotografia na mensagem já preenchida.** Só **um em onze** pede fotografias
(a Tully, por upload). O nosso texto pré-preenchido do WhatsApp já diz *"Hello Nuno, I'd
like: / Location:"* — acrescentar uma linha a convidar uma fotografia aproveita o canal
que os outros não têm. A Tavira Services percebeu a ideia e não tem como a executar.

**5. Dar nome ao botão do cabeçalho.** O defeito acima.

---

## O que NÃO levaria

- **Perguntar o orçamento.** Cinco dos onze fazem-no, em escalões — a Tully vai de
  «5-10K» a «50-100K». Faz sentido para quem projecta jardins de raiz com meses de obra.
  Para manutenção quinzenal de um jardim de casa de férias, perguntar o orçamento antes de
  ver o jardim afasta quem só queria saber quanto custa cortar a relva.
- **Perguntar «como nos conheceu».** Três em quinze; a Highlands torna-a **obrigatória**.
  É uma pergunta que serve a empresa, não o cliente, e está no caminho dele.

---

## Ressalvas, ditas por mim

**A contagem de obrigatórias segue o HTML, não o texto.** A **Lotus** escreve
«(required)» no rótulo de três campos sem os marcar como tal no código — aparece aqui com
zero obrigatórias, e na prática pede três. A **Land and Houses** tem catorze perguntas e
nenhuma marcada: ou valida do lado do servidor, ou não valida.

**Mede-se o caminho mais curto.** Contei o percurso entrada → página de contacto. Quem
esconda um segundo formulário mais fundo no site aparece aqui com menos do que tem.

**Não submeti nenhum formulário.** Não ia enviar pedidos falsos a empresas reais, por isso
não sei o que acontece depois de carregar em enviar — nem se as obrigatórias são mesmo
exigidas.

**Catorze dos quinze sites são os mesmos de ontem**, para que os números se possam
comparar de um dia para o outro. Acrescentei o **Peter Donegan** (Dublin) à busca e
excluí-o: o site está alojado num serviço de músicos e o caminho de contacto é um botão
«Book Now» de outra plataforma, que não se compara com o resto.

---

## Fontes

As quinze páginas de entrada e as respectivas páginas de contacto, abertas e renderizadas
hoje:
[nunosantos.info](https://nunosantos.info/) ·
[Jardim Vista](https://jardimvista.com/contacts/) ·
[Tavira Services](https://taviraservices.pt/contacts/) ·
[Land and Houses](https://www.landandhousesalgarve.com/contact_us.aspx) ·
[The Gardener & Co](https://www.thegardenerandcompany.pt/en/home) ·
[Neoturf](https://neoturf.pt/pt/contactos) ·
[Landlab](https://www.landlab.pt/pt/contactos) ·
[Garden Builders](https://gardenbuilders.co.uk/) ·
[Dan Pearson](https://www.danpearsonstudio.com/) ·
[Tully](https://www.tullylandscapes.ie/contact/) ·
[Evergreen](https://www.evergreenlandscapes.ie/contact-us/) ·
[Lotus](https://lotuslandscapedesign.ie/contact) ·
[Highlands](https://www.highlandslandscaping.com/contact) e
[Prepare For Your Estimate](https://www.highlandslandscaping.com/prepare-for-your-estimate) ·
[Anderson](https://www.andersonlandscape.com/design-questionnaire/) ·
[Rolling Stone](https://rollingstonelandscapes.com/contact)
