# Logo abaixo segue as telas do sistema e a explicação:

### 1 – Tela Inicial

<img alt="tela-inicial" src="https://github.com/user-attachments/assets/6107ad89-29a2-404b-9cfa-da02da3efdc6" />

Aqui temos a tela inicial do sistema, onde a partir de um loop foreach ele exibe todos os produtos que são chamados por métodos que acionam o banco de dados.

<img alt="image" src="https://github.com/user-attachments/assets/da0d53df-67c1-4662-af10-60d7da4dbd48" />

Esse é o loop responsavél por exibir esses produtos.

<img alt="image" src="https://github.com/user-attachments/assets/bf36add8-7e72-47fc-b9d3-03dcdd6067c1" />

Temos a controller que está somente passando o método do repository TodosProdutos, que justamente retorna os produtos para serem chamados na view, abaixo o método que está no repository:

<img width="811" height="546" alt="image" src="https://github.com/user-attachments/assets/52ea373c-27fe-4116-95e0-48293888c650" />

Basicamente esse método faz um select que traz informações tanto da tabela tbProduto quanto da tabela tbPrdImagem, para que o produto tenha suas imagens e suas informações.


---
### 2 – Detalhes do Produto

<img alt="detalhes-produto" src="https://github.com/user-attachments/assets/624d66aa-bfc1-43aa-bc84-ae72fbe2a10c" />

Nessa tela está todos os detalhes do produto, contendo todas as suas imagens e descrição para que o usuário tenha uma noção melhor do produto. Ele conta com um loop para que apareça todas as suas imagens e também seus tamanhos em estoque.

<img alt="image" src="https://github.com/user-attachments/assets/302535cd-cddb-40d2-a652-b6daf702a8a2" />

No código da view ele está basicamente pegando as informações a partir da model de produtos.

<img alt="image" src="https://github.com/user-attachments/assets/79fd4ef9-d6b9-4d24-8b4a-af70683db1a6" />

Na controller ele apenas chama o produto através do seu Id, para que na view apareça o produto correto, abaixo o método que está no repository:

<img alt="image" src="https://github.com/user-attachments/assets/edf19236-4768-4d2d-a88f-27363504767f" />

Ele realiza um select parecido com o de exibir produtos, o que muda é a limitação para exibir somente o produto certo, através do ID.


---
### 3 – Pesquisa de Produtos
<img alt="pesquisa-produto" src="https://github.com/user-attachments/assets/cad51dc8-8874-42ed-a703-0456cbfec300" />

Aqui temos uma barra de pesquisa que ao clicar em enter ou clicar no ícone de lupa para pesquisar, ele leva para uma view própria de produtos.

<img alt="image" src="https://github.com/user-attachments/assets/296dfb02-f86e-44ab-8401-f6efee44ade3" />

Observe que ele está dentro de um form, justamente para encaminhar para a view Index de produtos.

<img alt="image" src="https://github.com/user-attachments/assets/f74251a3-2a3b-4073-8235-e9dba99262a2" />

Na controller temos novamente o método de exibir todos os produtos, a única mudança está que passamos o parâmetro buscar que acompanha um if para analisar o que foi digitado pelo usuário, nesse caso ele pega o que foi digitado e compara com o nome dos produtos através do atributo PrdNome, se caso tiver produtos com o nome que foi buscado, ele irá exibir na view.


---
### 4 – Carrinho

<img alt="carrinho" src="https://github.com/user-attachments/assets/4ebc606e-c44e-4aa9-b3dd-6379f794e4c6" />

Esse é o ícone de carrinho que possui uma função incrementadora que aumenta de acordo com a quantidade de itens no carrinho.

<img alt="image" src="https://github.com/user-attachments/assets/c38bd159-2fdb-4efa-b742-c66a8b7c00f6" />

Ele se encontra no _layout do site, ou seja, no modelo padrão para todas as telas, no caso está na navbar (barra de navegação). A partir do id CartSize que conseguimos trabalhar com ele.

<img alt="image" src="https://github.com/user-attachments/assets/8cad084e-1afe-455d-838f-730a23d85fe7" />
<img alt="image" src="https://github.com/user-attachments/assets/4a3a58b2-c942-48e6-9ffe-547400fc3a19" />


