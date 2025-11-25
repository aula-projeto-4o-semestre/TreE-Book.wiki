Aqui temos a documentação de endpoints disponíveis na arquitetura de microservices

⚠️Suas requisições devem ser feitas através do API Gateway (Porta 8765)

## Autenticação
- A API utiliza JWT (JSON Web Token) para proteger rotas sensíveis (iniciadas por /ws/). Para acessar essas rotas, é necessário enviar o cabeçalho Authorization com o prefixo Bearer.

## Formato do Header:
- HTTP

- Authorization: Bearer <token>

## Lista de Endpoints e Exemplos
- Abaixo estão os principais fluxos de uso da aplicação.
# Documentação dos Endpoints

## Auth Service (Porta: 8900)

### 1. Cadastro de Usuário
- **Método:** POST
- **URL:** `/auth/signup`
- **Descrição:** Registra um novo usuário no sistema com tipo Common
- **cURL:**
```bash
curl --location 'http://localhost:8765/auth/signup' \
--header 'Content-Type: application/json' \
--data-raw '{
  "email": "joao@email.com",
  "name": "João Silva",
  "password": "123456",
  "type": 1,
  "preferedCurrency": "BRL"
}
'
```

### 2. Login de Usuário
- **Método:** POST
- **URL:** `/auth/signin`
- **Descrição:** Autentica usuário e retorna token JWT
- **cURL:**
```bash
curl --location 'http://localhost:8765/auth/signin' \
--header 'Content-Type: application/json' \
--data-raw '{
    "email": "joao@email.com",
    "password": "123456"
}'
```

### 3. Upgrade de Conta
- **Método:** PUT
- **URL:** `/auth/upgrade/{userType}`
- **Descrição:** Converte conta para tipo especificado (Common/Enterprise)
- **cURL:**
```bash
curl --location --request PUT 'http://localhost:8765/auth/upgrade/Enterprise' \
--header 'Content-Type: application/json' \
--data-raw '{
    "email": "joao@email.com",
    "password": "123456"
}'
```

### 4. Obter Moeda Preferida
- **Método:** GET
- **URL:** `/auth/prefered-currency/{userId}`
- **Descrição:** Retorna a moeda preferida do usuário
- **cURL:**
```bash
curl --location 'http://localhost:8765/auth/prefered-currency/2'
```

### 5. Definir Moeda Preferida
- **Método:** PUT
- **URL:** `/auth/prefered-currency/{userId}/{currency}`
- **Descrição:** Define a moeda preferida do usuário
- **cURL:**
```bash
curl -X PUT http://localhost:8900/auth/prefered-currency/1/USD
```

## Product Service

### 1. Buscar Produto com Conversão
- **Método:** GET
- **URL:** `/products/{idProduct}/{targetCurrency}`
- **Descrição:** Retorna produto com preço convertido para moeda especificada
- **cURL:**
```bash
curl -X GET http://localhost:8765/products/1/USD
```

### 2. Buscar Produto sem Conversão
- **Método:** GET
- **URL:** `/products/noconverter/{idProduct}`
- **Descrição:** Retorna produto sem conversão de moeda
- **cURL:**
```bash
curl -X GET http://localhost:8765/products/noconverter/1
```

### 3. Listar Produtos com Filtros
- **Método:** GET
- **URL:** `/products/{targetCurrency}?search={termo}&genreTag={tags}&lang={idioma}`
- **Descrição:** Lista produtos paginados com filtros opcionais
- **cURL:**
```bash
curl -X GET "http://localhost:8765/products/USD?search=java&genreTag=1,2&lang=pt&page=0&size=10"
```

### 4. Consulta SQL Customizada
- **Método:** GET
- **URL:** `/products/query?sqlQuery={query}`
- **Descrição:** Executa consulta SQL personalizada e retorna IDs dos produtos
- **cURL:**
```bash
curl --location 'http://localhost:8765/products/query?sqlQuery=SELECT%20*%20FROM%20tb_product%20WHERE%20price%20%3E%2050'
```

