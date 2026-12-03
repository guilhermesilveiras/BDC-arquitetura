# BDC-arquitetura

![Diagrama de arquitetura](bdc-arquitetura.png)

A arquitetura foi pensada para lidar com picos de acesso, garantir a consistência do estoque de ingressos e evitar que a velocidade da conexão dos usuários seja um fator determinante.

## Fluxo de compra

1. O usuário acessa a aplicação e recebe uma posição na fila virtual.
2. A entrada no processo de compra é controlada de acordo com a posição na fila, a capacidade do sistema e o estoque disponível.
3. Um ingresso é reservado no banco de dados antes de o usuário iniciar o pagamento.
4. O usuário possui um tempo determinado para concluir a compra.
5. Caso o pagamento seja confirmado, o ingresso é emitido. Caso a reserva expire, o ingresso retorna ao estoque.

## Decisões de arquitetura

### Controle de concorrência

O PostgreSQL é utilizado como fonte de verdade para o estoque de ingressos. As reservas são realizadas através de transações atômicas, utilizando bloqueios de registros ou atualizações condicionais para impedir que o estoque fique negativo.

### Fila de espera

A fila segue o modelo FIFO (First In, First Out), com posições determinadas pelo servidor. O Redis permite consultar a posição dos usuários sem gerar consultas constantes ao banco de dados principal.

A reserva do ingresso acontece por ordem de admissão, antes do checkout, evitando que um usuário ultrapasse outro simplesmente por possuir uma conexão mais rápida.

Para usuários que acessarem a plataforma antes da abertura das vendas, pode ser realizado um sorteio das posições iniciais.

### Escalabilidade

Os serviços são independentes e podem escalar horizontalmente conforme a demanda. O Load Balancer distribui as requisições, enquanto o API Gateway controla a taxa de acesso aos serviços.

A fila virtual também funciona como um mecanismo de controle de carga, limitando a quantidade de usuários que acessam simultaneamente o processo de compra.

### Pagamentos e processamento assíncrono

O serviço de pagamento utiliza chaves de idempotência para evitar cobranças duplicadas. A confirmação do pagamento e a expiração da reserva são tratadas de forma transacional para evitar inconsistências.

O Message Broker desacopla operações que não precisam ser executadas de forma síncrona, como o envio de notificações e a entrega dos ingressos.

## Tecnologias propostas

- **PostgreSQL:** estoque, reservas e pedidos.
- **Redis:** cache, sessões e fila virtual.
- **RabbitMQ:** comunicação assíncrona entre serviços.
- **REST APIs:** comunicação síncrona entre serviços.
- **CDN e WAF:** distribuição de conteúdo e proteção da aplicação.
- **Load Balancer e Autoscaling:** distribuição de carga e escalabilidade horizontal.
