## Lista de Endpoints

### Auth Routes

`POST /auth/verify-email`
> _Envia um e-mail contendo o código de verificação._

`POST /auth/validate-code`
> _Valida o código enviado para o e-mail do usuário._

`POST /auth/signup`
> _Cria um novo usuário comum no sistema._

`POST /auth/signin`
>  _Realiza login e retorna o token JWT._

`POST /auth/reset-password`
>  _Atualiza a senha após verificação por código._

`POST /auth/forgot-password`
>  _Envia um e-mail com instruções para recuperação de senha._

`GET /auth/me`
>  _Retorna dados do usuário autenticado via token._

`GET /auth/admin/users/{id}`
>  _Retorna dados de um usuário com base no UUID (Admin)._

`POST /auth/admin/signup`
>  _Cria um usuário administrador._

`GET /auth/admin/employees/search`
>  _Busca funcionários aplicando filtros._

`GET /auth/admin/clients/search`
>  _Busca clientes aplicando filtros._

`PUT /auth/admin/employees/update/{id}`
>  _Atualiza dados de um funcionário específico._

`PUT /auth/admin/clients/update/{id}`
>  _Atualiza nome, pontos e ativo do cliente._

`PUT /auth/me/update`
>  _Atualiza dados do próprio usuário (nome/senha/active)._

***

### Product Routes

`GET /products?curr=USD`
>  _Lista produtos já convertidos para a moeda desejada._

`GET /products/{id}`
>  _Busca detalhes de um produto usando o gameID._

`POST /products/rating/{id}`
>  _Envia nota/avaliação para um produto._

`GET /products/categories`
>  Retorna todas as categorias cadastradas.

`GET /products/platforms`
>  Retorna todas as plataformas cadastradas.

`POST /ws/addProduct`
>  Cria um novo produto (Admin).

`DELETE /ws/removeProduct`
>  Remove um produto (Admin).

`PUT /ws/updateProduct`
>  Atualiza dados de um produto (Admin).

***

### Currency Routes

`GET /currency/{amount}/{from}/{to}`
>  _Converte valores entre duas moedas usando parâmetros: quantidade, moeda inicial e moeda alvo._

***

### Order Routes

`POST /orders`
>  _Cria um novo pedido com base no carrinho enviado._

`GET /orders/{orderId}`
>  _Retorna todos os detalhes do pedido (itens + pagamento + status)._

`GET /orders/user?currency=USD&status=&orderBy=createdAt&direction=desc`
>  _Lista pedidos do usuário autenticado._

`PUT /orders/{orderId}/cance`l
>  _Cancela um pedido ainda não pago._

`PUT /orders/{orderId}/complete`
> _Marca pedido como concluído após pagamento aprovado._

`POST /orders/apply-coupon`
>  _Aplica um cupom ao pedido e retorna novos valores._

`POST /coupons`
>  _Cria um novo cupom (Admin)._

`GET /coupons/{code}`
>  _Busca informações sobre um cupom pelo código._

`POST /orders/{orderId}/payment/pix`
>  _Gera QR Code PIX e altera o status para WAITING_PIX._

`POST /orders/payment/pix/confirm`
>  _Confirma pagamento PIX (processo interno)._

`POST /orders/{orderId}/payment/card`
>  _Processa pagamento por cartão._

`GET /admin/orders`
>  _Lista pedidos dos clientes para administradores._

***

# Autenticação

As APIs utilizam JWT Bearer Token para a autenticação de rotas protegidas, esse token é gerado pela API de SignIn e é enviado para todas as outras APIs via Bearer Token em seus respectivos Authorization. Lembrando que quando um cliente fizer login o token gerado será com suas permissões e autorizações de Usuário, já um Admin gera um token com as suas respectivas autorizações para administração do App.

Exemplo:

Authorization: Bearer **SEU_TOKEN**

***

## Exemplos de Uso:

Todas nossas APIs tem suas próprias portas, mas para segurança todas são distribuídas pelo Gateway, nesse caso é importante que todas as chamadas sejam na porta 8765.

Exemplo 1: Conversão de Moedas

`curl -X GET http://localhost:8765/currency/200/USD/BRL`

Retorno:
```
{
    "id": 1,
    "source": "USD",
    "target": "BRL",
    "conversionRate": 5.3524,
    "convertedValue": 1070.48,
    "enviroment": "Currency service on port: 8100 - Source: Local Database"
}
```

Exemplo 2: Chamada de Informações do Usuário que esta logado

```
curl -X GET http://localhost:8765/auth/me 
  -H "Authorization: Bearer TOKEN_AQUI"
```

Retorno:
```
{
    "id": "4a9e2299-6439-4d90-858d-9fb1e65a3269",
    "name": "ManagerStore",
    "email": "manager@email.com",
    "active": true,
    "point": 0,
    "roles": [
        "ROLE_MANAGER_STORE"
    ],
    "permissions": [
        "CLIENTS_ADMIN",
        "PROMOTIONS_ADMIN",
        "ORDERS_ADMIN",
        "PRODUCTS_ADMIN",
        "EMPLOYEES_ADMIN"
    ]
}
```

Exemplo 3: Login do Usuário

```
curl -X POST http://localhost:8765/auth/signin 
  -H "Content-Type: application/json" 
  -d '{
    "email":"user@example.com",
    "password":"123456"
  }'
```

Retorno:
```
{
    "access_token": "eyJhbGciOiJIUzI1NiJ9.eyJyb2xlcyI6WyJNQU5BR0VSX1NUT1JFIl0sImlkIjoiNGE5ZTIyOTktNjQzOS00ZDkwLTg1OGQtOWZiMWU2NWEzMjY5IiwiZW1haWwiOiJtYW5hZ2VyQGVtYWlsLmNvbSIsImlhdCI6MTc2MzkwODAxOSwiZXhwIjoxNzYzOTk0NDE5fQ.KfwyePXrmACbE23sNsVUK7xA6-hW2sKFlyeX6_dZD5w"
}
```