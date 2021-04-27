| Autora: Isabela da Costa Pinheiro Albineli | TIA: 4191118-0 |
|-----|-----|

## Visão Fornecedor

|Identificador | UC003 |  
|-----|-----|  
| Nome | Fornecer o item para o aluguel |  
| Atores | Fornecedor de bolsas internos e externos a empresa |  
| Sumário | Deve separar as bolsas solicitadas pelos clientes para que o entregador faça a entrega e a retirada do item |  
| Complexidade | Média |  
| Pré-Condições | Estar cadastrado como um de nossos fornecedores |  
| Pós-Condições | Disponibiliza a bolsa e recebe a bolsa de volta no momento da devolução |  
| Pontos de Inclusão | N/A |  
| Pontos de Extensão | N/A |  

## Fluxo Principal 01

|  Ações do Fornecedor | Ações do Sistema  |  
|-----|-----|  
| 1) Fornecedor informa ao sistema as disponibilidades das bolsas, identificadas por marca e modelo e seus respectivos valores e condições|   |  
|  | 2) Sistema armazena informações recebidas das bolsas em seu banco de dados |  

## Fluxo Principal 02

|  Ações do Fornecedor | Ações do Sistema  |  
|-----|-----|  
|  | <p>1) Sistema solicita a bolsa que o cliente escolher ao fornecedor, informando o período em que a bolsa ficará com o cliente e a data de retirada com o fornecedor e de devolução </p>|    
| <p>2)  Fornecedor confirma ao sistema que recebeu o pedido</p><p>3) Fornecedor informa ao sistema que a bolsa já está pronta para ser retirada no dia solicitado</p>  |   |   
|  | <p>4) Sistema recebe informação de que a bolsa está pronta para ser retirada </p> |  
| <p>5)  Fornecedor informa ao sistema que a bolsa foi retirada </p>  |   |   
|  | <p>6) Sistema recebe informação de que a bolsa foi retirada </p>|  
| <p>7) Fornecedor informa ao sistema que recebeu a bolsa de volta</p>  |   |   
|  | <p>8) Sistema recebe informação de que a bolsa foi devolvida ao fornecedor e da a opção do fornecedor fazer a avaliação</p>|  
| <p>9) Fornecedor avalia quais são as condições da bolsa e se o cliente a cuidou direito e envia ao sistema</p> |   |   
| | <p>10) Sistema recebe informações da avaliação do fornecedor sobre o uso da bolsa pelo cliente</p><p>11) Sistema solicita que o pagamento para o fornecedor seja feito</p> |



## Fluxo Alternativo  

### _Passo 2: Fornecedor não confirma o pedido_  


|  Ações do Fornecedor | Ações do Sistema  |  
|-----|-----|  
|  2) Fornecedor informa que a bolsa está indisponível, que existe algum problema ou apenas não responde a solicitação ao sistema |   |  
|   |  3) Sistema informa o problema ao cliente e cancela o pedido |  

## Diagrama  

<p align="center">
  <img src="https://github.com/isalbineli/IMBags/blob/main/Diagrama%20Fornecedor%20(2).jpg" width="1000000000" >  
</p>