A escolha feita para fazer esse carrinho funcionar foi através de cookies de sessão. Basicamente são dados que ficam armazenados temporariamente no navegador enquanto o usuário utiliza o sistema. Acima está o javascript responsável por fazer o carrinho funcionar no lado do cliente, seria a parte "dinâmica" do carrinho.

***

<img alt="tela-carrinho" src="https://github.com/user-attachments/assets/20e3bc3d-02c7-427e-974e-7cae0a7f5568" />

Aqui temos a view do carrinho, onde exibe todos os itens que foram adicionados para compra pelo usuário.

<img alt="image" src="https://github.com/user-attachments/assets/08960a35-c84d-41dc-ada5-c3e6dff815aa" />

No código dessa view há um loop foreach para que ele exiba automaticamente todos os itens em questão e isso se torna possível através de uma classe que fica na parte de serviços chamada ArmazenarCarrinho, além do javascript para que os itens apareçam.

<img alt="image" src="https://github.com/user-attachments/assets/6639ffc0-85ca-4f06-a0c4-29e27c981657" />

Como dito antes, os itens são armazenados através de cookies e essa classe lê eles e nos auxilia a organizar e manter essa lógica em um único lugar.

<img alt="image" src="https://github.com/user-attachments/assets/318f3cd5-11db-4ccc-9682-f664894fb457" />

Na controller ela somente obtém esses itens através da classe ArmazenarCarrinho.


---
### 5 – Registrar Usuário
<img alt="tela-registrar" src="https://github.com/user-attachments/assets/46c93634-f3b6-4883-a15e-baf424fd4278" />

Aqui está uma view com um formulário para registrar um novo usuário, conta com verificação em todos os campos para garantir que o usuário insira as informações certas.

<img alt="image" src="https://github.com/user-attachments/assets/6980f8ff-5400-474f-9d6c-6680b79971c0" />

Esse é um exemplo dos campos de email, nome e sobrenome. Todos os campos funcionam da mesma forma, então basta duplicá-los e mudar somente o aspfor para o atributo desejado que armazenará determinada informação para enviar ao banco de dados. Exemplo, se eu tenho um campo de telefone, meu aspfor terá UsuTelefone. O prefixo Usu foi usado para facilitar a identificação.

<img alt="image" src="https://github.com/user-attachments/assets/e89b47e8-3931-4b04-b0b4-dbd6b59d2b0e" />

Aqui temos a controller que possui as Session.String, e nela consguimos guardar informações do usuário enquanto ele utiliza o sistema, ele é fundamental para os próximos passos.


---
### 6 – Carrinho Logado
<img alt="tela-carrinho-logado" src="https://github.com/user-attachments/assets/fa1ed379-b0c7-45b7-ae5d-87170a54df55" />

Com o usuário logado conseguimos visualizar o subtotal dos itens e aparece a opção de finalizar a compra.

<img alt="image" src="https://github.com/user-attachments/assets/ece08e31-c99c-4708-b66a-12a093903e0b" />

No código ele apenas verifica se o usuário está logado a partir da Session.String que foi definida anteriormente e fornece as opções de finalizar caso esteja. Ao clicar em finalizar o usuário é levado para a view correspondente.


---
### 7 – Finalizar Pedido
<img alt="tela-finalizar" src="https://github.com/user-attachments/assets/a760211c-0196-451b-b6c7-2f5956241691" />

Aqui está a tela de finalizar o pedido, nela tem como adicionar endereços e cartões através de modais, que serão mostrados posteriormente. Também conta com a possibilidade de finalizar seu pedido com pix.

<img alt="image" src="https://github.com/user-attachments/assets/9e1e8412-1e19-484b-b2cc-71f2b96b3cdc" />

Na controller ele carrega as informações do usuário através da Session.String para garantir que ele esteja logado e lista tanto os endereços quanto os cartões caso o usuário já tenha essas informações salvas em sua conta.


---
<img alt="form-endereco" src="https://github.com/user-attachments/assets/2be76f37-6734-4d2a-9f3d-d1fa954747bf" />

Esse é o modal de endereço, ele é basicamente um formulário flutuante que evita do usuário ser redirecionado para uma tela de adicionar endereço, isso deixa a experiência mais intuitiva.

<img alt="image" src="https://github.com/user-attachments/assets/f0f5aee5-6fa9-4667-8a64-e679f11348c5" />

