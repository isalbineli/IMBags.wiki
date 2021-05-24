## Substantivos

* inventário
* código da bolsa
* modelo da bolsa
* marca da bolsa
* condições da bolsa
* valor da diária
* fornecedor
* código do fornecedor
* nome do fornecedor
* endereço do fornecedor
* e-mail do fornecedor
* CPF do fornecedor
* senha do fornecedor
* cliente 
* nome do cliente
* CPF do cliente
* endereço do cliente
* e-mail do cliente
* senha do cliente
* valor do frete de entrega e retirada
* pedido
* código do pedido
* quantidade de dias de aluguel
* quantidade de bolsas
* data de entrega
* data de retirada
* valor do pedido
* valor total
* entregador
* código do entregador
* nome do entregador
* CPF do entregador
* e-mail do entregador
* senha do entregador
## Diagrama de Classe de Domínio

<p align="center">
  <img src="https://github.com/isalbineli/IMBags/blob/main/Slide1.PNG" width="" >  
</p>


## Dicionário

### Inventário

* O inventário é a classe que armazena todas as bolsas disponíveis e suas informações.

#### Descrição dos Atributos

|Atributo | Definição |  
|-----|-----|  
|Código da Bolsa|Código de identificação da bolsa|  
|Modelo da Bolsa|Número/Nome do modelo da bolsa que será alugada|  
|Marca da Bolsa|Nome da marca da bolsa que será alugada|  
|Condições da Bolsa|Qualitativo. Descreve em que estado a bolsa está, se está em total perfeição para o uso ou se existe algum pequeno defeito|  
|Valor da Diária|Valor da diária do aluguel da bolsa|  
|Código do Fornecedor|Código de identificação dos fornecedores|  

#### Multiplicidade da Classe 

* Pode existir mais de uma bolsa do mesmo modelo
* Pode existir mais de uma bolsa da mesma marca
* Cada bolsa possui uma condição única

### Cliente

* A classe cliente representa as informações dos clientes que se cadastraram na plataforma.

#### Descrição dos Atributos

|Atributo | Definição |  
|-----|-----|  
|Nome do Cliente|Representa o nome do cliente que agendou o aluguel|  
|CPF do Cliente|Representa o CPF do cliente|  
|Endereço do Cliente|Será o endereço de entrega para o cliente|  
|E-mail do Cliente|Representa o e-mail do cliente|  
|Valor do Frete de Entrega e Retirada|Valor do frete de entrega e retirada da bolsa|  
|Senha do Cliente|Representa a senha do cliente para logar e fazer/gerenciar seus pedidos|  

#### Multiplicidade da Classe 

* Um mesmo cliente só pode ter um valor de frete, mas o valor do frete pode ser igual para vários clientes.



### Pedido

* A classe pedido é a classe que armazena as informações do pedido.

#### Descrição dos Atributos

|Atributo | Definição |  
|-----|-----|  
|Código do Pedido|Código de identificação dos pedidos|  
|Código da Bolsa|Código de identificação da bolsa|  
|Código do Entregador|Código de identificação dos entregadores|  
|CPF do Cliente|Representa o CPF do cliente|  
|Quantidade de Bolsas|Representa a quantidade de bolsas que o cliente deseja dos modelos escolhidos|  
|Quantidade de Dias de Aluguel|Quantidade de dias agendados para o aluguel pelo cliente|  
|Data de Entrega|Representa a data em que a bolsa deve ser entregue ao cliente|  
|Data de Retirada|Representa a data em que a bolsa deve ser retirada no endereço do cliente|  
|Valor do Pedido|Valor total do pedido, incluindo todas as bolsas agendadas|  
|Valor Total|Valor do Pedido somado ao valor do frete|  

#### Multiplicidade da Classe 

* Um mesmo pedido pode conter diversas bolsas
* Para pedido o valor será diferente, pois depende da quantidade de bolsas e dias escolhidos pelo cliente e do valor da diária da bolsa escolhida pelo cliente.


### Fornecedor

* A classe fornecedor é a classe que representa as informações dos fornecedores cadastrados na plataforma.

#### Descrição dos Atributos

|Atributo | Definição |  
|-----|-----|  
|Código do Fornecedor|Código de identificação dos fornecedores|  
|Nome do Fornecedor|Lista com os nomes de nossos fornecedores|  
|Endereço do Fornecedor|Lista com os endereços de nossos fornecedores|  
|E-mail do Fornecedor|Representa o e-mail dos fornecedores|  
|CPF do Fornecedor|Representa o CPF dos fornecedores|  
|Senha do Fornecedor|Senhas de acesso de nossos fornecedores|  

#### Multiplicidade da Classe 

* Um fornecedor pode fornecer diversas bolsas e cada bolsa (item) é fornecida por apenas um fornecedor
* Um mesmo modelo de bolsa pode ser fornecido por diversos fornecedores



### Entregador

* A classe entregador é a classe que representa as informações dos entregadores cadastrados na plataforma.

#### Descrição dos Atributos

|Atributo | Definição |  
|-----|-----|  
|Código do Entregador|Código de identificação dos entregadores|  
|Nome do Entregador|Lista com os nomes de nossos entregadores|  
|CPF do Entregador|Representa o CPF dos entregadores|  
|E-mail do Entregador|Representa o e-mail dos entregadores|  
|Senha do Entregador|Senhas de acesso de nossos entregadores|  

#### Multiplicidade da Classe 

* Um entregador pode ficar responsável por diversos pedidos, mas cada pedido só pode ter um entregador responsável
Um mesmo modelo de bolsa pode ser alugado por diferentes clientes e entregue por diferentes entregadores





### Administrador

* A classe administrador é a classe que representa as informações dos administradores da plataforma.

#### Descrição dos Atributos

|Atributo | Definição |  
|-----|-----|  
|Código do Administrador|Código de identificação dos administradores|  
|Senha do Administrador|Senhas de acesso de nossos administradores|  
