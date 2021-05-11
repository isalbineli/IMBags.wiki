| Autor: Matheus Morais Almeida de Modesti | TIA: 4199569-4 |
|-----|-----|


## Cliente IMBAGS

|  Identificador |  UC002 |  001 | |
|-----|-----|  
| Nome  | Aprovar e confirmar agendamento  |  
| Atores |  Administrador do Sistema (principal) |  
| Sumário  |  Permite que o cliente realize seu cadastro após análise prévia do e-mail, dados pessoais e compliance e receba seus produtos |  
| Complexidade  | Alto  |  
| Pré-Condições  |  Deve possuir e-mail, dados pessoais, login e senha forte de 8 caracteres, com letras maiúsculas, minúsculas, símbolos e números e | | | login ativo na plataforma |  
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
| <p>6) Administrador seleciona o tipo de cliente (Vendedor ou Comprador) e verifica a disponibilidade dos produtos desejados |   |  
|   |  <p>7) Sistema exibe uma tela apresentando para confirmação: tempo de uso da bolsa, nome e CPF do cliente que solicita o jogo e numero de identificação do contrato com o fornecedor/vendedor e método de pagamento solicitado. </p><p>
| <p>8) Administrador confirma informações recebidas da base de dados </p>|  
|   | 9) Sistema envia para o fornecedor escolhido uma solicitação contendo os dados submetidos pelo cliente |   |  
|   | 10) Sistema envia notificação por email para o Administrador e Cliente |  
| <p>11) Administrador armazena a confirmação para registro futuros |   |  
|   | <p>12) Sistema armazena aguarda confirmação do fornecedor</p><p>13) Sistema notifica o Adminitrador da sua resposta e aprovação do envio da bolsa </p>|  
| <p>14) Administrador acessa a resposta do fornecedor |   |  
| <p>15) Administrador vincula na plataforma o relacionamento entre cliente e fornecedor com a compra emitida</p><p>
|   | 16) Sistema exibe informações finais do processo, validade do login, perfil associado e histórico de transações</p><p>
|   | 17) Sistema salva informações e envia notificações finais para cliente, fornecedor, entregador e administrador. |

### Segundo

|  Identificador |  UC002 |  002
|-----|-----|  
| Nome  | Solicitar o pagamento aos fornecedores  |  
|  Atores |  Administrador do Sistema (principal) |  
| Sumário  |  Permite que o cliente receba seus produtos após a confirmação do Administrador |  
| Complexidade  | Médio  |  
| Pré-Condições  |  Administrador com login ativo na plataforma |  
|  Pós-Condições | Armazenamento da chave (senha) em cofre de senhas, uso de rotinas liberadas  |  
|  Pontos e Inclusão  |  N/A |  
|  Pontos de Extensão | *Necessário ajuste de permissões em um 2º momento do negócio. Muitos usuários como Administrador, não é uma boa prática |  

## Fluxo Principal 2

|  Ações do Ator | Ações do Sistema  |  
|-----|-----|  
|   |1) Sistema envia notificação com nome, quantidade, coloração e detalhes do pedido recebido  |   |  
| <p>2) Administrador entra na plataforma para analisar os dados informados e solicitação</p><p>3) Admin verifica com o fornecedor a disponibilidade</p> |  
|   | 4) Sistema envia a confirmação do pedido para o fornecedor  |   |  
|   | 5) Sistema confirma a solicitação e notifica o Administrador |  
|   | 6) Sistema salva informações e envia notificações finais para cliente, fornecedor, entregador e administrador | 

### Terceiro

|  Identificador |  UC002 |  003
|-----|-----|  
| Nome  | Restringir usuários (clientes e/ou fornecedores)  |  
|  Atores |  Administrador do Sistema (principal) |  
| Sumário  |  Permite que o administrador bloqueio o perfil/usuário de um cliente ou fornecedor |  
| Complexidade  | Médio  |  
| Pré-Condições  |  Administrador com login ativo na plataforma |  
|  Pós-Condições | Armazenamento da chave (senha) em cofre de senhas, uso de rotinas liberadas  |  
|  Pontos e Inclusão  |  N/A |  
|  Pontos de Extensão | *Necessário ajuste de permissões em um 2º momento do negócio. Muitos usuários como Administrador, não é uma boa prática |  

## Fluxo Principal 3

|  Ações do Ator | Ações do Sistema  |  
|-----|-----|  
|   | 1) Sistema envia notificação com nome, email, data de aniversário, CPF e forma de pagamento ou recebimento na plataforma online para criar login.  
|   | 2) Sistema verifica se o login ou dados relacionados estão em uma blacklist |   |  
|   | 3) Sistema encaminha a solicitação com informações e notifica o Administrador sobre possível fraude |  
| <p>4) Administrador verifica informações manualmente e confirma a ação do sistema ou ignora ou bloqueia </p>|  
|   | 5) Sistema salva informações. |

## Fluxos Alternativos

### _Passo 2: Dados e informações da conta cliente ou fornecedor duplicadas e inválidos_  


|  Ações do Ator | Ações do Sistema  |  Fluxo 01
|-----|-----|  
|   | <p>1) Sistema informa que os dados informados estão duplicados</p>2) Sistema volta a operar no passo 8 para alterações do Administrador manuais </p> |


### _Passo 4: Reset de senha_


|  Ações do Ator | Ações do Sistema  |  Fluxo 01 |
|-----|-----|  
|   | <p> 3) Sistema recebe a solicitação, envia uma confirmação de reset para o email cadastrado|  
| 4) Cliente preenche uma nova senha e confirma  | 
|   | <p> 5) Sistema valida recebe a credencial e armazena em seu banco de dados </p>|
| 6) Cliente pode realizar o login novamente </p> |  


### _Passo 4: Reset de senha_


|  Ações do Ator | Ações do Sistema  |  Fluxo 01 |
|-----|-----|  
|   | <p> 3) Sistema recebe a solicitação, envia uma confirmação de reset para o email cadastrado|  
| 4) Cliente preenche uma nova senha e confirma  | 
|   | <p> 5) Sistema valida recebe a credencial e armazena em seu banco de dados </p>|
| 6) Cliente pode realizar o login novamente </p> | 

### _Passo 3: Bloqueio de Fornecedor


|  Ações do Ator | Ações do Sistema  |  Fluxo 03 |
|-----|-----|  
|   | <p> 3) Sistema não encaminha a solicitação com informações e notifica o Administrador sobre possível fraude |
| 4) Administrador entra manualmente a qualquer momento para alterar uma situação cadastral | 
|   | <p> 5) Sistema vgrava as alterações e armazena em seu banco de dados </p>|
| 6) Cliente ou fornecedor não podem realizar o login novamente </p> | 

