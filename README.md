# Cardápio com Pedidos

**Autor do projeto e da documentação: Matheus Luiz Fonseca Santos**

Aplicação web de cardápio digital com pedido pelo cliente, pensado para
restaurantes, bares e estabelecimentos de atendimento em mesa. O cliente
consulta o cardápio, monta o pedido e envia; bebidas caem na **copa** e
comidas caem na **cozinha**, cada estação com seu status de preparo.

> Estado atual: protótipo funcional de teste online (GitHub Pages), com
> cardápio de exemplo e dados guardados no armazenamento local do
> navegador (`localStorage`). Não é ainda o sistema de produção: login
> social, banco de dados e sincronização entre aparelhos entram nas
> próximas fases descritas abaixo.

Endereço de teste esperado (GitHub Pages):
<https://mathfonseca-devops.github.io/cardapio-com-pedidos/>

## Desenho aprovado

O sistema terá ambientes separados, de acordo com quem está logado:

### 1. Cliente
- Login com plataformas válidas e gratuitas de validação: **Google** e
  **Facebook** (Instagram não é indicado como login de site, por suas
  limitações). Telefone com código pode entrar como alternativa.
- Ao logar, o acesso do cliente já fica validado com o **cartão de
  consumo** entregue na entrada; basta cadastrar a **mesa** para pedir.
- Cardápio por categoria, com foto, preço e busca.
- Pedido por toque e, em fase posterior, por voz em português.
- Acompanhamento do pedido e **histórico de consumo da visita**.
- Chamar atendente e pedir a conta pelo próprio cardápio.

### 2. Recepção
- Tela própria para cadastrar o cartão de consumo com os dados do
  cliente: **nome, CPF e telefone**.
- O cartão é validado com o cliente na entrada do estabelecimento.
- Em cada visita o cliente pode sentar em mesa diferente e receber
  cartão diferente; o histórico dele continua no cadastro.

### 3. Copa e cozinha
- Painel de pedidos recebidos, separado por estação: bebidas na copa,
  comidas na cozinha.
- Status por estação: novo → preparando → pronto → entregue.
- Login **local de funcionário**, criado pelo caixa/dono. Cada papel
  (copa, cozinha, caixa, recepção) só enxerga sua tela.

### 4. Caixa
- Fecha a conta pelo valor da **comanda** e da **mesa**.
- O cliente valida e entrega o cartão no caixa para finalizar a conta;
  depois do fechamento o cartão é liberado para outra visita.
- Cadastra os logins locais dos funcionários.
- Couvert e taxa de serviço sempre claros antes do fechamento.

## Comanda: QR Code ou NFC?

Decisão do desenho: **QR Code no cartão de consumo**.

- Mais barato: cartão impresso com número e QR Code.
- Funciona em qualquer celular, sem depender de NFC ligado.
- Se o cartão se perder, o caixa bloqueia e emite outro.
- NFC fica como evolução futura, usando o mesmo número de comanda,
  para quem quiser a leitura por aproximação.

## Ciclo da visita

1. Cliente chega e a recepção entrega o cartão de consumo.
2. Recepção cadastra/valida o cartão com nome, CPF e telefone.
3. Cliente loga (Google/Facebook) e o acesso fica ligado ao cartão.
4. Cliente informa a mesa e faz os pedidos pelo cardápio.
5. Cada pedido cai na copa ou na cozinha, com status próprio.
6. O histórico de consumo da visita fica guardado com o cliente.
7. No caixa, o cliente valida/entrega o cartão, a conta é fechada
   pela comanda e pela mesa, e o cartão é liberado.
8. Na visita seguinte, mesa e cartão podem ser outros; o histórico
   anterior continua no cadastro do cliente.

## Privacidade e regras

- CPF e telefone são dados pessoais: guardar só o necessário, exibir
  mascarados nas telas e nunca expor em repositório público.
- Preço, couvert e taxa de serviço sempre visíveis antes de confirmar.
- Pedido só vai para copa/cozinha após confirmação do cliente.
- Nada é cobrado sem o caixa fechar a conta.
- Login de funcionário é local e criado pelo caixa/dono; senha nunca
  é compartilhada entre papéis.
- Integrações futuras com plataformas de delivery somente por acesso
  oficial ou integradora, nunca raspando painel de terceiros.
- Este projeto é desenho e código próprios; não copia código, telas
  ou marca de sistemas de cardápio de terceiros.

## O que o protótipo atual faz

A página `index.html` deste repositório é um teste funcional em um
único arquivo, sem servidor:

- Cardápio de exemplo por categorias, com preços e estação
  (copa/cozinha) de cada item.
- Carrinho com quantidades, observação, número da mesa e número do
  cartão/comanda.
- Envio do pedido, que aparece na tela de pedidos separado em
  **Copa** e **Cozinha**, com botões de status.
- Tela de recepção de demonstração para vincular cartão a cliente
  (nome, CPF e telefone são mascarados antes de guardar; use apenas
  dados fictícios no teste).
- Tela de caixa de demonstração com comandas abertas e fechamento.
- Tudo fica no `localStorage` do navegador: serve para testar o fluxo
  em um aparelho, não sincroniza entre celulares.

## Próximas fases

1. Backend com banco de dados e sincronização em tempo real entre
   cliente, recepção, copa, cozinha e caixa.
2. Login do cliente com Google e Facebook.
3. Login local de funcionários com papéis, criado pelo caixa.
4. Comanda por QR Code impresso e leitura pela câmera.
5. Cadastro real de cardápio, preços, fotos e disponibilidade.
6. Pedido por voz em português como ajuda, sem substituir o toque.
7. Relatórios do dia, impressora de cozinha/copa e pagamento.

## Como testar

Abra o endereço do GitHub Pages acima, monte um pedido na aba do
cliente, informe mesa e cartão, envie e veja o pedido cair na aba
Copa/Cozinha. Se o endereço ainda não abrir, ative o Pages em
**Settings → Pages → Deploy from a branch → main / (root)**.

---

Projeto e documentação de **Matheus Luiz Fonseca Santos**.
