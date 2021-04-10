## Substantivos

* bolsa
* aluguel
* preço do aluguel
* período do aluguel
* cliente
* fornecedor
* entregador

## Diagrama de Classe de Domínio

// link aqui do diagrama no repositório
<p align="center">
  <img src="" width="5000" >  
</p>


## Dicionário

### Bolsa

* A bolsa é a classe que representa a bolsa que será alugada pelo cliente. Ela possuirá os atributos: Modelo, Marca, Fornecedor, Condições, Diária  

#### Descrição dos Atributos

|Atributo | Definição |  
|-----|-----|  
| Modelo | Número do modelo da bolsa que será alugada |  
| Marca | Nome da marca da bolsa que será alugada |  
| Fornecedor | Lista com os nomes de nossos fornecedores, inclusive nosso nome, pois também somos nosso próprio fornecedor |  
| Condições | Qualitativo. Descreve em que estado a bolsa está, se está em total perfeição para o uso ou se existe algum pequeno defeito |  
| Diária | Valor da diária do aluguel da bolsa |  

#### Multiplicidade da Classe Bolsa

* Podem existir mais de um modelo iguais e também mais de uma bolsa da mesma marca.  
* A bolsa pode ter o modelo igual o outro e ser da mesma marca que outras bolsas, mas sua condição é única.

### Aluguel

* O aluguel é a classe que representa o agendamento feito pelo cliente de uma bolsa. Ela possuirá os atributos: Dias, Bolsa.

|Atributo | Definição |  
|-----|-----|  
| Cliente | Representa o nome do cliente que agendou o aluguel |  
| Modelo | Número do modelo da bolsa que será alugada |  
| Dias | Quantidade de dias agendados para o aluguel pelo cliente |  
| Valor | Valor referente a relação de quantidade de dias escolhidos para o aluguel vezes o valor da diária |  

#### Multiplicidade da Classe Aluguel

* Para cada agendamento de aluguel o valor será diferente, pois depende da quantidade de dias escolhidos pelo cliente e do valor da bolsa escolhida pelo cliente.

### Entrega

*

|Atributo | Definição |  
|-----|-----| 
| Modelo | Número do modelo da bolsa que será alugada |  
| Cliente | Representa o nome do cliente que agendou o aluguel |  
| Endereço | Será o endereço de entrega  |  
| Data_Entrega | Representa a data em que a bolsa deve ser entregue ao cliente |  
| Data_Retirada |  Representa a data em que a bolsa deve ser retirada no endereço do cliente |  

