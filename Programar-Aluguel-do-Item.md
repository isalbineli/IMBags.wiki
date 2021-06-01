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
|  Pós-Condições | Solicitação de pedido para aluguel gerada |  
|  Pontos de Inclusão  |  N/A |  
|  Pontos de Extensão | N/A  |  

## Fluxo Principal  

|  Ações do Ator | Ações do Sistema  |  
|-----|-----|  
|  | 1) Sistema exibe na tela um leque de opções de bolsas disponíveis para aluguel, disponibilizando a ferramenta de busca para o cliente otimizar seu tempo |  
| 2) Cliente busca e escolhe a bolsa desejada |   |  
|   |   3) Sistema apresenta uma tela com as informações sobre o item, solicitando a quantidade de bolsas desejada, a data inicial e final em que o cliente deseja realizar o aluguel e o CEP da entrega e retirada |  
| 4) Cliente informa a quantidade desejada da bolsa escolhida, a data inicial e final em que gostaria de realizar o aluguel e o CEP |   |  
|   |   5) Sistema apresenta o valor para o período escolhido de acordo com a quantidade de bolsas selecionadas e o valor do frete para o CEP selecionado; e da a opção do cliente prosseguir com o aluguel adicionando este item ao carrinho (previamente vazio ou já com algum outro item) | 
| 6) Cliente confirma para prosseguir com o agendamento do aluguel daquele item, o adicionando ao carrinho |   |  
|  | <p>7) Sistema apresenta no carrinho o resumo dos itens solicitados pelo cliente com as informações de quantidade, valor para os dias escolhidos, frete, cálculo do valor total; e a opção de finalizar o agendamento do aluguel, efetuando pagamento </p> |  
| 8) Cliente confirma para prosseguir com a finalização do agendamento do aluguel |   |  
|  | <p>9) Sistema solicita o pagamento apresentando os métodos de pagamento aceitos pela IMBags</p> |  
| 10) Cliente seleciona o método de pagamento escolhido e realiza o pagamento através do método escolhido (preenche o formulário com os dados do cartão de crédito ou realiza o pagamento via o código PIX ou boleto gerado). |   |  
|   | <p>11) Sistema valida os dados</p><p>12) Sistema envia solicitação para o administrador</p> |  


## Fluxo Alternativo  

### _Passo 4: Quantidade Indisponível_  


|  Ações do Ator | Ações do Sistema  |  
|-----|-----|  
|   | <p> 5) Sistema informa que a quantidade inserida está indisponível</p><p> 6) Sistema da opção de inserir novamente uma nova quantidade ou voltar para a página inicial</p>  |  
|7) Cliente insere quantidade disponível||  
||<p>8) Sistema volta a operar no passo 4 do fluxo principal </p>|  


### _Passo 4: Nenhuma data de aluguel disponível_  


|  Ações do Ator | Ações do Sistema  |  
|-----|-----|  
|   | <p> 5) Sistema informa que não há datas disponíveis</p><p> 6) Sistema da opção de voltar para tela inicial</p> |  
|  7) Cliente seleciona para voltar a tela de início |   |  
|   |  8) Sistema volta a operar no passo 1 do fluxo principal |  


### _Passo 4: CEP inserido incorretamente_  


|  Ações do Ator | Ações do Sistema  |  
|-----|-----|  
|   | <p> 5) Sistema informa que o CEP informado não é válido</p><p> 6) Sistema da opção de inserí-lo novamente</p>  |  
|7) Cliente insere o CEP novamente||  
||<p>8) Sistema volta a operar no passo 4 do fluxo principal </p>|  


### _Passo 11: Dados incorretos ou inválidos_  

|  Ações do Ator | Ações do Sistema  |  
|-----|-----|  
| | <p>11) Sistema informa que os dados estão incorretos</p><p>12) Sistema volta para passo 9</p> |  



