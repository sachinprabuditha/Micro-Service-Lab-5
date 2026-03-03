# Microservices Lab - SE4010

A complete microservices system built with Spring Boot, Docker, and API Gateway.

## Architecture

```
Client (Postman / Browser)
        ↓
API Gateway :8080
  /items/**    → Item Service    :8081
  /orders/**   → Order Service   :8082
  /payments/** → Payment Service :8083
```

## Tech Stack

| Service         | Framework       | Port |
|----------------|-----------------|------|
| Item Service   | Spring Boot     | 8081 |
| Order Service  | Spring Boot     | 8082 |
| Payment Service| Spring Boot     | 8083 |
| API Gateway    | Spring Cloud GW | 8080 |

## Quick Start

```bash
# Clone and navigate to project root
git clone https://github.com/sachinprabuditha/Micro-Service-Lab-5.git
cd microservices-lab

# Build and start all services
docker-compose up --build

# Or run in background
docker-compose up --build -d
```

## API Endpoints (via Gateway on port 8080)

### Items
- `GET  http://localhost:8080/items`        - List all items
- `POST http://localhost:8080/items`        - Create item `{"name":"Headphones"}`
- `GET  http://localhost:8080/items/{id}`   - Get item by ID

### Orders
- `GET  http://localhost:8080/orders`       - List all orders
- `POST http://localhost:8080/orders`       - Place order `{"item":"Laptop","quantity":2,"customerId":"C001"}`
- `GET  http://localhost:8080/orders/{id}`  - Get order by ID

### Payments
- `GET  http://localhost:8080/payments`              - List all payments
- `POST http://localhost:8080/payments/process`      - Process payment `{"orderId":1,"amount":1299.99,"method":"CARD"}`
- `GET  http://localhost:8080/payments/{id}`         - Get payment by ID

## Useful Commands

```bash
docker-compose logs item-service    # View logs
docker ps                           # List running containers
docker-compose down                 # Stop all containers
```