Ele funciona da mesma forma de outros formulários, porém ele é possível a partir do framework bootstrap, que permite criá-lo. Cada campo possui a mesma sequência, o que muda é somente o value e o name, para que ele chegue no lugar certo no banco de dados.

<img alt="image" src="https://github.com/user-attachments/assets/c487fe07-cded-44c8-8402-4919b6021d02" />
<img alt="image" src="https://github.com/user-attachments/assets/7134f90d-c8f4-4d17-9e38-9c4dadb5b3e3" />

Na controller há o método HttpPost para salvar esse endereço, além disso ele chama o repository para salvar o endereço no banco de dados:

<img alt="image" src="https://github.com/user-attachments/assets/61d2afd5-3d14-44f2-9f78-37d8e7dcbd09" />

Ele realiza um insert na tabela tbEndereco e vincula com o usuário a partir do atributo UsuarioId.

---
<img alt="form-cartao" src="https://github.com/user-attachments/assets/ffcfa8ae-eaff-407b-a3bb-df4db55c72bd" />

Esse modal funciona da mesma forma que o anterior.

<img alt="image" src="https://github.com/user-attachments/assets/30b04018-0e88-482b-8258-3c7aa95056c8" />

Esse é o modal em si e todos os campos possuem a mesma sequência, o que muda é o name e value para chegar certo no banco de dados.

<img width="754" height="635" alt="image" src="https://github.com/user-attachments/assets/d3092ea3-9a33-413e-96ae-282ac1d1be34" />
<img width="737" height="493" alt="image" src="https://github.com/user-attachments/assets/37f0e2dc-6138-44ac-a5b4-68e98eb2c03e" />

Na controller há o método httpPost além de chamar o repository para salvar o cartão:

<img width="602" height="135" alt="image" src="https://github.com/user-attachments/assets/c54c0eef-1c36-46d8-a903-3425db0a0cee" />

Ele realiza um insert na tabela tbCartao e vincula com o usuário a partir do atributo UsuarioId.

---
<img alt="tela-finalizar-preenchida" src="https://github.com/user-attachments/assets/cdf36021-fc51-4359-92f4-cae40592af12" />

Aqui está a tela de finalizar pedido preenchida contendo endereço e cartão.

<img alt="image" src="https://github.com/user-attachments/assets/a7ba3f2d-ab72-41a5-8091-bb4f032f643d" />

A tela toda está dentro de um form post, que permite enviar esses dados para o sistema. Tanto o endereço quanto os métodos de pagamento são selecionáveis e são essenciais para finalizar o pedido. Acima está apenas a parte da direita que informa subtotal, frete, valor total e desconto no pix, além do botão de "usar esse método de pagamento" que verifica as informações para prosseguir.

<img alt="image" src="https://github.com/user-attachments/assets/449442ca-14d4-4ca1-aced-fc751989a0df" />

Nessa primeira parte da controller ela verifica se tudo está devidamente certo, verifica se o usuário está logado, verifica se há um endereço selecionado e se foi selecionado um método de pagamento. Além disso obtém os itens do carrinho novamente para que ele possa ser armazenado nos dados do pedido no banco de dados.

<img alt="image" src="https://github.com/user-attachments/assets/e8c2060a-ce75-47a5-b15f-4b64dde2b646" />

Em seguida ele calcula os valores dos itens e verifica se caso o método de pagamento for cartão ele deve definir o id dele no pedido. Depois ele cria uma instância da classe Pedido, no caso um novo objeto Pedido na memória.

<img width="558" height="512" alt="image" src="https://github.com/user-attachments/assets/29be69be-c221-4ec2-b982-7fb21c6bce4d" />

Por fim, se tudo estiver correto ele adiciona o novo pedido no banco de dados através do método AdicionarPedido:

<img alt="image" src="https://github.com/user-attachments/assets/4048e687-d424-42b2-981e-e99ea91a2a52" />

Aqui o insert é realizado tanto na tabela tbPedido quanto na tabela tbItemPedido, que armazena os itens do pedido separadamente. O foreach serve para repetir esse insert na tabela tbItemPedido se tiver mais de um item.


---
### 8 – Finalizar Pedido Pix
<img alt="tela-finalizar-pix" src="https://github.com/user-attachments/assets/9fb2cb59-973e-4148-bf15-6d7255857bb6" />

A tela ficará dessa forma se tudo estiver correto e se o método pix estiver selecionado.

