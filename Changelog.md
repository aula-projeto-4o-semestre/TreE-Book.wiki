# Changelog do projeto:
- Aqui fica o registro de todas as alterações feitas no software por versão, com descrições das funcionalidades adicionadas, removidas ou modificadas.

## Versões
- Versão 4.0.0 = Nov/2025
- Versão 3.0.0 = Nov/2025
- Versão 2.0.0 = Nov/2025
- Versão 1.0.0 = Set/2025

# Versão 4.0.0 - Back-End

- Cart-Service adicionado
- Implementado get no currency-service ('/ws/currency/prefered-currency') que retorna currency do usuário, podendo ser alterado em auth-service ('auth/prefered-currency/{userId}/{currency}

# Versão 3.0.0 - Back-End
## Inventory-Service e Bookmarks

- Inventory-Service desenvolvido e totalmente integrado ao sistema de Bookmarks.

- Implementada remoção automática (pendente) dos IDs de bookmark da tabela tb_inventory ao apagar um bookmark.

- Inventory-Service agora consulta o Product-Service para filtrar dados de livros.

- Inclusão de novas funcionalidades internas no Inventory-Service.

## Sistema de Bookmarks

- Criado o sistema completo de Bookmarks.

- Pendências: aplicar assign e filtros específicos.

## Product-Service

- Adicionado check de usuário para operações CRUD (ws/products).

- Alinhado aos mesmos parâmetros de busca do Inventory-Service (search, lang, genreTag múltiplo).

- Atualizado para tratar livros e integrar com repositórios GitHub (links de download e imagens).

- Novo módulo de Genre-Tags adicionado aos produtos.

## Dados e Conteúdo

- Inclusão de 50 livros no banco de dados.

## Observabilidade

- Logs de monitoramento adicionados para execução via Docker.

# Versão 2.0.0 - Back-End
## Integração e Estrutura

- Inventory-Service iniciado e integrado ao ecossistema.

- Order-Service agora persiste histórico de transações no banco.

- Criadas novas rotas públicas no Product-Service.

- Gateway configurado para rotear /ws/**.

- Estrutura refinada nos serviços existentes.

## Comunicação Externa

- Product-Service passou a consumir dados do GitHub para links de download e imagens (primeira versão da integração).

- Currency-Service conectado à API do Banco Central do Brasil com cache, circuit breaker e OpenFeign.

## Desempenho e Resiliência

- Implementado cache para HolidayResponse.

- Implementado CircuitBreaker no currency-service.

## Feriados Nacionais

- Adicionado NationalHolidayClient para consultar feriados do Brasil.

- Garantido ajuste para cálculos de último dia útil no CurrencyController.

## Arquitetura Distribuída

- Gateway-Service ajustado para integrar multiple services.

- Auth-Service implementado e conectado ao fluxo de rotas.

# Evoluções Gerais

- Ajustes múltiplos nos microservices para estabilização do ambiente.

- Atualizações diversas na org. de arquivos e .gitignore.

# Versão 1.0 - Back-End
## Novos Microservices

- Criação do Product-Service inicial.

- Criação do Currency-Service.

- Criação do Discovery-Service (Eureka).

## Integração e Estrutura Inicial

- Configuração inicial do Product-Service com banco de dados populado.

- Currency-Service configurado para rodar em múltiplas portas (8100, 8101, 8102).

- Ajustes iniciais de DTOs e Controllers.

- Implementação básica de comunicação entre serviços.

## Funcionalidades Iniciais

- Comunicação entre Product-Service e Currency-Service.

- Métodos iniciais GET e POST implementados no GreetingService.

- Setup básico de microservices e preparação do ambiente.

## Início do Projeto

- Projeto Maven inicializado.

- Commit inicial com primeiras estruturas de Controllers e repositórios.