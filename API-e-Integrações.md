Aqui temos a documentação de endpoints disponíveis na arquitetura de microservices

⚠️Suas requisições devem ser feitas através do API Gateway (Porta 8765)

## Autenticação
- A API utiliza JWT (JSON Web Token) para proteger rotas sensíveis (iniciadas por /ws/). Para acessar essas rotas, é necessário enviar o cabeçalho Authorization com o prefixo Bearer.

## Formato do Header:
- HTTP

- Authorization: Bearer <token>

## Lista de Endpoints e Exemplos
- Abaixo estão os principais fluxos de uso da aplicação.

## 1. Autenticação e Cadastro (auth-service)
### Cadastrar Usuário
URL: POST /auth/signup

Descrição: Cria um novo usuário (Cliente padrão).

cURL:

curl -X POST http://localhost:8765/auth/signup
-H "Content-Type: application/json"
-d '{ "name": "Fulano", "email": "[fulano@email.com](mailto:fulano@email.com)", "password": "SenhaForte123@" }'

## Login (Obter Token)
URL: POST /auth/signin

Descrição: Autentica o usuário e retorna o Token JWT necessário para as outras requisições.

cURL:

curl -X POST http://localhost:8765/auth/signin
-H "Content-Type: application/json"
-d '{ "email": "[fulano@email.com](mailto:fulano@email.com)", "password": "SenhaForte123@" }'


## 2. Produtos (product-service)
## Listar Planos (Público)
URL: GET /products/{coin}

## Autenticação: Não necessária.

Descrição: Retorna todos os produtos. O parâmetro {coin} (ex: USD, BRL) converte o preço automaticamente usando a API do Banco Central.

cURL:

### Exemplo listando produtos com preços convertidos para REAIS
curl -X GET http://localhost:8765/products/BRL
