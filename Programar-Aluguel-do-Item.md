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
| 1) Cliente tenta fazer o login na plataforma online utilizando seu e-mail e senha  |   |  
|   | <p>2) O sistema busca o e-mail e a senha no banco de dados em busca do cadastro do cliente</p><p>3) O sistema exibe na tela um leque de opções de bolsas disponíveis para aluguel</p> |  
| 4) Cliente seleciona a bolsa desejada  |   |  
|   |   5) Sistema apresenta as datas disponíveis para o aluguel da bolsa |  
| 6) Cliente seleciona a data que gostaria de fazer o aluguel |   |  
|   |  <p>7) Sistema apresenta o valor do aluguel </p><p>8) Sistema solicita o CEP da entrega</p>|  
| 9) Cliente insere o CEP  |   |  
|   | 10) Sistema faz o cálculo do valor da bolsa + frete de entrega e retirada |  
| 11) Cliente confirma o valor  |   |  
|   | <p>12) Sistema armazena o pedido do aluguel no banco de dados</p><p>13) Sistema solicita o pagamento através de um formulário e dando opções de métodos de pagamento </p>|  
| 14) Cliente preenche o formulário e faz tentativa de efetuar o  pagamento |   |  
|   |  <p>15) Sistema valida os dados e aguarda aprovação de pagamento exibindo mensagem de “Aguardando confirmação de pagamento”</p><p>16) Sistema recebe confirmação de pagamento</p><p>17) Sistema informa ao cliente que o pagamento foi confirmado</p>|  
| <p>18) Cliente recebe o produto</p><p>19) Cliente devolve o produto</p> |   |  


## Fluxo Alternativo  

### _Passo 1: Dados da conta incorretos_  


|  Ações do Ator | Ações do Sistema  |  
|-----|-----|  
|   | <p>1) Sistema informa que os dados informados estão incorretos</p><p>2) Sistema volta a operar no passo 1</p>|  


### _Passo 2: Cliente não é cadastrado_  


|  Ações do Ator | Ações do Sistema  |  
|-----|-----|  
|   |  3) Sistema solicita cadastro para usuário novo |  
| 4) Cliente preenche dados e tenta fazer o cadastro  |   |  
|   | <p> 5) Sistema valida dados e armazena o cadastro em seu banco de dados</p><p>6) Sistema volta a operar no passo 1</p>|  


### _Passo 5: Nenhuma data de aluguel disponível_  


|  Ações do Ator | Ações do Sistema  |  
|-----|-----|  
|   | <p> 5) Sistema informa que não há datas disponíveis para alugar aquele item</p><p> 6) Sistema da opção de voltar para tela inicial</p> |  
|  7) Cliente clica para voltar a tela de início |   |  
|   |  8) Sistema volta a operar no passo 3 |  



### _Passo 16: Pagamento não é aprovado_  

|  Ações do Ator | Ações do Sistema  |  
|-----|-----|  
|   | <p> 16) Sistema recebe a informação de que o pagamento não foi aprovado</p><p>17) Sistema informa ao cliente a pendência de pagamento devido a recusa do método de pagamento escolhido</p><p>18) Sistema volta a operar no passo 13</p>|  

## Diagrama  

<p align="center">
  <img src="https://github.com/isalbineli/IMBags/blob/main/diagrama%20cliente%20(2).png" >  
</p>


