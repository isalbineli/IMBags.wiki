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
|  Pós-Condições | Efetuar Pagamento; Receber a bolsa; Entregar ao entregador a bolsa no dia da retirada nas mesmas condições em que lhes foram entregues; Avaliar sua experiência  |  
|  Pontos de Inclusão  |  N/A |  
|  Pontos de Extensão | N/A  |  

## Fluxo Principal  

|  Ações do Ator | Ações do Sistema  |  
|-----|-----|  
| 1) Cliente acessa plataforma |   |  
|  | 2) Sistema exibe na tela um leque de opções de bolsas disponíveis para aluguel |  
| 3) Cliente escolhe a bolsa desejada |   |  
|   |   4) Sistema apresenta uma tela com as informações sobre o item e deve informar a quantidade de bolsas desejada |  
| 5) Cliente informa a quantidade desejada da bolsa escolhida |   |  
|   |   6) Sistema apresenta calendário com as datas disponíveis para o aluguel da bolsa |  
| 7) Cliente seleciona o período no calendário que gostaria de realizar o aluguel e solicita o cálculo do valor do aluguel para essas datas |   |  
|   |   <p>8) Sistema apresenta o valor para o período escolhido.</p><p>9) Sistema solicita o CEP da entrega e retirada para calcular o valor do frete</p> |  
| 10) Cliente insere o CEP |   |  
|   |   11) Sistema apresenta o valor do frete e da a opção do cliente prosseguir com o aluguel |  
| 12) Cliente confirma para prosseguir com o agendamento do aluguel daquele item e adicioná-lo ao carrinho |   |  
|  | <p>13) Sistema apresenta no carrinho o resumo dos pedidos solicitados pelo cliente com as informações de quantidade, valor para os dias escolhidos e frete e a opção de prosseguir com a compra efetuando pagamento </p> |  
| 14) Cliente confirma para prosseguir com o agendamento do aluguel dos pedidos que estão no carrinho |   |  
|  | <p>15) Sistema apresenta os métodos de pagamento aceitos pela IMBags</p> |  


## Fluxo Alternativo  

### _Passo 7: Nenhuma data de aluguel disponível_  


|  Ações do Ator | Ações do Sistema  |  
|-----|-----|  
|   | <p> 7) Sistema informa que não há datas disponíveis</p><p> 8) Sistema da opção de voltar para tela inicial</p> |  
|  9) Cliente seleciona para voltar a tela de início |   |  
|   |  10) Sistema volta a operar no passo 2 do fluxo principal |  