### 5. Criar Produto (Protegido)
- **Método:** POST
- **URL:** `/ws/products`
- **Descrição:** Cria novo produto (requer autenticação e permissão)
- **cURL:**
```bash
curl -X POST http://localhost:8765/ws/products \
  -H "Authorization: Bearer {JWT_TOKEN}" \
  -H "Content-Type: application/json" \
  -d '{
    "title": "Livro Teste",
    "author": "treE-Book",
    "price": 201.0,
    "currency": "BRL",
    "language": "pt",
    "publisher": "Editora",
    "synopsis": "Descrição do livro",
    "genreTagsString": "10,07",
    "pageCount": 201,
    "fileExtension": "pdf",
    "downloadUrl": "https://example.com/livro.pdf",
    "imageUrl": "https://example.com/capa.jpg"
  }'
```

### 6. Atualizar Produto (Protegido)
- **Método:** PUT
- **URL:** `/ws/products/{idProduct}`
- **Descrição:** Atualiza produto existente (requer autenticação e permissão)
- **cURL:**
```bash
curl -X PUT http://localhost:8765/ws/products/1 \
  -H "Authorization: Bearer {JWT_TOKEN}" \
  -H "Content-Type: application/json" \
  -d '{
    "title": "Livro Java Atualizado",
    "author": "Autor",
    "price": 60.0,
    "currency": "BRL",
    "language": "pt",
    "publisher": "Editora",
    "synopsis": "Descrição atualizada",
    "genreTagsString": "01,02",
    "pageCount": 350,
    "fileExtension": "pdf",
    "downloadUrl": "https://example.com/livro-atualizado.pdf",
    "imageUrl": "https://example.com/capa-nova.jpg"
  }'
```

### 7. Deletar Produto (Protegido)
- **Método:** DELETE
- **URL:** `/ws/products/{idProduct}`
- **Descrição:** Remove produto (requer autenticação e permissão)
- **cURL:**
```bash
curl -X DELETE http://localhost:8765/ws/products/1 \
  -H "Authorization: Bearer {JWT_TOKEN}"
```

## Currency Service

### 1. Conversão de Moeda
- **Método:** GET
- **URL:** `/currency/{value}/{source}/{target}`
- **Descrição:** Converte valor entre moedas usando API do Banco Central
- **cURL:**
```bash
curl -X GET http://localhost:8765/currency/100/BRL/USD
```

## Greeting Service

### 1. Saudação Simples
- **Método:** GET
- **URL:** `/greeting?name={nome}`
- **Descrição:** Retorna saudação personalizada
- **cURL:**
```bash
curl -X GET "http://localhost:8080/greeting?name=TreE-Book"
```

### 2. Saudação via POST
- **Método:** POST
- **URL:** `/greeting`
- **Descrição:** Retorna saudação usando dados do corpo da requisição
- **cURL:**
```bash
curl -X POST http://localhost:8765/greeting \
  -H "Content-Type: application/json" \
  -d '{"name": "TreE-Book"}'
```

## Inventory Service (Requer Autenticação)

### 1. Adicionar ao Inventário
- **Método:** POST
- **URL:** `/ws/inventory`
- **Descrição:** Adiciona produtos ao inventário do usuário
- **cURL:**
```bash
curl -X POST http://localhost:8765/ws/inventory \
  -H "Authorization: Bearer {JWT_TOKEN}" \
  -H "Content-Type: application/json" \
  -d '{
    "items": [
      {"productId": 1},
      {"productId": 2}
    ]
  }'
```

### 2. Remover do Inventário
- **Método:** DELETE
- **URL:** `/ws/inventory`
- **Descrição:** Remove produtos do inventário do usuário
- **cURL:**
```bash
curl -X DELETE http://localhost:8765/ws/inventory \
  -H "Authorization: Bearer {JWT_TOKEN}" \
  -H "Content-Type: application/json" \
  -d '{
    "items": [
      {"productId": 2}
    ]
  }'
```

### 3. Listar Inventário
- **Método:** GET
- **URL:** `/ws/inventory?search={termo}&genreTag={tags}&onlyFavorites={true/false}&bookmark={ids}`
- **Descrição:** Lista inventário do usuário com filtros
- **cURL:**
```bash
curl -X GET "http://localhost:8765/ws/inventory?search=java&onlyFavorites=true" \
  -H "Authorization: Bearer {JWT_TOKEN}"
```

