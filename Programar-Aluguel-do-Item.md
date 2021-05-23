| Autora: Isabela da Costa Pinheiro Albineli | TIA: 4191118-0 |
|-----|-----|

## Visão do Cliente  

|  Identificador |  UC001 |  
|-----|-----|  
| Nome  | Programar Aluguel do Item  |  
|  Atores |  Cliente (principal) |  
| Sumário  |  Permite que o cliente agende o aluguel da bolsa que gostaria durante os dias em que exista disponibilidade dentro da plataforma |  
| Complexidade  | Alto  |  
| Pré-Condições  |  O cliente deve estar cadastrado e logado na plataforma |  
|  Pós-Condições | Receber a bolsa; Entregar ao entregador a bolsa no dia da retirada nas mesmas condições em que lhes foram entregues; Avaliar sua experiência  |  
|  Pontos de Inclusão  |  N/A |  
|  Pontos de Extensão | N/A  |  

## Fluxo Principal  

|  Ações do Ator | Ações do Sistema  |  
|-----|-----|  
| 1) Cliente acessa plataforma |   |  
|  | 2) Sistema exibe na tela um leque de opções de bolsas disponíveis para aluguel e a ferramenta de busca para caso o cliente queira otimizar seu tempo|  
| 3) Cliente escolhe a bolsa desejada clicando nela |   |  
|   |   4) Sistema apresenta uma tela com as informações sobre o item e um contador para selecionar a quantidade de bolsas desejada |  
| 5) Cliente seleciona a quantidade desejada e pressiona o botão OK |   |  
|   |   6) Sistema apresenta, na mesma tela com as informações sobre o item, um calendário com as datas disponíveis para o aluguel da bolsa |  
| 7) Cliente seleciona o período no calendário que gostaria de realizar o aluguel e pressiona o botão para calcular o valor do aluguel para essas datas |   |  
|   |   <p>8) Sistema apresenta, na mesma tela com as informações sobre o item, o valor para o período escolhido.</p><p>9) Sistema solicita o CEP da entrega e retirada para calcular o valor do frete</p> |  
| 10) Cliente insere o CEP e pressiona o botão CALCULAR FRETE |   |  
|   |   11) Sistema apresenta, ainda na mesma tela com as informações sobre o item, o valor do frete e da a opção do cliente prosseguir com o aluguel |  
| 12) Cliente confirma para prosseguir com o agendamento do aluguel clicando em PROSSEGUIR |   |  
|  | <p>13) Sistema apresenta o resumo dos pedidos solicitados pelo cliente com as informações de quantidade, valor para os dias escolhidos e frete e a opção de prosseguir com a compra </p> |  
| 14) Cliente confirma para prosseguir com o agendamento do aluguel clicando em PROSSEGUIR |   |  
|  | <p>15) Sistema solicita o pagamento apresentando os métodos de pagamento aceitos pela IMBags</p> |  
| 16) Cliente seleciona o método de pagamento escolhido |   |  
|  | <p>17) Sistema apresenta o formulário ou os códigos para efetuar a compra </p> |  
| 18) Cliente preenche o formulário com os dados solicitados para efetuar o pagamento ou realiza o pagamento via o código gerado dependendo do método escolhido |   |  
|   | <p>19) Sistema recebe e armazena o pedido do aluguel no banco de dados</p><p>20) Sistema confirma ao usuário que recebeu o pedido</p><p>21) Sistema aguarda aprovação do pagamento<p>22) Sistema recebe confirmação de pagamento</p> |  

## Fluxo Alternativo  

### _Passo 7: Nenhuma data de aluguel disponível_  


|  Ações do Ator | Ações do Sistema  |  
|-----|-----|  
|   | <p> 7) Sistema informa que não há datas disponíveis</p><p> 8) Sistema da opção de voltar para tela inicial</p> |  
|  9) Cliente clica para voltar a tela de início |   |  
|   |  10) Sistema volta a operar no passo 2 do fluxo principal |  


### _Passo 14: Cliente não deseja mais prosseguir com o agendamento do aluguel_


|  Ações do Ator | Ações do Sistema  |  
|-----|-----|
| 14) Cliente não confirma para prosseguir com o agendamento do aluguel e clica no botão para voltar para tela inicial  |   |  
|   |  15) Sistema volta a operar no passo 2 do fluxo principal |  


### _Passo 22: Pagamento não é aprovado_  


|  Ações do Ator | Ações do Sistema  |  
|-----|-----|  
|   | <p> 22) Sistema recebe a informação de que o pagamento não foi aprovado</p><p>23) Sistema informa ao cliente a pendência de pagamento devido a recusa do método de pagamento escolhido</p><p>24) Sistema volta a operar no passo 15 do fluxo principal</p>|  




