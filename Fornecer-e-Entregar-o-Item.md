| Autora: Bárbara Teixeira Duarte | TIA: 4161519-0 |
|-----|-----|

**#Visão do entregador ** 

|Identificador | UC003 |
|-----|-----|
| Nome | Entregar o pedido |
| Ator | Primario: Entregador, cliente |
|      |Secundario: Fornecedor, transportadora |
| Sumário  | Permite levar os itens comprados pelo usuario até o mesmo | 
| Complexidade | Media  |
| Pré-condição  | Usuario estar logado/castrado |
|               | Usuario agendar o día que deseja recebee o produto |
|               | Ter o responsavel por receber o objeto na residencia solicitada | 
| Pós-condição  | Retirar a bolsa na residencia do usuário e devolve-la ao forncedor |
|               | Usuário cancela o pedido e a notificação chega até o administrador do negocio |
|               | Pedido entregue, notificação da conclusão da entrega |
| Ponto de incusão | N/A |
| Ponto de extensão | N/A |

|-----|-----|
**#Fluxo Principal**
|-----|-----|
| Ações  do ator |Ações  do Sistema |
|-----|-----|
| 1) Usuário consulta informação a respeito das datas disponiveis para entrega |
| | 2) Sistema exibe os agendamentos já existentes |
| 3) Usuário solicita agendamento |
| |4) Sistema exibe as datas disponiveis | 
| 5) Usuário informa o dia escolhido |
| | 6) Sistema recebe, agenda e envia um e mail de notificaçãoa respeito da data da entrega  |
| | 7) Sistema confirma a solicitação de pagamento |
| | 8) Sistema envia um email com codigo de rastreamento do/s produto/s solicitado/s para que o usuário possa acompanhar a entrega de seu pedido  |
| 9) O produto é retirado pelo entregador  |
| | 10) Entregador encamminha o produto até a residencia informada |
| 11)Usuário notifica o recebimento do produto  |
| 12) Entregador confirma a enterga à residencia | 
| | 13) Sistema passa as notificações ao vendedor |

**#Fluxo Alternativo **
|-----|-----|
**#1) Cliente cancela o pedido**
|-----|-----|
| Ações  do ator | Ações do sistema  |
|-----|-----|
| 14) Usuário efetiva o cancelamento do produto dentro do prazo permitido | 
| | 15)Sistema emite a notificação e cancela emissão/separação do/s produto/s |
| | 16)Sistema volta a operar normalmente e deixa as informações requerida pelo usuário salvas caso ele deseje realizar novamente a compra  |

**#2)Cliente não recebe o pedido ou o pedido chega danificado ao mesmo **
|-----|-----|
| Ações do ator  | Ações do sistema |  
|-----|-----|
| 14) Usuário notifica que não recebeu ou a respeito da danificação do produto |
| | 15) Sistema emite a notificação ou vendedor para averiguação da danificação/perda do produto |
| | 16) Se o produto foi perdido ou danificado durante o processos de entrega pela tranportadora e/ou fornecedora, o mesmo sera resposavel pelo reembolso do cliente |
| | 17)Após a analise da situação, o sistema efetiva o reembolso  |
| | 18)Sistema envia um e mail de notificação a  respeito do reembolso do produto  |
| 19)Usuário recebe o reebolso do produto |


**#3)Endereço invalido ou ausencia de uma entidade resposavel para/por receber o item solicitado **
|-----|-----|
| Ações  do ator | Ações do sitema  |
|-----|-----|
| 14) Entregador emite uma notificação de que o endereço esta incorreto ou de que não ha ninguem para receber o produto  |
| | 15) Sistema emite notificação ao vendedor  |
| 16) Vendedor tentar entrar em contato com o cliente para remarcar a entrega ou para confirmar o endereço da residencia  |
| | 17)Sistema emite a notificação de contato feita pelo vendedor |
| 18) usuário recebe e opta por prosseguir com a compra  do produto  |
| 19)Caso haja negligencia pela parte do cliente em relação ao recebimeto do produto, ele arca com uma ulta de 20% sob o valor do produto  |
| | 20) Sistema fica no aguardo das proximas etapas e se nada for concretizado(ou ao final da realização), ele volta a operar  normalmente  |


**## Diagrama  **

<p align="center">
  <img src="https://github.com/isalbineli/IMBags/blob/main/diagrama 3.png" >  
</p>



