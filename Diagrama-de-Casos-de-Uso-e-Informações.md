## Atores

* **Cliente**
* **Administrador**
* **Fornecedor**
* **Entregador**

## Processos

* Cliente:   
  - Programar Aluguel do Item
  - Consultar seus Pedidos
  - Receber e Consultar Avaliações
  - Avaliar sua Experiência
* Administrador:  
  - Aprovar e Confirmar Agendamento
  - Solicitar o Pagamento aos Fornecedores e Entregadores
  - Restringir usuários (clientes e/ou fornecedores)
  - Administrar Pedidos e Avaliações
* Fornecedor:  
  - Fornecer item para o aluguel
  - Avaliar o Cliente
  - Receber Avaliações do Item
* Entregador:  
  - Entregar o item e retirá-lo para devolução

## Dicionário

**Atores**  
| Ator          | Descrição                                                                                | 
|---------------|------------------------------------------------------------------------------------------|
| Cliente       | Usuários que usarão a plataforma online para alugar as bolsas                            | 
| Administrador | Funcionários do negócio que gerenciarão os pedidos                                       |
| Fornecedor    | Parte do negócio que fica responsável por armazenar as bolsas disponíveis para o aluguel |
| Entregador    | Empresa que possui parceria com o negócio e fará a entrega e a retirada do produto       |


**Usos**  
| Uso          | Descrição                                                                                | 
|---------------|------------------------------------------------------------------------------------------|
| Programar aluguel do item       | O cliente irá escolher um produto ou mais para alugar, escolherá a data disponível para o aluguel e fará o pagamento, ao final uma solicitação será encaminhado para o administrador.                            |   
| Consultar seus pedidos       | O cliente irá poder consultar seus pedidos, tanto seus status, quanto suas avaliações e outros detalhes.            |  
| Avaliar sua Experiência       | O cliente irá avaliar a sua experiência com o produto, entrega e plataforma.                            | 
|    Receber e Consultar Avaliações    |    O cliente irá receber a avaliação do seu uso realizada pelo fornecedor.                         |  
| Aprovar e confirmar agendamento | O administrador receberá uma solicitação do cliente e verificará o status do pagamento, uma vez que o pagamento seja comprovado deve solicitar o pedido ao fornecedor.                                       |   
|Solicitar o pagamento aos fornecedores e entregadores| O administrador, ao final do processo e baseado nas avaliações, deve solicitar o pagamento do fornecedor e do entregador. |    
|Restringir usuários (clientes e/ou fornecedores)| O administrador, ao final do processo e baseado nas avaliações, pode restringir tanto o cliente quanto o fornecedor se não cumprirem com suas partes do processo corretamente. | 
|Administrar Pedidos e Avaliações|Consultar status e outros detalhes, garantindo que está tudo em ordem com os pedidos|  
| Fornecer item para o aluguel    | O fornecedor receberá a solicitação da liberação do pedido pelo administrador e separará o pedido para o entregador para prosseguir com a entrega.  |  
|Avaliar o Cliente| Fornecedor avalia o uso do item pelo cliente |  
|Receber Avaliações do Item| Recebe a avaliação do item feita pelo cliente|  
| Entregar o produto e retirá-lo para devolução    | Recebe o produto e entrega ao cliente e depois retira o produto com o cliente e devolve ao fornecedor.       |


## Diagrama de Caso de Uso

<p align="center">
  <img src="https://github.com/isalbineli/IMBags/blob/main/Casos%20de%20Uso%20(3).png" width="" >  
</p>








