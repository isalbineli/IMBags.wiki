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
||<p>1) Sistema solicita ao entregador designado que ele pegue a bolsa com o fornecedore e entregue-a ao cliente, informando todos os dados necessários (nomes, endereços, etc)</p>|  
|<p>2) Entregador confirma a solicitação</p><p>3) Entregador se dirige ao primeiro destino (local do fornecedor)</p><p>4) Entregador chega ao local e pega a bolsa</p><p>5) Entregador informa ao sistema que já está com o pedido</p>||  
||<p>6) Sistema recebe informação e armazena em seu banco de dados</p>|  
|<p>7) Entregador se dirige ao segundo destino (local do cliente)</p><p>8) Entregador chega ao local e faz a entrega do pedido</p></p>9) Entregador informa ao sistema que realizou a entrega</p>||  
||<p>10) Sistema recebe a informação e armazena em seu banco de dados</p><p>11) Sistema manda um alerta no dia da retirada, reforçando as informações iniciais e qual deve ser a rota a ser trilhada</p>|  
|<p>12) Entregador confirma a recepção do alerta</p><p>13) Entregador se dirige ao primeiro destino (local do cliente)<p>14) Entregador chega ao local e pega a bolsa</p><p>15) Entregador informa ao sistema que já está com o pedido novamente</p>||  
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
  


## Diagrama

<p align="center">
  <img src="https://github.com/isalbineli/IMBags/blob/main/DIAGRAMA%20ENTREGADOR%20(1).jpg" width="1000000000" >  
</p>