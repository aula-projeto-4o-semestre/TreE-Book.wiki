
### Pré-requisitos
- Docker e Docker Compose
- Java 21 (para desenvolvimento local)
- Maven (para build local)

### Execução com Docker
```bash
# Clonar o repositório
git clone https://github.com/Pedro-Tronco/microservices-java.git
cd microservices-java

# Executar todos os serviços
docker-compose up -d

# Verificar logs
docker-compose logs -f [service-name]
```

### URLs de Acesso
- **API Gateway:** http://localhost:8765
- **Eureka Dashboard:** http://localhost:8761
- **Prometheus:** http://localhost:9090
- **Grafana:** http://localhost:3000 (admin/admin)
- **Zipkin:** http://localhost:9411

### Monitoramento
- **Métricas:** Disponíveis em `/actuator/prometheus` em cada serviço
- **Health Check:** `/actuator/health` em cada serviço
- **Tracing:** Integrado com Zipkin para rastreamento distribuído