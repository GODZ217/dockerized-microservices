# Dockerized Microservices

Microservices architecture with Docker Compose and Kubernetes featuring service mesh, API gateway, distributed tracing, and circuit breakers.

## Architecture

```
┌──────────────────────────────────────────────────────────┐
│                  Microservices Platform                   │
├──────────────────────────────────────────────────────────┤
│                                                            │
│  ┌─────────┐   ┌─────────┐   ┌─────────┐   ┌─────────┐  │
│  │  Client  │   │  API    │   │  Web    │   │ Mobile  │  │
│  │  Browser │   │  Client │   │  App    │   │  App    │  │
│  └────┬────┘   └────┬────┘   └────┬────┘   └────┬────┘  │
│       └──────────────┼────────────┼──────────────┘       │
│                      ▼            ▼                       │
│  ┌──────────────────────────────────────────────────┐   │
│  │            API Gateway (Kong/NGINX)              │   │
│  │     Authentication · Rate Limiting · Routing     │   │
│  └────────────────────┬─────────────────────────────┘   │
│                       │                                   │
│  ┌────────────────────┼─────────────────────────────┐   │
│  │                    ▼                              │   │
│  │  ┌──────────────────────────────────────────┐    │   │
│  │  │         Service Mesh (Istio)             │    │   │
│  │  │   mTLS · Traffic Management · Observability│    │   │
│  │  └──────────────────────────────────────────┘    │   │
│  │                                                    │   │
│  │  ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌────────┐ │   │
│  │  │ Auth    │ │  User   │ │ Product │ │ Order  │ │   │
│  │  │ Service │ │ Service │ │ Service │ │ Service│ │   │
│  │  └─────────┘ └─────────┘ └─────────┘ └────────┘ │   │
│  │                                                    │   │
│  │  ┌─────────┐ ┌─────────┐ ┌────────────────────┐ │   │
│  │  │Payment  │ │Notific. │ │    Message Queue   │ │   │
│  │  │Service  │ │Service  │ │    (RabbitMQ/Kafka) │ │   │
│  │  └─────────┘ └─────────┘ └────────────────────┘ │   │
│  └──────────────────────────────────────────────────┘   │
│                                                            │
│  ┌──────────────────────────────────────────────────┐   │
│  │              Data Layer                           │   │
│  │  ┌─────────┐  ┌─────────┐  ┌─────────────────┐  │   │
│  │  │Postgres │  │  Redis  │  │   Elasticsearch │  │   │
│  │  │ Primary │  │  Cache  │  │   Search/Logs   │  │   │
│  │  └─────────┘  └─────────┘  └─────────────────┘  │   │
│  └──────────────────────────────────────────────────┘   │
└──────────────────────────────────────────────────────────┘
```

## Features

- **API Gateway**: Kong/NGINX for routing, auth, rate limiting
- **Service Mesh**: Istio for mTLS, traffic management, observability
- **Distributed Tracing**: Jaeger for request tracing
- **Circuit Breaker**: Resilience4j/Hystrix for fault tolerance
- **Container Orchestration**: Docker Compose (dev) + Kubernetes (prod)
- **12-Factor App**: Following cloud-native best practices
- **Health Checks**: Liveness, readiness, and startup probes

## Prerequisites

- Docker and Docker Compose
- Kubernetes cluster (for production deployment)
- Istio service mesh (optional)

## Quick Start with Docker Compose

```bash
# Clone and start all services
git clone https://github.com/GODZ217/dockerized-microservices.git
cd dockerized-microservices

# Start all services
docker-compose up -d

# Check services
docker-compose ps

# View logs
docker-compose logs -f api-gateway
```

## Service Definitions

### API Gateway (docker-compose.yml)

```yaml
version: '3.8'

services:
  api-gateway:
    image: nginx:alpine
    ports:
      - "80:80"
    volumes:
      - ./nginx/nginx.conf:/etc/nginx/nginx.conf
    depends_on:
      - user-service
      - product-service
      - order-service

  user-service:
    build: ./services/user
    ports:
      - "8081:8081"
    environment:
      DB_HOST: postgres
      REDIS_HOST: redis
    depends_on:
      postgres:
        condition: service_healthy
      redis:
        condition: service_started

  product-service:
    build: ./services/product
    ports:
      - "8082:8082"
    environment:
      DB_HOST: postgres
      REDIS_HOST: redis
    depends_on:
      postgres:
        condition: service_healthy

  order-service:
    build: ./services/order
    ports:
      - "8083:8083"
    environment:
      DB_HOST: postgres
      RABBITMQ_HOST: rabbitmq
    depends_on:
      rabbitmq:
        condition: service_healthy

  postgres:
    image: postgres:15-alpine
    environment:
      POSTGRES_DB: microservices
      POSTGRES_USER: app
      POSTGRES_PASSWORD: secret
    volumes:
      - postgres_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready"]
      interval: 5s

  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"

  rabbitmq:
    image: rabbitmq:3-management
    ports:
      - "5672:5672"
      - "15672:15672"
    healthcheck:
      test: ["CMD", "rabbitmq-diagnostics", "ping"]

volumes:
  postgres_data:
```

## Kubernetes Deployment

### Service Deployment Pattern

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: user-service
  labels:
    app: user-service
spec:
  replicas: 3
  selector:
    matchLabels:
      app: user-service
  template:
    metadata:
      labels:
        app: user-service
    spec:
      containers:
      - name: user-service
        image: registry.example.com/user-service:latest
        ports:
        - containerPort: 8081
        env:
        - name: DB_HOST
          value: postgres-service
        - name: REDIS_HOST
          value: redis-service
        resources:
          requests:
            memory: "256Mi"
            cpu: "250m"
          limits:
            memory: "512Mi"
            cpu: "500m"
        livenessProbe:
          httpGet:
            path: /health
            port: 8081
          initialDelaySeconds: 30
        readinessProbe:
          httpGet:
            path: /ready
            port: 8081
          initialDelaySeconds: 5
---
apiVersion: v1
kind: Service
metadata:
  name: user-service
spec:
  selector:
    app: user-service
  ports:
  - port: 8081
    targetPort: 8081
```

## Monitoring

```bash
# Prometheus metrics endpoint
curl http://localhost:8081/metrics

# Jaeger tracing UI
open http://localhost:16686

# Grafana dashboards
open http://localhost:3000
```

## Best Practices

- Each service has its own database (database-per-service)
- Use asynchronous communication via message queue
- Implement idempotency for fault tolerance
- Use API versioning (v1, v2)
- Implement distributed tracing for debugging
- Use health checks for all services
- Implement graceful shutdown

## Security Considerations

- Service-to-service mTLS with Istio
- API authentication with JWT/OAuth2
- Secrets management with HashiCorp Vault
- Network policies for pod isolation
- Regular image vulnerability scanning
- Rate limiting at API gateway level
- Input validation and sanitization
