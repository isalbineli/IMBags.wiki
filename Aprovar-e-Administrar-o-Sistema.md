| Autor: Matheus Morais Almeida de Modesti | TIA: 4199569-4 |
|-----|-----|


## Cliente IMBAGS

|  Identificador |  UC002 |  
|-----|-----|  
| Nome  | Aprovar Solicitação  |  
|  Atores |  Administrador do Sistema (principal) |  
| Sumário  |  Permite que o cliente realize seu cadastro após análise prévia do e-mail, dados pessoais e compliance |  
| Complexidade  | Alto  |  
| Pré-Condições  |  Deve possuir e-mail, login e senha forte de 8 caracteres, com letras maiúsculas, minúsculas, símbolos e números e login ativo na plataforma |  
|  Pós-Condições | Armazenamento da chave (senha) em cofre de senhas, uso de rotinas liberadas  |  
|  Pontos e Inclusão  |  N/A |  
|  Pontos de Extensão | *Necessário ajuste de permissões em um 2º momento do negócio. Muitos usuários como Administrador, não é uma boa prática |  

## Fluxo Principal  

|  Ações do Ator | Ações do Sistema  |  
|-----|-----|  
|   |1) Sistema envia notificação com nome, email, data de aniversário, CPF e forma de pagamento ou recebimento na plataforma online para criar login.  |   |  
| <p>2) Administrador entra na plataforma para analisar os dados informados e criação de usuário</p><p>3) Admin associa permissões básicas e de consulta para o novo usuário</p> |  
|   | 4) Sistema envia a senha aleatória gerada para o email do usuário cadastrado  |   |  
|   | 5) Sistema confirma o envio do email e notifica o Administrador |  
| 6) Administrador seleciona o tipo de cliente (Vendedor ou Comprador) e associa os produtos desejados |   |  
|   |  <p>7) Sistema exibe uma tela apresentando para confirmação: tempo de uso da bolsa, nome e CPF do cliente que solicita o jogo e numero de identificação do contrato com o fornecedor/vendedor e método de pagamento solicitado. </p><p>
| 8) Administrador confirma informações recebidas da base de dados </p>|  
|   | 9) Sistema envia para o fornecedor escolhido uma solicitação contendo os dados submetidos pelo cliente |   |  
|   | 10) Sistema envia notificação por email para o Administrador e Cliente |  
| 11) Administrador armazena a confirmação para registro futuros |   |  
|   | <p>12) Sistema armazena aguarda confirmação do fornecedor</p><p>13) Sistema notifica o Adminitrador da sua resposta e aprovação do envio da bolsa </p>|  
| 14) Administrador acessa a resposta do fornecedor |   |  
| <p>15) Administrador vincula na base e plataforma a permissão entre cliente x fornecedor e a compra emitida”</p><p>
|   | 16) Sistema exibe informações finais do processo, validade do login, perfil associado e histórico de transações</p><p>
|   | 17) Sistema salva informações e envia notificações finais para cliente, fornecedor, entregador e administrador.
  


## Fluxo Alternativo  

### _Passo 1: Dados da conta incorretos_  


|  Ações do Ator | Ações do Sistema  |  
|-----|-----|  
|   | <p>1) Sistema informa que os dados informados estão incorretos</p><p>2) Sistema volta a operar no passo</p>|  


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
  <img src="MEU FLUXO" >  
</p>




