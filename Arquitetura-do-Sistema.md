TreE-Book é baseada em Microservices, garantindo escalabilidade, desacoplamento e facilidade de manutenção. A comunicação entre os serviços é majoritariamente síncrona via REST (OpenFeign), centralizada por um API Gateway.

## Componentes do Sistema
O backend é composto pelos seguintes serviços independentes:

## 1. API Gateway (gateway-service)
Função: Atua como a única porta de entrada para o sistema.

Roteamento inteligente de requisições para os microserviços corretos.

Segurança: Filtro global (AuthFilter) que intercepta requisições, valida o Token JWT e injeta o contexto do usuário (ID, Email) nos headers antes de encaminhar para os serviços internos.

## 2. Service Discovery (discovery-service)
Tecnologia: Netflix Eureka Server.

Função: Mantém um registro dinâmico de todas as instâncias de microserviços ativas, permitindo que o Gateway e outros serviços encontrem uns aos outros sem hardcode de URLs.

## 3. Config Service (config-service)
Função: Centraliza as configurações (application.properties) de todos os microserviços, permitindo alterações de configuração sem necessidade de recompilar o código.

## 4. Auth Service (auth-service)
Função: Gerenciamento de identidade e acesso.

Cadastro e Login de usuários (Clientes e Admins).

Geração e assinatura de tokens JWT.

Gestão de perfil e preferências do usuário (ex: moeda)

## 5. Product Service (product-service)
Função: Catálogo de produtos de livros(pdf).

CRUD ("Produtos")

Integração com o currency-service para exibir preços convertidos conforme a preferência do usuário.

## 6. Order Service (order-service)
Função: Cliente faz um pedido.

## 7. Currency Service (currency-service)
Função: Utilitário de conversão monetária.

Consumo da API externa do Banco Central do Brasil (BCB) para obter cotações em tempo real.

Implementação de Cache e Fallback (Resilience4j) para garantir alta disponibilidade mesmo se a API externa falhar.

## Backend:
- Linguagem: Java 21 ou 17

- Framework Principal: Spring Boot 3.x

- Arquitetura de Nuvem: Spring Cloud (Gateway, Netflix Eureka, Config, OpenFeign)

- Segurança: Spring Security, JWT (JSON Web Token)

- Resiliência: Resilience4j (Circuit Breaker)

- Cache: Caffeine Cache

## Banco de Dados:
- SGBD: PostgreSQL

- Versionamento de Banco: Flyway Migration

- ORM: Hibernate / Spring Data JPA

## Frontend:
- Framework: React Native (Expo)

- Linguagem: JavaScript/TypeScript

## Ferramentas de Desenvolvimento:
- IDE: Eclipse / VS Code

- Build: Maven

- Testes de API: Postman

- Versionamento: Git / GitHub
