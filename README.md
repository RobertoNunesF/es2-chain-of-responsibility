# Chain of Responsibility: a linha de separação da arrozeira

Trabalho de **Padrões de Desenvolvimento** da disciplina de Engenharia de Software II (ADS, Senac).

O padrão escolhido é o **Chain of Responsibility**, um padrão comportamental do catálogo GoF. Para apresentá-lo, contamos a história de um engenho de arroz que precisa separar o grão bom de tudo o que não deve ir para o pacote.

A analogia parte de uma linha de beneficiamento real. Os nomes e a ordem das máquinas foram conferidos com quem trabalha numa arrozeira.

Os slides estão em [`slides.pdf`](slides.pdf).

---

## A história

### 1. Personagem e cenário

Seu Ari tem um engenho de arroz pequeno, de família. Ele compra o arroz dos produtores da região, limpa o grão e vende ensacado para os mercados da cidade. O que ele quer é simples: que o pacote chegue ao mercado só com grão bom.

No começo, a limpeza era feita à mão. O arroz chegava da lavoura e uma turma sentava numa mesa comprida, catando punhado por punhado o que não prestava.

### 2. O problema

O engenho cresceu. Agora chegam mais caminhões por dia, e o arroz vem cada vez mais misturado: galho, cascalho, prego e parafuso das máquinas da lavoura, pedra, grão que continuou com casca, grão quebrado, grão amarelado.

Os compradores também começaram a exigir mais. O supermercado devolve a carga se encontrar grão amarelo ou gessado. Outro cliente só aceita arroz inteiro, sem quebrado.

Cada pessoa da mesa precisa conhecer todos os defeitos e conferir todos eles em cada punhado. Quanto mais arroz e mais exigências, mais lenta a mesa fica e mais erros passam.

### 3. A tentativa ingênua

Seu Ari escreve uma lista enorme e prega na parede: "se tiver galho, tira; se tiver pedra, tira; se tiver casca, tira; se estiver quebrado, tira; se estiver amarelo, tira...". Todo mundo na mesa precisa decorar a lista inteira.

Isso não se sustenta. A cada exigência nova de um comprador, a lista muda e todos precisam reaprender. Ninguém fica bom em nada, porque cada um precisa saber de tudo. E a mesa vira o gargalo do engenho: os caminhões ficam esperando no pátio.

### 4. A virada

Seu Ari troca a mesa por uma **linha de máquinas**, cada uma especialista em **um único** problema:

- a **peneira de pré-limpeza** tira as impurezas maiores: galho, cascalho, prego, parafuso, plástico;
- o **separador de marinheiro** tira o grão que continuou com casca;
- o **saca-pedra** tira as pedras;
- o **trieur** separa o grão inteiro do quebrado (o canjicão);
- a **eletrônica** tira o grão defeituoso, amarelo ou gessado.

Cada máquina faz uma única pergunta: *"isso é comigo?"*. Se é, ela tira o grão da linha, e ele não segue adiante. Senão, deixa passar para a próxima. O que é retirado não vai para o lixo: o canjicão é reaproveitado e o farelo vira óleo ou ração.

O caminhoneiro só despeja o arroz na moega. Ele não precisa saber qual máquina vai tirar o quê. O que nenhuma máquina retirou chega ao fim da linha, e é o grão bom, que vai para a caixa e depois para o pacote.

Quando um comprador novo exige um padrão de formato, sem grão "gordinho", Seu Ari não muda nenhuma máquina. Ele só coloca um **separador de perfil** na linha.

### 5. A revelação

Isso é o **Chain of Responsibility**: um pedido percorre uma corrente de responsáveis. Cada um decide se trata o pedido ou se o passa adiante, e quem faz o pedido não precisa saber quem vai tratá-lo.

