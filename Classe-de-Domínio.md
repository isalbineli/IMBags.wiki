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
* cliente 
* nome do cliente
* CPF do cliente
* endereço do cliente
* e-mail do cliente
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

## Diagrama de Classe de Domínio

<p align="center">
  <img src="https://github.com/isalbineli/IMBags/blob/main/Diagrama%20de%20classe.png" width="" >  
</p>


## Dicionário

### Bolsa

* A bolsa é a classe que representa a bolsa que será alugada pelo cliente. Ela possuirá os atributos: Modelo, Marca, Fornecedor, Condições e Diária  

#### Descrição dos Atributos

|Atributo | Definição |  
|-----|-----|  
| Modelo | Número do modelo da bolsa que será alugada |  
| Marca | Nome da marca da bolsa que será alugada |  
| Fornecedor | Lista com os nomes de nossos fornecedores, inclusive nosso nome, pois também somos nosso próprio fornecedor |  
| Endereço Fornecedor | Lista com os endereços de nossos fornecedores |  
| Condições | Qualitativo. Descreve em que estado a bolsa está, se está em total perfeição para o uso ou se existe algum pequeno defeito |  
| Diária | Valor da diária do aluguel da bolsa |  

#### Multiplicidade da Classe Bolsa

* Podem existir mais de um modelo iguais e também mais de uma bolsa da mesma marca.  
* A bolsa pode ter o modelo igual o outro e ser da mesma marca que outras bolsas, mas sua condição é única.

### Aluguel

* O aluguel é a classe que representa o agendamento feito pelo cliente de uma bolsa. Ela possuirá os atributos: Cliente, CPF, Modelo, Dias e Valor.

|Atributo | Definição |  
|-----|-----|  
| Cliente | Representa o nome do cliente que agendou o aluguel |  
| CPF | Representa o CPF do cliente |  
| Modelo | Número do modelo da bolsa que será alugada |  
| Dias | Quantidade de dias agendados para o aluguel pelo cliente |  
| Valor | Valor referente a relação de quantidade de dias escolhidos para o aluguel vezes o valor da diária |  

#### Multiplicidade da Classe Aluguel

* Para cada agendamento de aluguel o valor será diferente, pois depende da quantidade de dias escolhidos pelo cliente e do valor da bolsa escolhida pelo cliente.

### Entrega

* A entrega é a classe que representa a entrega e a retirada do item para o cliente. Ela possuirá os atributos: Modelo, Cliente, Endereço, Entregador, Data_Entrega, e Data_Retirada. 

|Atributo | Definição |  
|-----|-----| 
| Modelo | Número do modelo da bolsa que será alugada |  
| Cliente | Representa o nome do cliente que agendou o aluguel |  
| Endereço | Será o endereço de entrega  |  
| Frete | Valor do frete de entrega e retirada da bolsa |  
| Entregador | Será o entregador responsável por fazer a entrega e a retirada do item no endereço registrado |  
| Data_Entrega | Representa a data em que a bolsa deve ser entregue ao cliente |  
| Data_Retirada |  Representa a data em que a bolsa deve ser retirada no endereço do cliente |  

#### Multiplicidade da Classe Entrega

* Um mesmo entregador pode fazer diferentes entregas
* Um mesmo modelo de bolsa pode ser alugado por diferentes clientes e entregue por diferentes entregadores
