| Autora: Bárbara Teixeira Duarte | TIA: 4161519-0 |
|-----|-----|

#Visão do entregador  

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
#Fluxo Principal

| Ações  do ator |
|-----|-----|
|Ações  do Sistema   
| 1) Usuário consulta informação a respeito das datas disponiveis para entrega |
|                    | 2) Sistema exibe os agendamentos já existentes  |
| 3) Usuário solicita agendamento  |
| |4) Sistema exibe as datas disponiveis | 
| 5) Usuário informa o dia escolhido |
| | 6) Sistema recebe, agenda e envia um e mail de notificaçãoa respeito da data da entrega  |
| | 7) Sistema confirma a solicitação de pagamento |
| | 8) Sistema envia um email com codigo de rastreamento do/s produto/s solicitado/s para que oo usuário possa acompanhar a entrega de seu pedido  |
| 9) O produto é retirado pelo entregador  |
| | 10) Entregador encamminha o produto até a residencia informada |
| 11)Usuário notifica o recebimento do produto  |
| 12) Entregador confirma a enterga à residencia | 
| | 13) Sistema passa as notificações ao vendedor |



