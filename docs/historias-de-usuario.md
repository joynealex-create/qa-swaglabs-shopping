# Histórias de Usuário — SwagLabs Shopping

## US-01 — Realizar compra de produtos na loja virtual

### História de usuário

Como cliente da loja virtual SwagLabs, quero acessar minha conta, visualizar os produtos disponíveis, adicionar ou remover itens do carrinho e finalizar uma compra, para adquirir os produtos desejados de maneira simples e segura.

### Critérios de aceitação

1. O sistema deve permitir o acesso com credenciais válidas.
2. O sistema deve impedir o acesso quando as credenciais forem inválidas ou os campos obrigatórios estiverem vazios.
3. Após o login, o sistema deve apresentar o catálogo de produtos com nomes, imagens e preços.
4. O usuário deve conseguir adicionar produtos ao carrinho.
5. O usuário deve conseguir remover produtos do carrinho.
6. O sistema deve permitir avançar para o checkout.
7. O sistema deve validar o preenchimento dos campos obrigatórios durante o checkout.
8. O sistema deve apresentar o resumo do pedido antes da finalização.
9. Após a confirmação, o sistema deve apresentar uma mensagem informando que a compra foi concluída.

### Casos de teste relacionados

| ID | Caso de teste |
|---|---|
| CT-01 | Login com credenciais válidas |
| CT-02 | Login com senha inválida |
| CT-03 | Tentativa de login com campos vazios |
| CT-04 | Visualizar catálogo de produtos |
| CT-05 | Adicionar produto ao carrinho |
| CT-06 | Remover produto do carrinho |
| CT-07 | Completar compra |
| CT-08 | Checkout com campos obrigatórios vazios |

### Status

História documentada retrospectivamente com base nas funcionalidades e nos testes executados no projeto SwagLabs Shopping.
