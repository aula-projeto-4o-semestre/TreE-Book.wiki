TreE-Book é baseada em Microservices, garantindo escalabilidade, desacoplamento e facilidade de manutenção. A comunicação entre os serviços é majoritariamente síncrona via REST (OpenFeign), centralizada por um API Gateway.

## Padrões Implementados

1. **API Gateway Pattern** - Ponto único de entrada
2. **Service Discovery** - Registro automático de serviços
3. **Circuit Breaker** - Resiliência em comunicação entre serviços
4. **Distributed Tracing** - Rastreamento de requisições
5. **Centralized Configuration** - Configuração externa
6. **Database per Service** - Isolamento de dados
7. **JWT Authentication** - Autenticação stateless
8. **CQRS** - Separação de comandos e consultas
9. **Cache-Aside** - Cache para otimização de performance
10. **Observability** - Métricas, logs e traces centralizados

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

### 10. Review Service
- **Função:** Serviço de avaliação
- **Banco:** db_review (PostgreSQL)
- **Integrações:** Review Service

### 11. Greeting Service
- **Função:** Serviço de exemplo/demonstração
- **Tecnologia:** Spring Cloud Config Client


## Backend:
- **Java 21** - Linguagem de programação
- **Spring Boot 3.4.3/3.5.x** - Framework principal
- **Spring Cloud 2024.0.0/2025.0.0** - Ferramentas para microserviços
- **Maven** - Gerenciamento de dependências

### Banco de Dados
- **PostgreSQL 16** - Banco de dados relacional
- **Spring Data JPA** - Abstração de persistência
- **Flyway** - Migração e versionamento de banco

### Segurança
- **Spring Security** - Framework de segurança
- **JWT (JSON Web Token)** - Autenticação stateless
- **BCrypt** - Criptografia de senhas

### Comunicação entre Serviços
- **OpenFeign** - Cliente HTTP declarativo
- **Netflix Eureka** - Service Discovery
- **Spring Cloud Gateway** - API Gateway

### Resiliência e Performance
- **Resilience4j** - Circuit Breaker
- **Caffeine Cache** - Cache em memória
- **Spring Cache** - Abstração de cache

### Observabilidade e Monitoramento
- **Micrometer** - Métricas de aplicação
- **Prometheus** - Coleta de métricas
- **Zipkin** - Distributed tracing
- **Grafana** - Visualização de métricas
- **Loki + Promtail** - Agregação de logs

## Frontend:
- Framework: React Native (Expo)

- Linguagem: JavaScript/TypeScript

## Ferramentas de Desenvolvimento:
- IDE: Eclipse / VS Code

- Build: Maven

- Testes de API: Postman

- Versionamento: Git / GitHub
