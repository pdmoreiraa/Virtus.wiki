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



<img alt="tela-finalizar" src="https://github.com/user-attachments/assets/a760211c-0196-451b-b6c7-2f5956241691" />


<img alt="form-endereco" src="https://github.com/user-attachments/assets/2be76f37-6734-4d2a-9f3d-d1fa954747bf" />


<img alt="form-cartao" src="https://github.com/user-attachments/assets/ffcfa8ae-eaff-407b-a3bb-df4db55c72bd" />


<img alt="tela-finalizar-preenchida" src="https://github.com/user-attachments/assets/cdf36021-fc51-4359-92f4-cae40592af12" />


<img alt="tela-finalizar-pix" src="https://github.com/user-attachments/assets/9fb2cb59-973e-4148-bf15-6d7255857bb6" />


<img alt="tela-pix" src="https://github.com/user-attachments/assets/cb160e65-f0af-4058-a937-705fa11a8cee" />


<img alt="tela-finalizar-cartao" src="https://github.com/user-attachments/assets/3c401e77-7842-4ba0-8185-5c2a5ecc2621" />


<img alt="tela-cartao" src="https://github.com/user-attachments/assets/341dd36a-9621-4506-b102-94607dd3095a" />


<img alt="menu-usuario" src="https://github.com/user-attachments/assets/2ca36a78-9fa5-4670-be2f-b2cdb2bd4969" />


<img alt="tela-usuario pedido" src="https://github.com/user-attachments/assets/4b59678e-9721-4dd2-b6e6-a78e89000687" />


<img alt="tela-usuario-perfil" src="https://github.com/user-attachments/assets/1654b81a-b898-4692-a352-ac1518e1017c" />


<img alt="tela-login" src="https://github.com/user-attachments/assets/1ce7781b-1d24-4fda-b7d9-a4315dbe5a37" />


<img alt="menu-admin" src="https://github.com/user-attachments/assets/6149293f-54e5-4973-9f8e-c749e0f92412" />