A ligação de cada elemento está na [tabela abaixo](#tabela-de-ligação).

### 6. A moral

Em software, o padrão aparece sempre que um pedido precisa passar por uma série de verificações independentes:

- **Middlewares do Express** (e de outros frameworks web, como Laravel e ASP.NET): uma requisição HTTP passa por uma fila de funções `(req, res, next)`, como `auth` e `throttle`. Cada middleware pode barrar a requisição, respondendo por exemplo com um 401 ou um 429, ou chamar `next()` para passá-la ao próximo. O `next()` é o transportador da arrozeira, e a rota no fim da fila é a caixa: só chega lá a requisição que nenhum middleware barrou.
- **Tratamento de exceções**: uma exceção sobe pela pilha de chamadas até encontrar alguém que a trate.
- **Eventos em interfaces gráficas**: um clique num botão sobe para o painel e depois para a janela, até que algum deles responda.

Vale usar quando há várias regras de tratamento independentes, que mudam com o tempo ou cuja ordem precisa ser configurável. Atrapalha quando há só dois ou três casos fixos, ou quando é obrigatório garantir que todo pedido seja tratado (veja [pontos fracos](#pontos-fracos)).

---

## A linha real

Esta é a linha completa da arrozeira que inspirou a história:

| # | Etapa | O que faz | Papel no padrão |
|---|---|---|---|
| 1 | Moega | Recebe o arroz do caminhão, ainda com impurezas | Onde o cliente entrega o pedido |
| 2 | Peneira de pré-limpeza | Tira impurezas maiores (galho, cascalho, prego, parafuso, plástico), casca solta e alguns quebrados | **Elo da corrente** |
| 3 | Caixas de espera | Guardam o arroz já pré-limpo | Armazenamento |
| 4 | Descascador | Tira a casca | Transforma todo grão |
| 5 | Separador de marinheiro | Tira o grão que continuou com casca | **Elo da corrente** |
| 6 | Saca-pedra | Tira as pedras | **Elo da corrente** |
| 7 | Silo de espera | Guarda os grãos | Armazenamento |
| 8 | Brunidor | Tira o farelo | Transforma todo grão |
| 9 | Polidor | Faz o polimento | Transforma todo grão |
| 10 | Separador de perfil | Separa por formato (ex.: grãos mais gordinhos) | **Elo da corrente** |
| 11 | Trieur | Separa o inteiro do quebrado (canjicão) | **Elo da corrente** |
| 12 | Eletrônica | Tira grãos defeituosos (amarelo, gessado) | **Elo da corrente** |
| 13 | Caixa | Guarda o grão bom até o empacotamento (bag, pacote, saco ou granel) | Fim da corrente |

Descascador, brunidor e polidor **não** são elos da corrente. Eles trabalham sobre **todo** grão e deixam todos seguirem, então não decidem nada. Esse comportamento lembra mais o Decorator (veja [Chain × Decorator](#chain-of-responsibility--decorator)).

### Fotos da linha

Fotos tiradas na arrozeira, na ordem da linha, usadas com autorização da empresa. A placa do caminhão foi borrada.

| Etapa | Fotos |
|---|---|
| Moega | <img src="imagens/01-moega-caminhao.jpeg" width="180"> <img src="imagens/02-moega-descarga.jpeg" width="180"> |
| Peneira de pré-limpeza | <img src="imagens/03-peneira-pre-limpeza.jpeg" width="180"> |
| Caixas de espera | <img src="imagens/04-caixas-de-espera.jpeg" width="180"> <img src="imagens/10-boca-caixa-de-espera.jpeg" width="180"> |
| Descascador | <img src="imagens/05-descascador.jpeg" width="180"> |
| Separador de marinheiro | <img src="imagens/06-separador-de-marinheiro.jpeg" width="180"> <img src="imagens/07-separador-de-marinheiro-mesas.jpeg" width="180"> |
| Saca-pedra | <img src="imagens/08-saca-pedra.jpeg" width="180"> |
| Silo de espera | <img src="imagens/09-silo-de-espera.jpeg" width="180"> |
| Brunidor | <img src="imagens/11-brunidor.jpeg" width="180"> |
| Polidor | <img src="imagens/12-polidor.jpeg" width="180"> |
| Separador de perfil | <img src="imagens/13-separador-de-perfil.jpeg" width="180"> <img src="imagens/14-separador-de-perfil-peneira.jpeg" width="180"> |
| Grãos retirados pelo separador de perfil | <img src="imagens/15-separador-de-perfil-retirados-1.jpeg" width="180"> <img src="imagens/16-separador-de-perfil-retirados-2.jpeg" width="180"> |
| Trieur | <img src="imagens/17-trieur.jpeg" width="180"> |
| Eletrônica | <img src="imagens/18-eletronica.jpeg" width="180"> |
| Grãos defeituosos retirados pela eletrônica | <img src="imagens/19-eletronica-defeituosos.jpeg" width="180"> |
| Caixa | <img src="imagens/20-caixa.jpeg" width="180"> |

---

## Sem o padrão e com o padrão

| | Sem o padrão: a mesa de catação | Com o padrão: a linha de máquinas |
|---|---|---|
| Quem conhece as regras | Um único lugar (a lista na parede) conhece **todas** | Cada máquina conhece só a **sua** |
| Quem faz o pedido | Precisa de alguém que saiba de tudo | Só entrega na moega, o primeiro elo |
| Exigência nova | Muda a lista de todo mundo | Entra uma máquina nova e as outras não mudam |
| Mudar a ordem | Reescrever a lista | Reposicionar as máquinas |
| Em código | Um único método com um `if/else` enorme | Vários objetos pequenos, cada um com uma referência ao próximo |

---

## Tabela de ligação

| Na história | No padrão |
|---|---|
| "Uma máquina que olha o grão e decide se o problema é com ela" | **Handler** (a interface comum) |
| Peneira de pré-limpeza, separador de marinheiro, saca-pedra, separador de perfil, trieur, eletrônica | **Handlers concretos** |
| O transportador que leva o grão de uma máquina para a próxima | **Handler base** (guarda a referência ao próximo elo e repassa o pedido) |
| O grão que entra na linha | **Requisição** |
| O caminhão despejando na moega | **Cliente** (envia o pedido ao primeiro elo, sem saber quem vai tratar) |
| A pedra ou o canjicão sendo retirados da linha | O handler **trata** a requisição e interrompe a passagem |
| O grão bom chegando à caixa | Requisição que percorreu a corrente toda sem ser tratada por nenhum elo |
| Colocar um separador de perfil na linha | Adicionar um handler novo sem alterar os existentes |
| A mesa de catação com a lista enorme na parede | A solução **sem o padrão** (condicionais concentradas num único lugar) |

---

## Pontos fortes e fracos

### Pontos fortes

- **Desacopla quem pede de quem trata.** O caminhoneiro não sabe qual máquina vai tirar o quê.
- **Responsabilidade única.** Cada máquina cuida de um problema só.
- **Aberto para extensão.** Dá para incluir, retirar ou reordenar elos sem mexer nos outros (princípio aberto/fechado).
- **Corrente configurável.** A mesma linha pode ser montada de jeitos diferentes conforme o comprador.

### Pontos fracos

- **A ordem importa.** A peneira de pré-limpeza fica antes do descascador, e a eletrônica, que é a máquina mais fina, fica no fim. Se a ordem estiver errada, a corrente se comporta mal, mesmo com cada elo correto.
- **Nada garante que o pedido seja tratado.** Se aparecer um defeito que nenhuma máquina reconhece, ele vai parar no pacote. Em software, o pedido chega ao fim da corrente sem ninguém tratar.
- **Difícil de depurar.** Quando algo dá errado, é preciso seguir o pedido elo por elo para descobrir onde ele foi (ou não foi) tratado.
- **Custo de percorrer a corrente.** Correntes longas fazem cada pedido passar por muitos elos.
- **Exagero para casos simples.** Para dois ou três casos que nunca mudam, um `if` resolve melhor.

### Chain of Responsibility × Decorator

A própria arrozeira mostra os dois:

- O **brunidor** e o **polidor** agem sobre **todo** grão e passam todos adiante. Cada etapa acrescenta algo e repassa, como as camadas de um **Decorator**.
- O **saca-pedra**, o **trieur** e a **eletrônica** podem **tratar e parar o fluxo**: a pedra retirada não chega à máquina seguinte. Isso é o **Chain of Responsibility**.

---

## Roteiro dos slides

| # | O que aparece | Palavra | Momento |
|---|---|---|---|
| 1 | Engenho de arroz pequeno | — | 1 |
| 2 | Mesa comprida com pessoas catando grão | — | 1 |
| 3 | Caminhão descarregando na moega (duas fotos) | Safra | 2 |
| 4 | Mão cheia de arroz misturado com galho, prego e cascalho | — | 2 |
| 5 | Lista enorme pregada na parede | — | 3 |
| 6 | Mesa soterrada de arroz | — | 3 |
| 7 | Linha de máquinas (os cinco elos iniciais, em ordem) | Linha | 4 |
| 8 | Grão defeituoso retirado pela eletrônica | — | 4 |
| 9 | Máquina nova entrando na linha | Nova | 4 |
| 10 | A caixa que guarda o grão bom | — | 4 |
| 11 | Corrente cujos elos são máquinas, despejando arroz num saco | Chain of Responsibility | 5 |
| 12 | Requisição atravessando "portões" | Express | 6 |
| 13 | Balança | Quando? | 6 |
| 14 | Créditos | (livre) | — |

---

## Fontes das imagens

| Slide | Imagem | Fonte |
|---|---|---|
| 1 | [`slide-01-engenho.png`](imagens/slide-01-engenho.png) | Gerada por IA (ChatGPT, OpenAI), nov. 2026. Prompt em [`prompts-imagens.md`](prompts-imagens.md) |
| 2 | [`slide-02-mesa-catacao.png`](imagens/slide-02-mesa-catacao.png) | Gerada por IA (ChatGPT, OpenAI), nov. 2026. Prompt em [`prompts-imagens.md`](prompts-imagens.md) |
| 3 | [`01-moega-caminhao.jpeg`](imagens/01-moega-caminhao.jpeg) e [`02-moega-descarga.jpeg`](imagens/02-moega-descarga.jpeg) | Foto da arrozeira, nov. 2026, com autorização da empresa (placa borrada) |
| 4 | [`slide-04-punhado-misturado.png`](imagens/slide-04-punhado-misturado.png) | Gerada por IA (ChatGPT, OpenAI), nov. 2026. Prompt em [`prompts-imagens.md`](prompts-imagens.md) |
| 5 | [`slide-05-lista-parede.png`](imagens/slide-05-lista-parede.png) | Gerada por IA (ChatGPT, OpenAI), nov. 2026. Prompt em [`prompts-imagens.md`](prompts-imagens.md) |
| 6 | [`slide-06-mesa-soterrada.png`](imagens/slide-06-mesa-soterrada.png) | Gerada por IA (ChatGPT, OpenAI), nov. 2026. Prompt em [`prompts-imagens.md`](prompts-imagens.md) |
| 7 | Os cinco elos iniciais da linha, em ordem: [`03`](imagens/03-peneira-pre-limpeza.jpeg), [`06`](imagens/06-separador-de-marinheiro.jpeg), [`08`](imagens/08-saca-pedra.jpeg), [`17`](imagens/17-trieur.jpeg) e [`18`](imagens/18-eletronica.jpeg) | Fotos da arrozeira, nov. 2026, com autorização da empresa |
| 8 | [`19-eletronica-defeituosos.jpeg`](imagens/19-eletronica-defeituosos.jpeg) | Foto da arrozeira, nov. 2026, com autorização da empresa |
| 9 | [`slide-09-maquina-nova.png`](imagens/slide-09-maquina-nova.png) | Gerada por IA (ChatGPT, OpenAI), nov. 2026. Prompt em [`prompts-imagens.md`](prompts-imagens.md) |
| 10 | [`20-caixa.jpeg`](imagens/20-caixa.jpeg) | Foto da arrozeira, nov. 2026, com autorização da empresa |
| 11 | [`slide-11-corrente.png`](imagens/slide-11-corrente.png) | Gerada por IA (ChatGPT, OpenAI), nov. 2026. Prompt em [`prompts-imagens.md`](prompts-imagens.md) |
| 12 | [`slide-12-portoes.png`](imagens/slide-12-portoes.png) | Gerada por IA (ChatGPT, OpenAI), nov. 2026. Prompt em [`prompts-imagens.md`](prompts-imagens.md) |
| 13 | [`slide-13-balanca.png`](imagens/slide-13-balanca.png) | Gerada por IA (ChatGPT, OpenAI), nov. 2026. Prompt em [`prompts-imagens.md`](prompts-imagens.md) |
| 14 | [`slide-01-engenho.png`](imagens/slide-01-engenho.png), escurecida, como fundo dos créditos | Gerada por IA (ChatGPT, OpenAI), nov. 2026. Prompt em [`prompts-imagens.md`](prompts-imagens.md) |

As fotos da arrozeira foram usadas com autorização da empresa.

---

## Referências

- REFACTORING GURU. *Chain of Responsibility*. Disponível em: <https://refactoring.guru/pt-br/design-patterns/chain-of-responsibility>.
- GAMMA, Erich; HELM, Richard; JOHNSON, Ralph; VLISSIDES, John. *Design Patterns: Elements of Reusable Object-Oriented Software*. Addison-Wesley, 1994.
- GUERRA, Eduardo. *Design Patterns com Java: projeto orientado a objetos guiado por padrões*. Casa do Código.

## Autor

- Roberto Nunes Ferreira

Repositório: <https://github.com/RobertoNunesF/es2-chain-of-responsibility>
