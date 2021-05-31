## Atores

* **Cliente**
* **Administrador**
* **Fornecedor**
* **Entregador**

## Processos

* Cliente:   
  - Programar aluguel do item
  - Efetuar pagamento do aluguel
  - Consultar pedidos
  - Receber avaliações
  - Avaliar sua experiência
* Administrador:  
  - Aprovar e confirmar agendamento
  - Solicitar o pagamento aos fornecedores
  - Restringir usuários (clientes e/ou fornecedores)
* Fornecedor:  
  - Fornecer item para o aluguel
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
|   Efetuar pagamento do aluguel     |   O cliente irá efetuar o pagamento via método escolhida                          |  
| Consultar seus pedidos       | O cliente irá poder consultar seus pedidos, tanto seus status, quanto suas avaliações e outros detalhes.            |  
| Avaliar sua Experiência       | O cliente irá avaliar a sua experiência com o produto, entrega e plataforma.                            | 
|    Receber avaliações    |    O cliente irá receber a avaliação do seu uso realizada pelo fornecedor.                         |  
| Aprovar e confirmar agendamento | O administrador receberá uma solicitação do cliente e verificará o status do pagamento, uma vez que o pagamento seja comprovado deve solicitar o pedido ao fornecedor.                                       |   
|Solicitar o pagamento aos fornecedores| O administrador, ao final do processo e baseado nas avaliações, deve solicitar o pagamento do fornecedor. |    
|Restringir usuários (clientes e/ou fornecedores)| O administrador, ao final do processo e baseado nas avaliações, pode restringir tanto o cliente quanto o fornecedor se não cumprirem com suas partes do processo corretamente. | 
| Fornecer item para o aluguel    | O fornecedor receberá a solicitação da liberação do pedido pelo administrador e separará o pedido para o entregador para prosseguir com a entrega.  |
| Entregar o produto e retirá-lo para devolução    | Recebe o produto e entrega ao cliente e depois retira o produto com o cliente e devolve ao fornecedor.       |


## Diagrama de Caso de Uso

<p align="center">
  <img src="https://github.com/isalbineli/IMBags/blob/main/Casos%20de%20Uso%20Oficial.png" width="" >  
</p>