### 4. Buscar Item do Inventário
- **Método:** GET
- **URL:** `/ws/inventory/{productId}`
- **Descrição:** Busca item específico no inventário
- **cURL:**
```bash
curl -X GET http://localhost:8765/ws/inventory/1 \
  -H "Authorization: Bearer {JWT_TOKEN}"
```

### 5. Marcar/Desmarcar Favorito
- **Método:** PUT
- **URL:** `/ws/inventory/favorite/{productId}`
- **Descrição:** Alterna status de favorito do item
- **cURL:**
```bash
curl -X PUT http://localhost:8765/ws/inventory/favorite/1 \
  -H "Authorization: Bearer {JWT_TOKEN}"
```

### 6. Adicionar Bookmark
- **Método:** PUT
- **URL:** `/ws/inventory/bookmarks/add/{bookmarkId}`
- **Descrição:** Adiciona bookmark aos itens especificados
- **cURL:**
```bash
curl -X PUT http://localhost:8765/ws/inventory/bookmarks/add/1 \
  -H "Authorization: Bearer {JWT_TOKEN}" \
  -H "Content-Type: application/json" \
  -d '{
    "items": [
      {"productId": 1}
    ]
  }'
```

### 7. Remover Bookmark
- **Método:** PUT
- **URL:** `/ws/inventory/bookmarks/remove/{bookmarkId}`
- **Descrição:** Remove bookmark dos itens especificados
- **cURL:**
```bash
curl -X PUT http://localhost:8765/ws/inventory/bookmarks/remove/1 \
  -H "Authorization: Bearer {JWT_TOKEN}" \
  -H "Content-Type: application/json" \
  -d '{
    "items": [
      {"productId": 1}
    ]
  }'
```

## Cart Service (Requer Autenticação)

### 1. Visualizar Carrinho
- **Método:** GET
- **URL:** `/ws/cart/{targetCurrency}`
- **Descrição:** Lista itens do carrinho com conversão de moeda e valor total
- **cURL:**
```bash
curl -X GET "http://localhost:8765/ws/cart/USD?page=0&size=15" \
  -H "Authorization: Bearer {JWT_TOKEN}"
```

### 2. Adicionar ao Carrinho
- **Método:** POST
- **URL:** `/ws/cart`
- **Descrição:** Adiciona produtos ao carrinho do usuário
- **cURL:**
```bash
curl -X POST http://localhost:8765/ws/cart \
  -H "Authorization: Bearer {JWT_TOKEN}" \
  -H "Content-Type: application/json" \
  -d '{
    "items": [
      {"productId": 1},
      {"productId": 2}
    ]
  }'
```

### 3. Processar Compra
- **Método:** DELETE
- **URL:** `/ws/cart`
- **Descrição:** Remove itens selecionados do carrinho (simula compra)
- **cURL:**
```bash
curl -X DELETE http://localhost:8765/ws/cart \
  -H "Authorization: Bearer {JWT_TOKEN}"
```

### 4. Selecionar/Deselecionar Item
- **Método:** PUT
- **URL:** `/ws/cart/select/{productId}/{currency}`
- **Descrição:** Alterna seleção de item no carrinho
- **cURL:**
```bash
curl -X PUT http://localhost:8765/ws/cart/select/1/USD \
  -H "Authorization: Bearer {JWT_TOKEN}"
```

## Bookmarks Service (Requer Autenticação)

### 1. Listar Bookmarks
- **Método:** GET
- **URL:** `/ws/inventory/bookmarks`
- **Descrição:** Lista todos os bookmarks do usuário
- **cURL:**
```bash
curl -X GET http://localhost:8765/ws/inventory/bookmarks \
  -H "Authorization: Bearer {JWT_TOKEN}"
```

### 2. Criar Bookmark
- **Método:** POST
- **URL:** `/ws/inventory/bookmarks`
- **Descrição:** Cria novo bookmark
- **cURL:**
```bash
curl -X POST http://localhost:8765/ws/inventory/bookmarks \
  -H "Authorization: Bearer {JWT_TOKEN}" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Livros Técnicos",
    "description": "Coleção de livros de programação",
    "hexColor": "#FF5733"
  }'
```

