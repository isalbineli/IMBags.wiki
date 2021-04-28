## Atores

* **Cliente**
* **Administrador**
* **Fornecedor**
* **Entregador**

## Processos

* Cliente:   
  - Agendar data de aluguel
* Administrador:  
  - Aprovar e confirmar agendamento
* Fornecedor:  
  - Fornecer produto para o aluguel
* Entregador:  
  - Entregar o produto e retirá-lo para devolução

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
| Agendar data de aluguel       | O cliente irá escolher um produto ou mais para alugar, escolherá a data disponível para o aluguel e fará o pagamento, ao final uma solicitação será encaminhado para o administrador                            | 
| Aprovar e confirmar agendamento | O administrador receberá uma solicitação do cliente e verificará o status do pagamento, uma vez que o pagamento seja comprovado deve solicitar o pedido ao fornecedor                                       |
| Fornecer produto para o aluguel    | O fornecedor receberá a solicitação da liberação do pedido pelo administrador e separará o pedido para o entregador para prosseguir com a entrega  |
| Entregar o produto e retirá-lo para devolução    | Recebe o produto e entrega ao cliente e depois retira o produto com o cliente e devolve ao fornecedor       |


## Diagrama de Caso de Uso

<p align="center">
  <img src="https://github.com/isalbineli/IMBags/blob/main/Untitled%20Diagram.png" width="" >  
</p>








