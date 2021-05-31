| Autora: Isabela da Costa Pinheiro Albineli | TIA: 4191118-0 |
|-----|-----|

## Visão do Cliente  

|  Identificador |  UC001 |  
|-----|-----|  
| Nome  | Programar Aluguel do Item  |  
|  Atores |  Cliente (principal) |  
| Sumário  |  Permite que o cliente agende o aluguel da bolsa que gostaria durante os dias em que exista disponibilidade dentro da plataforma |  
| Complexidade  | Alto  |  
| Pré-Condições  |  O cliente deve estar cadastrado e autentificado na plataforma |  
|  Pós-Condições | Solicitação de pedido para aluguel gerada; Cliente deve efetuar pagamento  |  
|  Pontos de Inclusão  |  N/A |  
|  Pontos de Extensão | N/A  |  

## Fluxo Principal  

|  Ações do Ator | Ações do Sistema  |  
|-----|-----|  
|  | 1) Sistema exibe na tela um leque de opções de bolsas disponíveis para aluguel |  
| 2) Cliente escolhe a bolsa desejada |   |  
|   |   3) Sistema apresenta uma tela com as informações sobre o item e deve informar a quantidade de bolsas desejada |  
| 4) Cliente informa a quantidade desejada da bolsa escolhida |   |  
|   |   5) Sistema apresenta calendário com as datas disponíveis para o aluguel da bolsa |  
| 6) Cliente seleciona o período no calendário que gostaria de realizar o aluguel e solicita o cálculo do valor do aluguel para essas datas |   |  
|   |   <p>7) Sistema apresenta o valor para o período escolhido.</p><p>8) Sistema solicita o CEP da entrega e retirada para calcular o valor do frete</p> |  
| 9) Cliente insere o CEP |   |  
|   |   10) Sistema apresenta o valor do frete e da a opção do cliente prosseguir com o aluguel |  
| 11) Cliente confirma para prosseguir com o agendamento do aluguel daquele item e adicioná-lo ao carrinho |   |  
|  | <p>12) Sistema apresenta no carrinho o resumo dos pedidos solicitados pelo cliente com as informações de quantidade, valor para os dias escolhidos e frete e a opção de prosseguir com a compra efetuando pagamento </p> |  
| 13) Cliente confirma para prosseguir com o agendamento do aluguel dos pedidos que estão no carrinho |   |  
|  | <p>14) Sistema apresenta os métodos de pagamento aceitos pela IMBags</p> |  


## Fluxo Alternativo  

### _Passo 6: Nenhuma data de aluguel disponível_  


|  Ações do Ator | Ações do Sistema  |  
|-----|-----|  
|   | <p> 7) Sistema informa que não há datas disponíveis</p><p> 8) Sistema da opção de voltar para tela inicial</p> |  
|  9) Cliente seleciona para voltar a tela de início |   |  
|   |  10) Sistema volta a operar no passo 2 do fluxo principal |  


### _Passo 9: CEP inserido incorretamente_  


|  Ações do Ator | Ações do Sistema  |  
|-----|-----|  
|   | <p> 10) Sistema informa que o CEP informado não é válido</p><p> 8) Sistema da opção de inserí-lo novamente</p> |  
|  9) Cliente seleciona para voltar a tela de início |   |  
|   |  10) Sistema volta a operar no passo 9 do fluxo principal |  