<img width="926" height="250" alt="image" src="https://github.com/user-attachments/assets/60648393-52b3-4e80-ab76-068be927bfaa" />

No código ele apenas possui um input que permite selecioná-lo e nele há o valor "pix", o que ajuda o sistema identificar o método de pagamento selecionado.

<img alt="tela-pix" src="https://github.com/user-attachments/assets/cb160e65-f0af-4058-a937-705fa11a8cee" />

Essa é a tela de pagamento do pix, nela possui o valor, qr code e código pix.

<img alt="image" src="https://github.com/user-attachments/assets/b6ca286e-4519-4aba-a88e-b6304e2c5489" />
<img alt="image" src="https://github.com/user-attachments/assets/03ca9df2-d48c-4046-90c8-ce642d279a9a" />

No código ele apenas apresenta algumas informações através da model e no final possui um form post para enviar as informações.

<img alt="image" src="https://github.com/user-attachments/assets/24fcc85d-766f-4bf2-9c8a-44e0e5907992" />

Na controller ele carrega todas as informações para garantir que funcione normalmente e também passa a instância da classe Carrinho.


<img width="550" height="624" alt="image" src="https://github.com/user-attachments/assets/e830c61f-cec0-4bc5-8dda-ef675601be14" />

Já no método HttpPost ele apenas muda o status do pedido quando o usuário clica em "Já realizei o pagamento" e redireciona para a view Index da HomeController.


---
### 9 – Finalizar Pedido Cartão
<img alt="tela-finalizar-cartao" src="https://github.com/user-attachments/assets/3c401e77-7842-4ba0-8185-5c2a5ecc2621" />

Se caso for selecionado o método de cartão, o usuário poderá definir a quantidade de parcelas.

<img alt="image" src="https://github.com/user-attachments/assets/e1060c9b-f584-4c9f-9b23-77028e6bec5b" />
<img alt="image" src="https://github.com/user-attachments/assets/c492938e-38b2-4505-b42c-c1414f276950" />

Nesse bloco é onde aparece todos os cartões salvos, além da div oculta de parcelas, que aparece só quando o cartão é selecionado.

<img alt="tela-cartao" src="https://github.com/user-attachments/assets/341dd36a-9621-4506-b102-94607dd3095a" />

Essa é a tela de pagamento do cartão, nela possui o número do pedido, valor e quantidade de parcelas.

<img alt="image" src="https://github.com/user-attachments/assets/ef486bb7-9ae5-4edf-a6ce-ae22922bcd8b" />

No código ele traz informações através da model e um botão HttpPost de confirmação.

<img alt="image" src="https://github.com/user-attachments/assets/ad369f86-3e66-47e1-8619-9b6c7b5cb8ed" />

Na controller ele também carrega as informações de sessão para garantir que tudo esteja certo.

<img width="519" height="470" alt="image" src="https://github.com/user-attachments/assets/80dc4a1a-868a-4d95-9d27-4b451412b50e" />

Nesse método httpPost ele apenas altera o status do pedido.


---
### 10 – Menu do Usuário
<img alt="menu-usuario" src="https://github.com/user-attachments/assets/2ca36a78-9fa5-4670-be2f-b2cdb2bd4969" />

Aqui o usuário tem a opção de ver seus pedidos, seu perfil ou fazer logout.


<img alt="image" src="https://github.com/user-attachments/assets/7df27016-e00e-461a-9ffa-2981a251f138" />

a partir da verificação de sessão de usuário, é possível identificar o tipo dele, seja administrador ou usuário normal, que é o caso e fornece as opções correspondentes.


---
### 11 – Pedido do Usuário

<img alt="Captura de tela 2025-11-30 150014" src="https://github.com/user-attachments/assets/cd29658a-c6b6-4e9b-82c2-31a6885e1816" />

Aqui temos a tela de vizualizar todos os pedidos da sua conta.

<img alt="image" src="https://github.com/user-attachments/assets/e021fd9d-1fe2-4ed8-9642-ff7b559a87b7" />

No código da view ela conta com um loop foreach para exibir todos os pedidos do usuário, além de um botão para ver detalhes do pedido.

<img alt="image" src="https://github.com/user-attachments/assets/7d4033be-b7cc-4504-a1bf-ffcdbd0c31d4" />

Na controller ele verifica se o usuário está logado e confere seu id para realizar a chamada do método ObterPedidosDoUsuario para que apareça todos os pedidos relacionados aquele usuário.

