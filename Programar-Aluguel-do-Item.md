| Autora: Isabela da Costa Pinheiro Albineli | TIA: 4191118-0 |
|-----|-----|

## Visão do Cliente  

|  Identificador |  UC001 |  
|-----|-----|  
| Nome  | Solicitar afiliação  |  
|  Atores |  Cliente (principal) |  
| Sumário  |  Permite que o cliente agende o aluguel da bolsa que gostaria durante os dias em que exista disponibilidade dentro da plataforma |  
| Complexidade  | Alto  |  
| Pré-Condições  |  O cliente deve estar cadastrado e logado na plataforma |  
|  Pós-Condições | Receber a bolsa; Receber informações de quando será a retirada do item em seu endereço; Entregar ao entregador a bolsa no dia da retirada nas mesmas condições em que lhes foram entregues; Avaliar sua experiência  |  
|  Pontos e Inclusão  |  N/A |  
|  Pontos de Extensão | N/A  |  

## Fluxo Principal  

|  Ações do Ator | Ações do Sistema  |  
|-----|-----|  
| 1) Cliente acessa plataforma |   |  
|  | 2) Sistema exibe na tela um leque de opções de bolsas disponíveis para aluguel |  
| 3) Cliente escolhe a bolsa desejada clicando nela |   |  
|   |   4) Sistema apresenta uma tela com as informações sobre o item e um calendário com as datas disponíveis para o aluguel da bolsa |  
| 5) Cliente seleciona o período no calendário que gostaria de realizar o aluguel |   |  
|   |  <p>6) Sistema apresenta o valor do aluguel para aquele período </p><p>7) Sistema solicita o CEP da entrega e retirada </p>|  
| 8) Cliente insere o CEP  |   |  
|   | <p>9) Sistema faz o cálculo do valor do aluguel da bolsa no período escolhido + o valor do frete de entrega e retirada</p><p>10) Sistema mostra o valor total calculado e pergunta se o cliente deseja prosseguir com o agendamento do aluguel</p> |  
| 11) Cliente confirma para prosseguir com o agendamento do aluguel  |   |  
|  | <p>12) Sistema verifica se o cliente já está logado em sua conta</p><p>13) Sistema solicita o pagamento através de um formulário e dando opções de métodos de pagamento</p> |  
| 14) Cliente preenche o formulário com os dados solicitados para efetuar o pagamento pelo método escolhido |   |  
|   | <p>15) Sistema armazena o pedido do aluguel no banco de dados</p><p>15) Sistema dispara um e-mail ao usuário confirmando que recebeu o pedido</p><p>16) Sistema aguarda aprovação do pagamento<p>17) Sistema recebe confirmação de pagamento</p><p>18) Sistema informa ao cliente via e-mail que o pagamento foi confirmado</p> |  
| <p>19) Cliente recebe o item</p><p>20) Cliente devolve o item</p><p>20) Cliente avalia sua experiência</p> |   |  


## Fluxo Alternativo  

### _Passo 4: Nenhuma data de aluguel disponível_  


|  Ações do Ator | Ações do Sistema  |  
|-----|-----|  
|   | <p> 4) Sistema apresenta uma tela com as informações sobre o item e informa que não há datas disponíveis para alugar aquele item</p><p> 6) Sistema da opção de voltar para tela inicial</p> |  
|  7) Cliente clica para voltar a tela de início |   |  
|   |  8) Sistema volta a operar no passo 2 |  


### _Passo 11: Cliente não deseja mais prosseguir com o agendamento do aluguel_


|  Ações do Ator | Ações do Sistema  |  
|-----|-----|
| 11) Cliente não confirma para prosseguir com o agendamento do aluguel  |   |  
|   |  12) Sistema volta a operar no passo 2 |  


### _Passo 12: Cliente não está logado em sua conta na plataforma_


|  Ações do Ator | Ações do Sistema  |   
|-----|-----|   
|   |  <p>12) Sistema verifica que o cliente não está logado em sua conta</p> <p>13) Sistema solicita que o cliente realize o login em sua conta ou crie uma conta nova</p> |  
| 14) Cliente preenche dados ou para logar em sua conta já existente ou para criar uma conta nova |   |  
|   | <p>15) Sistema valida os dados inseridos pelo cliente</p><p>16) Sistema cria a conta nova armazenando os dados informados ou loga direto na conta já existente</p><p>17) Sistema volta a operar no passo 13</p> |  

#### Nesse caso, no passo 14 o cliente pode errar os dados de sua conta e o fluxo, então, seria o seguinte:  

###### _Passo 15: Dados da conta incorretos_  


|  Ações do Ator | Ações do Sistema  |   
|-----|-----|   
|   | <p>15) Sistema invalida os dados fornecidos pelo cliente</p><p>16) Sistema volta a operar no passo 13</p>|  


### _Passo 17: Pagamento não é aprovado_  


|  Ações do Ator | Ações do Sistema  |  
|-----|-----|  
|   | <p> 17) Sistema recebe a informação de que o pagamento não foi aprovado</p><p>18) Sistema informa ao cliente a pendência de pagamento devido a recusa do método de pagamento escolhido</p><p>19) Sistema volta a operar no passo 13</p>|  

## Diagrama  

<p align="center">
  <img src="https://github.com/isalbineli/IMBags/blob/main/diagrama%20cliente%20(2).png" >  
</p>


