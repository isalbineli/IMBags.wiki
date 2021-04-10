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
|  Pontos de Inclusão  |  N/A |  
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
|   | <p>15) Sistema armazena o pedido do aluguel no banco de dados</p><p>16) Sistema dispara um e-mail ao usuário confirmando que recebeu o pedido</p><p>17) Sistema aguarda aprovação do pagamento<p>18) Sistema recebe confirmação de pagamento</p><p>19) Sistema informa ao cliente via e-mail que o pagamento foi confirmado</p> |  
| <p>20) Cliente recebe o item</p><p>21) Cliente devolve o item</p><p>22) Cliente avalia sua experiência</p> |   |  
|  | <p>23) Sistema recebe avaliação do cliente e do fornecedor</p><p>24) Sistema envia por e-mail feedback para o cliente</p> |  
| 25) Cliente recebe avaliação positiva de bom uso do item  |   |  

## Fluxo Alternativo  

### _Passo 4: Nenhuma data de aluguel disponível_  


|  Ações do Ator | Ações do Sistema  |  
|-----|-----|  
|   | <p> 4) Sistema apresenta uma tela com as informações sobre o item e informa que não há datas disponíveis para alugar aquele item</p><p> 5) Sistema da opção de voltar para tela inicial</p> |  
|  6) Cliente clica para voltar a tela de início |   |  
|   |  7) Sistema volta a operar no passo 2 do fluxo principal |  


### _Passo 11: Cliente não deseja mais prosseguir com o agendamento do aluguel_


|  Ações do Ator | Ações do Sistema  |  
|-----|-----|
| 11) Cliente não confirma para prosseguir com o agendamento do aluguel  |   |  
|   |  12) Sistema volta a operar no passo 2 do fluxo principal |  


### _Passo 12: Cliente não está logado em sua conta na plataforma_


|  Ações do Ator | Ações do Sistema  |   
|-----|-----|   
|   |  <p>12) Sistema verifica que o cliente não está logado em sua conta</p> <p>13) Sistema solicita que o cliente realize o login em sua conta ou crie uma conta nova</p> |  
| 14) Cliente preenche dados ou para logar em sua conta já existente ou para criar uma conta nova |   |  
|   | <p>15) Sistema valida os dados inseridos pelo cliente</p><p>16) Sistema cria a conta nova armazenando os dados informados ou loga direto na conta já existente</p><p>17) Sistema volta a operar no passo 13 do fluxo principal</p> |  

#### Nesse caso, no passo 17 o cliente pode errar os dados de sua conta e o fluxo, então, seria o seguinte:  

###### _Passo 15: Dados da conta incorretos_  


|  Ações do Ator | Ações do Sistema  |   
|-----|-----|   
|   | <p>15) Sistema invalida os dados fornecidos pelo cliente</p><p>16) Sistema volta a operar no passo 13 do fluxo alternativo do passo 12 </p>|  


### _Passo 18: Pagamento não é aprovado_  


|  Ações do Ator | Ações do Sistema  |  
|-----|-----|  
|   | <p> 18) Sistema recebe a informação de que o pagamento não foi aprovado</p><p>19) Sistema informa ao cliente a pendência de pagamento devido a recusa do método de pagamento escolhido</p><p>20) Sistema volta a operar no passo 13 do fluxo principal</p>|  

#### Nesse caso, chegando no passo 13 do fluxo principal o sistema solicita os dados de pagamento novamente e em seguida, no passo 14 o cliente pode não inserir os dados de pagamento e o fluxo, então, seria o seguinte:  

###### _Passo 14: Cliente não insere os dados de pagamento_  


|  Ações do Ator | Ações do Sistema  |   
|-----|-----|  
| | 13) Sistema solicita o pagamento através de um formulário e dando opções de métodos de pagamento</p> |  
| 14) Cliente não preenche o formulário com os dados solicitados para efetuar o pagamento pelo método escolhido |   |  
|   | 15) Sistema cancela o pedido |  

### _Passo 21: Cliente não devolve o item_  

|  Ações do Ator | Ações do Sistema  |  
|-----|-----|  
| 21) Cliente não devolve o item |   |  
|   | 22) Sistema envia uma notificação ao cliente dizendo que o cliente tem um prazo para enviar o item por sua conta ao endereço indicado |  
| 23) Cliente envia o item ao endereço indicado |   |  
|   | <p>24) Sistema recebe confirmação da devolução</p><p>25) Sistema volta operar no passo 22 do fluxo principal</p> |  


#### Nesse caso, no passo 23 o cliente pode não enviar o item e o fluxo, então, seria o seguinte:  

###### _Passo 23: Cliente não envia o item_  


|  Ações do Ator | Ações do Sistema  |   
|-----|-----|   
| 23) Cliente não envia o item ao endereço indicado |   |  
|   | 24) Sistema solicita um pagamento do valor integral da bolsa |  
| 25) Cliente realiza o pagamento do valor integral da bolsa |   |  
|   | <p>26) Sistema aguarda aprovação do pagamento<p>27) Sistema recebe confirmação de pagamento</p><p>28) Sistema informa ao cliente via e-mail que o pagamento foi confirmado</p><p>29) Sistema bloqueia o CPF desse usuário para agendamento de aluguel em nossa plataforma</p> |  
 

### _Passo 25: Cliente não recebe avaliação positiva por bom uso do item_  


|  Ações do Ator | Ações do Sistema  |  
|-----|-----|  
| 25) Cliente não recebe feedback positivo por bom uso |   |  
|   | <p>26) Sistema envia uma notificação por e-mail ao cliente dizendo que o cliente danificou o item e por isso será cobrada uma taxa</p><p>27) Sistema solicita o pagamento da taxa</p> |  
| 28) Cliente realiza o pagamento da taxa |   |  
|   | <p>29) Sistema aguarda aprovação do pagamento<p>30) Sistema recebe confirmação de pagamento</p><p>31) Sistema informa ao cliente via e-mail que o pagamento foi confirmado</p> |  


#### Nesse caso, no passo 28 o cliente pode não fazer o pagamento da taxa e o fluxo, então, seria o seguinte:  

###### _Passo 28: Cliente não realiza pagamento da taxa_  


|  Ações do Ator | Ações do Sistema  |   
|-----|-----|   
| 28) Cliente não realiza o pagamento da taxa |   |  
|   | 29) Sistema bloqueia o CPF desse usuário para agendamento de aluguel em nossa plataforma |  
 

## Diagrama  

<p align="center">
  <img src="https://github.com/isalbineli/IMBags/blob/main/DIAGRAMA%20ATOR%20(3).jpg" width="1000000000" >  
</p>