<img alt="image" src="https://github.com/user-attachments/assets/53242650-483a-4e12-a7e9-ed39de90d4a4" />

No repository ele conta com dois selects, um para trazer todas as informações do pedido e o outro para listar todos os pedidos do usuário.

<img alt="tela-usuario pedido" src="https://github.com/user-attachments/assets/4b59678e-9721-4dd2-b6e6-a78e89000687" />

Aqui temos a tela de ver o pedido feito pelo usuário, nela contém tudo relacionado ao pedido além de status para que ele veja o andamento do pedido.

<img alt="image" src="https://github.com/user-attachments/assets/b657d7d9-db3b-4e6b-993a-dda9f0eae65e" />
<img alt="image" src="https://github.com/user-attachments/assets/e39cae3d-b4cb-40b0-a4a0-0d380472a03d" />

No código todas as informações são trazidas da model e ele conta com um loop foreach para mostrar todos itens do pedido.

<img width="397" height="178" alt="image" src="https://github.com/user-attachments/assets/efe9c405-be18-47b3-a69e-8257e2765b4b" />

Na controller ela apenas chama um método do repository para obter o pedido através do id.

<img alt="image" src="https://github.com/user-attachments/assets/f9a2cec6-29c1-48b0-9c99-2f642086ccbd" />
<img alt="image" src="https://github.com/user-attachments/assets/63b8263e-703a-4f56-a1be-c6176ba3cd6f" />

Esse método é dividido em duas partes, primeiro ele traz todas as informações relacionadas ao pedido através desse select que conta com todas as tabelas necessárias e após isso faz outro select para trazer os itens correspondentes ao pedido.


---
### 12 – Perfil do Usuário
<img alt="tela-usuario-perfil" src="https://github.com/user-attachments/assets/1654b81a-b898-4692-a352-ac1518e1017c" />

Aqui é onde o usuário pode visualizar e editar todas as suas informações.

<img alt="image" src="https://github.com/user-attachments/assets/5b2c3491-a799-4b77-9a29-141f12f46c65" />

Ele segue a lógica para todas as informações e o que muda é apenas o @Model, que você insere o atributo desejado.

<img alt="image" src="https://github.com/user-attachments/assets/47a7d51f-52fc-49a1-8c18-5d4602d3f213" />

Na controller apenas carrega as informações do usuário através do método ObterPorId.

<img width="539" height="108" alt="image" src="https://github.com/user-attachments/assets/942013da-08f8-4340-a2f5-7a6969d4a5cb" />

Esse é o método que seleciona o usuário a partir do id de sessão dele.



---
### 13 – Login
<img alt="tela-login" src="https://github.com/user-attachments/assets/1ce7781b-1d24-4fda-b7d9-a4315dbe5a37" />

Aqui é a tela de login caso o usuário já seja cadastrado no sistema. Ele deve apenas inserir seu email e senha para logar no site.

<img alt="image" src="https://github.com/user-attachments/assets/b6a9fcca-2611-4e30-b566-86540892aeba" />

Essa é a estrutura da view de login.

<img alt="image" src="https://github.com/user-attachments/assets/de34f979-4608-4b0a-afe9-95779774b151" />

Na controller há o método ObterPorEmailESenha, que justamente verifica se o usuário já existe no sistema ou se seu email e senha estão corretos.

<img alt="image" src="https://github.com/user-attachments/assets/8eb18ce4-213c-409f-a3dc-9dd2f4d2afc6" />

Aqui ele apenas faz um select na tabela de usuários a partir de uma cláusula where que verifica se tanto o email quanto a senha estão corretos.



---
### 14 – Menu Admin
<img alt="menu-admin" src="https://github.com/user-attachments/assets/6149293f-54e5-4973-9f8e-c749e0f92412" />

Esse é o menu caso um administrador esteja logado no sistema. Ele conta com opções como Produtos e Pedidos, para gerenciá-los.



---
### 15 – Gerenciar Pedidos Admin
<img alt="Captura de tela 2025-11-30 145941" src="https://github.com/user-attachments/assets/bc5aeda3-3ade-4744-ba84-33b0b44f96ff" />

Aqui temos a tela de vizualizar todos os pedidos de todos os usuários.

<img width="895" height="575" alt="image" src="https://github.com/user-attachments/assets/4e5495dd-631e-4c96-a7f8-ad98812a8e04" />


