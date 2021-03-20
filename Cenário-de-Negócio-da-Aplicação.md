# Cenário de Negócio da Aplicação  

## Análise do cenário de negócio  

A rede IMBags é responsável por fornecer o aluguel de bolsas das melhores marcas e com a maior qualidade para os nossos consumidores. Nossa rede abrange o público voltado a vaidade e admiradores de moda, a fim de complementar a roupa dos nossos usuários ao optarem por nossos produtos. Baseado nas melhores marcas como Gucci, Armani, LW, Chanel, entre muitas outras, nossa rede disponibiliza um vasto leque de opções para todas as idades e gostos! Para efetivar a compra o usuário entra na plataforma, escolhe o modelo que mais lhe agrada, adiciona ao carrinho e assim, segue com a compra. Ao prosseguir, ele é encaminhado para uma página que podemos chamar de resumo de compras, onde ele vê os produtos escolhidos, as datas disponíveis, frete e valor final, nesta aba ele pode selecionar a quantidade dos produtos e remover os itens também. Após a confirmação de que o cliente quer prosseguir com a compra, ele é direcionado para a aba de finalização de compra.  

Ao ser direcionado, caso ele já seja um de nossos clientes e já esteja logado (caso ele não esteja logado, o site neste momento solicita que o usuário faça seu login) o site o encaminha para a aba de finalização. Caso ele ainda não seja nosso cliente, o usuário passa para a etapa de realizar o cadastro em nossa plataforma, assim, ele preenche um formulário com alguns dados pessoais como nome, e-mail, telefone e endereço e ao terminar o cadastro, ele, como agora, um de nossos usuários, é finalmente encaminhado para a página de finalização.  
Nesta última etapa, o usuário informa o método de pagamento e preenche os dados solicitados, como, por exemplo, os dados de cartões crédito/débito; caso já conste essa informação em seu cadastro, o cliente passa para uma etapa de confirmação de dados de pagamento e do endereço para qual será encaminhado o produto. O cliente também tem a opção de direcionar o objeto para um endereço diferente do constatado em seu cadastro e confirma também o nome da pessoa que vai receber o produto, além das datas escolhidas. Ao confirmar estas informações, o cliente finaliza a compra e é só aguardar a confirmação via e-mail e pelo dia da chegada de seu produto. Nossos entregadores levam o produto até você em uma embalagem esterilizada para a sua proteção e para a garantia de qualidade de nossos produtos!  

A motivação maior do nosso projeto é alugar itens de luxo por um valor mais acessível, evitando que os clientes gastem uma grande quantia de dinheiro e depois não utilizem mais esse item com tanta frequência a fim de fazer a compra valer a pena. Assim, os clientes podem ter a experiência de usar um produto que acham legal, bonito e chique em alguma ocasião especial sem ter problemas com alto custo e desperdício de dinheiro, além de colaborar com o ambiente desacelerando a confecção de mais itens desse tipo.  

A IMBags atende em todo o estado de São Paulo de maneira remota.   
 
## Fronteiras do Negócio

* Clientes: pessoas que farão o uso das bolsas via aluguel;
* Administrador: pessoas que administram o negócio, validando cadastro e passando as informações sobre o aluguel para o fornecedor (Funcionário de TI);
* Fornecedor: quem fornece a vasta gama de bolsas para o aluguel;
* Entregador: pessoa que fará a entrega ao cliente e também buscará o item no dia da devolução.
 
## Atividades do Negócio

### Clientes
* Realizar o Login; 
* Realizar o cadastro;
* Solicitar o agendamento do aluguel;
* Receber solicitação de pagamento;
* Realizar o pagamento; 
* Utilizar o item alugado;
* Devolver ao entregador o item.
### Administrador 
* Realizar manutenções sistêmicas;
* Realizar rotinas;
* Realizar integrações com APIS ou outros sistemas;
* Realizar a gestão de acesso dos usuários, concedendo ou removendo acessos individuais ou baseados em grupos;
* Verificar a disponibilidade do produto;
* Emitir a solicitação de pagamento;
* Receber o pagamento;
* Enviar a solicitação do item ao fornecedor;
* Informar a falta de pagamento ou a confirmação de pagamento, com disparos de e-mails ao cliente;
* Receber a atualização do status do pedido (entregue, retirado, devolvido).
### Fornecedor
* Receber solicitação de entrega do item;
* Entregar ao serviço de entrega o item para o aluguel;
* Informar a atualização do status do pedido (entregue, retirado, devolvido);
* Receber a devolução do item que estava alugado.
 
### Entregador  
* Pegar o pedido com o fornecedor;
* Entregar o pedido ao cliente na data marcada;
* Confirmar a entrega do pedido;
* Retirar o pedido com o cliente para devolução;
* Confirmar retirada do pedido com o cliente;
* Devolver o pedido ao fornecedor;
* Confirmar a devolução do pedido para o fornecedor.

## Entrada e Saída das Atividades

### Diagrama de Fluxo de Atividade

Link (Ferramenta Draw.io - Em construção): https://lucid.app/lucidchart/935f7cab-e1a4-4cd5-a3ab-711626d8ddec/view?page=0_0#