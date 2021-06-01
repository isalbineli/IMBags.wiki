| Autora: Bárbara Teixeira Duarte | TIA: 4161519-0 |
|-----|-----| 

## Visão Entregador

|Identificador | UC004 |
|--------------|-------|
| Nome | Entregar e Retirar o Item |
| Atores | Entregador |  
| Sumário | Deve entregar e retirar a bolsa no endereço de fornecedor e cliente |  
| Complexidade | Baixa |  
| Pré-Condições | Estar cadastrado em nosso banco de entregadores e ter uma boa reputação com a empresa |  
| Pós-Condições | Entregar e Retirar a bolsa com o fornecedor e cliente |  
| Pontos de Inclusão | N/A |  
| Pontos de Extensão | N/A |  

## Fluxo Principal  

|  Ações do Entregador | Ações do Sistema  |  
|----------------------|-------------------|  
||<p>1) Sistema disponibiliza entrega em "Pedidos Agendados"</p> ||
|<p>2) Entregador confirma a solicitação da entrega mais recente</p>||
||<p>3) Sistema notifica cliente que o pedido esta em andamento</p> ||
|<p>4) Entregador confirma a retirada de pedido de fornecedor</p>||  
||<p>5) Sistema notifica cliente que o pedido já esta a caminho</p>|  
|<p>6) Entregador confirma entrega à cliente</p>||  
||<p>7) Sistema notifica cliente que o pedido chegou</p><p>8) Sistema muda para tela de "Acompanhar devolução" onde cliente acompanha o tempo restante com o item</p></p9) Sistema avisa o dia da devolução |  
||<p>10) Sistema encaminha pedido para "Pedidos em andamento"</p><p>11)Sistema alerta pedido em andamento que deve ser devolvido ||
|<p>12) Entregador confirma solicitacao de devolucao mais recente</p>|
||<p>15) Sistema notifica cliente que o motoboy esta a caminho</p>||  
|<p>16) Entregador confirma retirada com cliente</p>|  
||<p>17) Sistema notifica cliente que o pedido foi entregue </p>|  
|<p>18) Entregador confirma devolução à fornecedor |  
||<p>19) Sistema finaliza pedido</p>|  

## Fluxo Alternativo  

### _Passo 2: Entregador não confirma "Pedidos Agendados"

* Entregador nao confirma a asolicitacao de entrega_

|  Ações do Entregador | Ações do Sistema  |  
|----------------------|-------------------| 
| 2) Entregador não confirma solicitação em "pedidos agendados" |  |    
|  | <p>3) Sistema solicita o pedido a outro entregador</p> |    

### _Passo 4 e 6: Entregador tem problemas com a entrega_

* Entregador não encontra cliente/fornecedor no local para retirar item de fornecedor ou entregar a cliente
 
|  Ações do Entregador | Ações do Sistema  |  
|----------------------|-------------------|  
| <p>4) Entregador não confirma retirada com fornecedor  |   
|  | <p>5) Sistema recebe informação e solicita que o administrador entre em contato fornecedor para remarcar a retirada|   
| <p>6) Entregador não confirma entrega e cleinte |
|  | <p>7) Sistema recebe informação e solicita que o administrador entre em contato cliente para remarcar a entrega | 

### _Passo 12: Entregador não confirma "pedido em andamento"
* Entregador nao confirma pedido de devolucao do item_

|  Ações do Entregador | Ações do Sistema  |  
|----------------------|-------------------| 
| 12) Entregador não confirma solicitação em "pedidos em andamento" |  |    
|  | <p>13) Sistema solicita o pedido a outro entregador</p> |

### _Passo 16 e 18: Entregador tem problemas com a devolução_

* Entregador não encontra cliente/fornecedor no local para retirar item com cliente e devolver à fornecedor 

|  Ações do Entregador | Ações do Sistema  |  
|----------------------|-------------------|  
| <p>16) Entregador não confirma retirada com cliente  |   
|  | <p>17) Sistema recebe informação e solicita que o administrador entre em contato cliente para remarcar a devolucao |   
| <p>18) Entregador não confirma devolucao à fornecedor|
|  | <p>19) Sistema recebe informação e solicita que o administrador entre em contato fornecedor para remarcar a devolucao  | 