No código da view ela conta com um loop foreach para exibir todos os pedidos de todos os usuários, além de um botão para ver detalhes do pedido.

<img alt="image" src="https://github.com/user-attachments/assets/81550045-7f77-41a9-a105-7427341d2eed" />

Na controller ele realiza a chamada do método ObterTodosPedidospara que apareça todos os pedidos de todos os usuários.

<img alt="image" src="https://github.com/user-attachments/assets/859eaf3e-b77d-400d-892a-488d72de2c1c" />
<img alt="image" src="https://github.com/user-attachments/assets/5e27a6eb-9280-47da-be26-2ffb43c6bf6e" />

No repository ele conta com dois selects, um para trazer todas as informações do pedido e do usuário e o outro para obter todos os itens e produtos.

<img alt="Captura de tela 2025-11-30 145924" src="https://github.com/user-attachments/assets/0e408891-263d-4714-8694-b99d93135e90" />

Aqui temos a tela de ver o pedido feito pelo usuário, nela contém tudo relacionado ao pedido além das informações do próprio usuário e o status do andamento do pedido.

<img width="931" height="636" alt="image" src="https://github.com/user-attachments/assets/828f8a75-0b86-4e59-9985-b4ed74f7d989" />
<img width="677" height="312" alt="image" src="https://github.com/user-attachments/assets/db2abefa-7218-4c92-8557-673e3f920c91" />
<img width="631" height="451" alt="image" src="https://github.com/user-attachments/assets/0c4761d8-6f89-477f-9b5f-b49821cb9802" />


O código possui 3 partes, uma para exibir informações do pedido, outra para informações do cliente e por fim a exibição dos produtos adquiridos.

<img alt="image" src="https://github.com/user-attachments/assets/324a45ae-dcc4-45be-891b-11d64cb45c53" />

Na controller ela apenas chama um método do repository para obter o pedido através do id.

<img alt="image" src="https://github.com/user-attachments/assets/f9a2cec6-29c1-48b0-9c99-2f642086ccbd" />
<img alt="image" src="https://github.com/user-attachments/assets/63b8263e-703a-4f56-a1be-c6176ba3cd6f" />

Esse método é dividido em duas partes, primeiro ele traz todas as informações relacionadas ao pedido através desse select que conta com todas as tabelas necessárias e após isso faz outro select para trazer os itens correspondentes ao pedido.

---
### 16 – Gerenciar Produtos
<img alt="Captura de tela 2025-11-30 145745" src="https://github.com/user-attachments/assets/c5d50957-7e9c-4937-972d-0c1be32cb822" />

Aqui temos a tela de gerenciamento de produtos, os quais aparecem através de um loop e o administrador possui a função de editar, excluir ou adicionar um novo produto.

<img alt="image" src="https://github.com/user-attachments/assets/0ee52ab4-5207-4146-8921-36a1e834f137" />

No código da view também possuímos a funcionalidade de ordenar a partir dos atributos, no caso, nome, esporte, marca e etc. Como dtio anteriormente os produtos aparecem através de um loop foreach.

<img alt="image" src="https://github.com/user-attachments/assets/bc858c3c-2352-4d63-bbb0-ca0be998af30" />

Na controller tem exatamente um método para trazer esses produtos ordenados, em seguida uma funcionalidade de pesquisa e as funções de ordenação dentro de um switch case, onde está as opções de ordenar por nome, marca, categoria, tipo, esporte, preço, cor, data ou id.

<img alt="image" src="https://github.com/user-attachments/assets/3e78a334-e3d0-4870-91dc-08238aa107ae" />

No repository está o método ProdutosOrdenados que organiza eles através de um select em conjunto com a tabela tbPrdImagem.


---
<img alt="Captura de tela 2025-11-30 145816" src="https://github.com/user-attachments/assets/ba04695d-8911-4bbc-a964-39b73cbb8db2" />

Ao clicar em criar produto o sistema te redireciona para essa view que contém um formulário completo extremamente facilitado pensando na rapidez e agilidade de adicionar os produtos no sistema.

<img alt="image" src="https://github.com/user-attachments/assets/1c43ef29-4e61-4c1a-87ad-a936db0195d3" />

Esse é o código do formulário e ele conta com diversos campos de select com as opções prontas somente pro administrador escolher.


