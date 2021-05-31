| Autora: Bárbara Teixeira Duarte | TIA: 4161519-0 |
|-----|-----| 

## Visão Entregador

|Identificador | UC004 |
|--------------|-------|
| Nome | Entregar e Retirar o Item |
| Atores | Entregador que irá ficar responsável por entregar e retirar a bolsa no endereço do cliente |  
| Sumário | Deve entregar e retirar a bolsa no endereço do cliente |  
| Complexidade | Baixa |  
| Pré-Condições | Estar cadastrado em nosso banco de entregadores e ter uma boa reputação com a empresa |  
| Pós-Condições | Entregar e Retirar a bolsa com o cliente |  
| Pontos de Inclusão | N/A |  
| Pontos de Extensão | N/A |  

## Fluxo Principal  

|  Ações do Entregador | Ações do Sistema  |  
|----------------------|-------------------|  
||<p>1) Sistema disponibiliza entrega em "Pedidos Agendados"</p><p>2)  ||
|<p>2) Entregador confirma a solicitação da entrega mais recente</p><p>3) ||
||<p>3) Sistema notifica cliente que o pedido esta em andamento</p> ||
|<p>4) Entregador confirma a retirada de pedido de fornecedor</p>||  
||<p>5) Sistema envia ao cliente que o pedido já esta a caminho</p>|  
|<p>6) Entregador informa ao sistema que realizou a entrega à cliente</p>||  
||<p>7) Sistema notifica cliente que o pedido chegou</p><p>11) Sistema muda para tela de devolucao onde cliente acompanha o tempo restante com o item</p>|  

|<p>8) Entregador confirma a recepção do alerta</p><p>13) Entregador se dirige ao primeiro destino (local do cliente)<p>14) Entregador chega ao local e pega a bolsa</p><p>15) Entregador informa ao sistema que já está com o pedido novamente</p>||  
||<p>16) Sistema recebe informação e armazena em seu banco de dados</p>|  
|<p>17) Entregador se dirige ao segundo destino (local do fornecedor)</p><p>18) Entregador chega ao local e faz a devolução do pedido</p><p>19) Entregador informa ao sistema que realizou a devolução</p>||  
||<p>20) Sistema recebe a informação e armazena em seu banco de dados</p>|  

## Fluxo Alternativo  

### _Passo 2 e Passo 12: Não confirmação do entregador_

* Nesse momento pode ser que o entregador não confirme que recebeu a solicitação

|  Ações do Entregador | Ações do Sistema  |  
|----------------------|-------------------| 
| 2) Entregador não confirma que recebeu a solicitação |  |    
|  | <p>3) Sistema solicita o pedido a outro entregador</p><p>4) Sistema volta a operar no passo 1 do fluxo principal</p> |   


### _Passo 8: Entregador tem problemas com a entrega_

* Nesse momento pode ser que o entregador não encontre o cliente no local para realizar a entrega

|  Ações do Entregador | Ações do Sistema  |  
|----------------------|-------------------|  
| <p>8) Entregador não consegue realizar a entrega</p><p>9) Entregador informa o acontecido ao sistema</p> |  |   
|  | 9) Sistema recebe informação e solicita que o administrador entre em contato com o cliente para entender o ocorrido e seguir para os próximos passos |   


### _Passo 14: Entregador tem problemas com a devolução_

* Nesse momento pode ser que o entregador vá até o local e o cliente não faça a devolução da bolsa ou até mesmo que não o encontre no local

|  Ações do Entregador | Ações do Sistema  |  
|----------------------|-------------------|  
| <p>14) Entregador tem problemas para pegar a bolsa de volta</p><p>15) Entregador avisa ao sistema o problema</p> |  |   
|  | <p>16) Sistema recebe a informação e notifica o cliente</p> |   
  