### 3. Atualizar Bookmark
- **Método:** PUT
- **URL:** `/ws/inventory/bookmarks/{bookmarkId}`
- **Descrição:** Atualiza bookmark existente
- **cURL:**
```bash
curl -X PUT http://localhost:8765/ws/inventory/bookmarks/1 \
  -H "Authorization: Bearer {JWT_TOKEN}" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Livros de Java",
    "description": "Livros específicos sobre Java",
    "hexColor": "#33A1FF"
  }'
```

### 4. Deletar Bookmark
- **Método:** DELETE
- **URL:** `/ws/inventory/bookmarks/{bookmarkId}`
- **Descrição:** Remove bookmark e suas associações
- **cURL:**
```bash
curl -X DELETE http://localhost:8765/ws/inventory/bookmarks/1 \
  -H "Authorization: Bearer {JWT_TOKEN}"
```

## Order Service (Requer Autenticação)

### 1. Criar Pedido
- **Método:** POST
- **URL:** `/ws/orders`
- **Descrição:** Cria novo pedido com itens especificados
- **cURL:**
```bash
curl -X POST http://localhost:8765/ws/orders \
  -H "Authorization: Bearer {JWT_TOKEN}" \
  -H "Content-Type: application/json" \
  -d '{
    "items": [
      {"productId": 1},
      {"productId": 2}
    ]
  }'
```

### 2. Listar Pedidos
- **Método:** GET
- **URL:** `/ws/orders/{targetCurrency}?page={page}&size={size}`
- **Descrição:** Lista pedidos do usuário com conversão de moeda
- **cURL:**
```bash
curl -X GET "http://localhost:8765/ws/orders/USD?page=0&size=5" \
  -H "Authorization: Bearer {JWT_TOKEN}"
```

---


### Review Service (Porta 8500)

### 1. Listar Avaliações
- **Método HTTP:** GET
- **URL:** `/reviews/{productId}`
- **Descrição:** Lista todas as avaliações de um produto com média de notas
- **Autenticação:** Não requerida

**cURL:**
```bash
curl --location 'http://localhost:8765/reviews/1?page=0&size=10'
```

### 2. Obter Avaliação do Usuário
- **Método HTTP:** GET
- **URL:** `/ws/reviews/by-user/{productId}`
- **Descrição:** Obtém a avaliação do usuário autenticado para um produto específico
- **Autenticação:** Requerida (Bearer Token)

**cURL:**
```bash
curl --location 'http://localhost:8765/ws/reviews/by-user/1' \
  --header "Authorization: Bearer {JWT_TOKEN}"
```
### 3. Criar Avaliação
- **Método HTTP:** POST
- **URL:** `/ws/reviews/{productId}`
- **Descrição:** Cria uma nova avaliação para um produto
- **Autenticação:** Requerida (Bearer Token)

**cURL:**
```bash
curl --location 'http://localhost:8765/ws/reviews/1' \
--header 'Content-Type: application/json' \
--header 'Authorization:  Bearer {JWT_TOKEN}' \
--data '{
    "grade": 5,
    "title": "Excelente livro",
    "comment": "Uma obra-prima da literatura"
}'
```

### 4. Atualizar Avaliação
- **Método HTTP:** PUT
- **URL:** `/ws/reviews/{productId}`
- **Descrição:** Atualiza uma avaliação existente do usuário autenticado
- **Autenticação:** Requerida (Bearer Token)

**cURL:**
```bash
curl --location --request PUT 'http://localhost:8765/ws/reviews/1' \
--header 'Content-Type: application/json' \
--header 'Authorization:  Bearer {JWT_TOKEN}' \
--data '{
    "grade": 4,
    "title": "Bom livro",
    "comment": "Uma boa obra da literatura"
}'
```

### 5. Deletar Avaliação
- **Método HTTP:** DELETE
- **URL:** `/ws/reviews/{productId}`
- **Descrição:** Remove a avaliação do usuário autenticado para um produto
- **Autenticação:** Requerida (Bearer Token)

**cURL:**
```bash
curl --location --request DELETE 'http://localhost:8765/ws/reviews/1' \
--header 'Authorization: Bearer {JWT_TOKEN}'
```