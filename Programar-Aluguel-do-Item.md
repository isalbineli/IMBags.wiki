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
|   | <p>19) Sistema recebe e armazena o pedido do aluguel no banco de dados</p><p>20) Sistema confirma ao usuário que recebeu o pedido</p><p>21) Sistema aguarda aprovação do pagamento<p>22) Sistema recebe confirmação de pagamento</p><p>23) Sistema recebe confirmação de que o item saiu para entrega e foi entregue e disponibiliza informação na aba de detalhes do pedido em meus pedidos</p><p>24) Sistema recebe confirmação de que o item foi devolvido ao entregador e entregue ao fornecedor e disponibiliza informação na aba de detalhes do pedido em meus pedidos</p><p>25) Sistema disponibiliza a aba de avaliação dentro dos detalhes do pedido </p> |  
| <p>26) Cliente avalia sua experiência na plataforma</p>  |  |  
|  | <p>27) Sistema recebe avaliação do cliente e do fornecedor e armazena</p><p>28) Sistema disponibiliza  feedback para o cliente na aba de minhas avaliações</p> |  
| 29) Cliente recebe avaliação positiva de bom uso do item  |   |  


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


### _Passo 24: Sistema não recebe confirmação de que o cliente devolveu o item_  

|  Ações do Ator | Ações do Sistema  |  
|-----|-----|  
|   | <p>24) Sistema não recebe confirmação de que o cliente devolveu o item</p><p>25) Sistema informa ao cliente que o cliente tem um prazo para enviar o item por sua conta ao endereço indicado<p> |  
| 26) Cliente recebe a informação de que deve enviar o item por sua conta |   |  
|   | <p>27) Sistema recebe confirmação da devolução</p><p>28) Sistema volta operar no passo 25 do fluxo principal</p> |  

* Nesse caso, no passo 27 o sistema pode não receber a confirmação de que o item foi enviado e assim, devolvido e o fluxo, então, seria o seguinte:  

###### _Passo 27: Sistema não recebe confirmação de devolução_  


|  Ações do Ator | Ações do Sistema  |   
|-----|-----|   
|  | <p>27) Sistema não recebe confirmação de devolução</p><p>28) Sistema solicita um pagamento do valor integral da bolsa ao cliente</p>  |  
| 29) Cliente recebe a solicitação de pagamento |   |  
|   | <p>30) Sistema aguarda aprovação do pagamento<p>31) Sistema recebe confirmação de pagamento</p><p>32) Sistema informa ao cliente que o pagamento foi confirmado</p><p>33) Sistema bloqueia o CPF desse usuário para agendamento de aluguel em nossa plataforma</p> |  
 

### _Passo 29: Cliente não recebe avaliação positiva por bom uso do item_  


|  Ações do Ator | Ações do Sistema  |  
|-----|-----|  
| 29) Cliente não recebe feedback positivo por bom uso  |   |  
|   | <p>30) Sistema informa ao cliente que o item foi devolvido danificado e por isso será cobrada uma taxa</p>
| 31) Cliente clica em detalhes e em seguida em pagar taxa  |   |  
|   | <p>32) Sistema solicita o pagamento da taxa apresentando os métodos de pagamento aceitos pela IMBags</p> |  
| 33) Cliente seleciona o método de pagamento escolhido |   |  
|  | <p>34) Sistema apresenta o formulário ou os códigos para efetuar a compra </p> |  
| 35) Cliente preenche o formulário com os dados solicitados para efetuar o pagamento ou realiza o pagamento via o código gerado dependendo do método escolhido |   |  
|   | <p>36) Sistema aguarda aprovação do pagamento<p>37) Sistema recebe confirmação de pagamento</p><p>38) Sistema informa ao cliente que o pagamento foi confirmado</p> |  


* Nesse caso, no passo 30 o cliente pode não fazer o pagamento da taxa, assim o sistema não recebe a confirmação do pagamento e o fluxo, então, seria o seguinte:  

###### _Passo 37: Sistema não recebe confirmação de pagamento_  


|  Ações do Ator | Ações do Sistema  |   
|-----|-----|   
|   | <p>37) Sistema não recebe confirmação de pagamento</p><p>38) Sistema bloqueia o CPF desse usuário para agendamento de aluguel em nossa plataforma</p> |  
 