<img alt="image" src="https://github.com/user-attachments/assets/aa90f1d8-ad18-4ce4-a9dc-f5b1cf1fa824" />

Na controller ele possui um foreach pensando na inserção de imagens, já que elas podem ser inseridas através de upload no sistema, esses comandos basicamente definem o destino da imagem a partir da url dela, que seria o "nome" da imagem. Após isso ele aciona o método AdicionarProduto para que eles sejam enviados para o banco de dados.

<img alt="image" src="https://github.com/user-attachments/assets/aefd8085-9cbe-42f5-93b6-91492705996a" />
<img width="412" height="303" alt="image" src="https://github.com/user-attachments/assets/f67ef09e-5bd2-4b86-a093-07aa1963abda" />

No repository, o método realiza 3 inserções, na tbProduto com as informações do produto, na tbPrdImagem com as imagens, e na tbEstoque. Isso só se torna possível através do atributo chave ProdutoId, onde as tabelas conseguem se conectar e armazenar as informações do produto de forma organizada.

---


<img alt="Captura de tela 2025-11-30 145838" src="https://github.com/user-attachments/assets/4a8b059d-67b0-4ad1-82cd-3d9edb51d770" />

Aqui temos a tela de editar o produto, funciona da mesma forma que  de criar, porém ela já se encontra com as informações preenchidas e o usuário tem a opção de alterar.

<img alt="image" src="https://github.com/user-attachments/assets/1a0d220c-4a3b-4439-83d7-05aa3c8283bf" />

Esse é o código do formulário e o que permite visualizar as informações que já foram salvas é justamente o name="", que traz as informações do banco.

<img alt="image" src="https://github.com/user-attachments/assets/05a51452-1189-472e-9347-12d6ecf41a2c" />

A controller possui duas partes, primeiro ela traz as informações do produto através do método ProdutosPorId, para que seja exibido ao usuário.

<img alt="image" src="https://github.com/user-attachments/assets/898617e4-2a34-4f25-b53f-ae474e6499ca" />

Esse método consiste exatamente em fazer um select para trazer essas informações do produto, tanto da tbProduto quanto da tbPrdImagem e tbEstoque, a partir do id do produto.

<img width="620" height="655" alt="image" src="https://github.com/user-attachments/assets/5eeeaf02-ce96-41eb-8272-47039459637d" />

Na segunda parte ele realiza um método de update, que vai exatamente nessas informações salvas e apenas alterar elas, no caso nome e etc. Além de novamente possuir um foreach com comandos para inserir mais imagens do produto no sistema.

<img alt="image" src="https://github.com/user-attachments/assets/643e12e1-2ee4-4e93-b5e6-833dfdb702ff" />
<img width="626" height="353" alt="image" src="https://github.com/user-attachments/assets/d78a9680-e12d-4609-92cd-ca902bf5514f" />


Esse método realiza um update na tabela tbProduto e na tabela tbPrdImagem, e se caso a imagem não existir ainda, realiza uma inserção na tabela tbPrdImagem. A mesma coisa acontece com a tabela tbEstoque.

---
<img alt="Captura de tela 2025-11-30 145855" src="https://github.com/user-attachments/assets/301a04ef-8fe9-4cd0-9416-55e32765ceb4" />

Por fim temos o botão de deletar o produto, que exibe essa caixa para confirmar se realmente deseja fazer isso.

<img alt="image" src="https://github.com/user-attachments/assets/3d3532ec-1c12-4e7c-9f34-b6295df1f8de" />

Esse é o código dele e o botão está dentro de um form post, para que seja enviado dados ao servidor.

<img alt="image" src="https://github.com/user-attachments/assets/6b540398-30b3-4a5b-a7ba-4edd35f7e18e" />

Na controller a partir de um HttpPost ele busca o produto em questão através do método ProdutosPorId citado anteriormente e se tudo estiver certo realiza a remoção das imagens no sistema. Após isso aciona o método DeletarProduto, para apagar todos os registros relacionados a aquele produto.

<img alt="image" src="https://github.com/user-attachments/assets/1894d0b3-2c60-40c8-9dd7-668efdcabfb8" />

O que permite a simplicidade nesse método de remoção é o fato das tabelas relacionadas possuírem a regra CASCADE no banco de dados, onde ela define as tabelas de imagem e estoque como filhas, e se caso o registro da tabela pai "tbProduto" for apagado, apaga elas também.