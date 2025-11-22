TreE-Book é baseada em Microservices, garantindo escalabilidade, desacoplamento e facilidade de manutenção. A comunicação entre os serviços é majoritariamente síncrona via REST (OpenFeign), centralizada por um API Gateway.

## Componentes do Sistema
O backend é composto pelos seguintes serviços independentes:

### 1. Discovery Service (Eureka Server)
- **Porta:** 8761
- **Função:** Service Registry para descoberta de serviços
- **Tecnologia:** Netflix Eureka Server

### 2. Config Service
- **Função:** Configuração centralizada
- **Tecnologia:** Spring Cloud Config Server

### 3. Gateway Service
- **Porta:** 8765
- **Função:** API Gateway com autenticação JWT
- **Tecnologia:** Spring Cloud Gateway WebFlux

### 4. Auth Service
- **Porta:** 8900
- **Função:** Autenticação e autorização
- **Banco:** db_user (PostgreSQL)
- **Tecnologia:** Spring Security + JWT

### 5. Product Service
- **Função:** Gerenciamento de produtos
- **Banco:** db_product (PostgreSQL)
- **Integrações:** Currency Service

### 6. Currency Service
- **Função:** Conversão de moedas
- **Banco:** db_currency (PostgreSQL)
- **APIs Externas:** Banco Central do Brasil, National Holiday API

### 7. Cart Service
- **Função:** Gerenciamento de carrinho de compras
- **Banco:** db_cart (PostgreSQL)
- **Integrações:** Product Service
- **Tecnologia:** Spring Boot 4.0.0, Caffeine Cache

### 8. Inventory Service
- **Função:** Gerenciamento de inventário pessoal
- **Banco:** db_inventory (PostgreSQL)
- **Integrações:** Product Service

### 9. Order Service
- **Função:** Gerenciamento de pedidos
- **Banco:** db_order (PostgreSQL)
- **Integrações:** Product Service, Currency Service

### 10. Greeting Service
- **Função:** Serviço de exemplo/demonstração
- **Tecnologia:** Spring Cloud Config Client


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
