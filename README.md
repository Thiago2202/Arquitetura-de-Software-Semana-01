# Arquitetura de Software — Semana 01

Modelei o fluxo de um pedido de comida inspirado no iFood, desde a confirmação no app até o acompanhamento da entrega.

![Diagrama UML com os aplicativos, os serviços e o banco de pedidos](docs/diagrama-componentes.png)

## Componentes

| Componente | Responsabilidade |
| --- | --- |
| App Cliente | Confirma o pedido e acompanha o status. |
| App Restaurante | Aceita o pedido e atualiza o preparo. |
| App Entregador | Recebe a corrida e atualiza o status da entrega. |
| Balanceador e API Gateway | O balanceador distribui as requisições entre as réplicas do gateway. O gateway encaminha cada chamada ao serviço certo. |
| Serviço de Pedidos | Registra o pedido e coordena a cobrança e a entrega. |
| Serviço de Pagamentos e provedor de cobrança | O serviço solicita a autorização. O provedor processa a transação. |
| Serviço de Entregas | Atribui a corrida e informa o status ao app. |
| Banco principal e réplica | O principal grava os pedidos e seria um ponto único de falha. Com failover configurado, a réplica pode assumir se ele cair. |

## Fluxo do pedido

Quando o cliente toca em **Confirmar pedido**, o app envia uma requisição REST por HTTPS. O balanceador encaminha a requisição a uma réplica do gateway, que chama o Serviço de Pedidos. O serviço registra o pedido e solicita a cobrança. Após a aprovação, o restaurante aceita e prepara o pedido. Quando ele está pronto, o Serviço de Pedidos solicita a corrida ao Serviço de Entregas, e o cliente acompanha o status no app.

[Diagrama editável no draw.io](docs/diagrama-componentes.drawio)
