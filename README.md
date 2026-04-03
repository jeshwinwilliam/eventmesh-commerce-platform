# Event Mesh Commerce Platform

A unique Java microservices portfolio project built around a Kafka-driven commerce saga.

## Why this project stands out

Instead of creating generic `user-service` and `product-service` folders, this repo models a real event mesh:

- parallel inventory and fraud decisions
- a saga orchestrator that converges the workflow
- a customer timeline projection service that turns backend events into support-friendly history
- a shared event contracts module for typed Kafka messaging

## Services

| Service | Port | Responsibility |
| --- | --- | --- |
| `order-command-service` | `8081` | Receives new orders and emits `OrderCreatedEvent` |
| `inventory-service` | `8082` | Reserves stock and emits inventory status |
| `fraud-service` | `8083` | Scores orders and emits fraud decisions |
| `orchestration-service` | `8084` | Finalizes the order saga |
| `customer-timeline-service` | `8085` | Exposes order history as a query API |

## Module layout

```text
eventmesh-commerce-platform
├── platform-common
├── order-command-service
├── inventory-service
├── fraud-service
├── orchestration-service
├── customer-timeline-service
├── compose.yaml
└── docs/architecture.md
```

## Example order request

```json
{
  "customerId": "cust-1001",
  "region": "NA",
  "salesChannel": "direct-web",
  "items": [
    { "sku": "PULSE-X1", "quantity": 1, "unitPrice": 899.0 },
    { "sku": "VANTA-PACK", "quantity": 2, "unitPrice": 49.0 }
  ]
}
```

## Local run guide

1. Start Kafka locally with Docker:

```bash
docker compose up -d
```

2. Build the full monorepo:

```bash
mvn clean package
```

3. Run the services in separate terminals:

```bash
mvn -pl order-command-service spring-boot:run
mvn -pl inventory-service spring-boot:run
mvn -pl fraud-service spring-boot:run
mvn -pl orchestration-service spring-boot:run
mvn -pl customer-timeline-service spring-boot:run
```

4. Create an order:

```bash
curl -X POST http://localhost:8081/api/orders \
  -H "Content-Type: application/json" \
  -d '{
    "customerId": "cust-1001",
    "region": "NA",
    "salesChannel": "direct-web",
    "items": [
      { "sku": "PULSE-X1", "quantity": 1, "unitPrice": 899.0 },
      { "sku": "VANTA-PACK", "quantity": 1, "unitPrice": 49.0 }
    ]
  }'
```

5. Query the resulting timeline:

```bash
curl http://localhost:8085/api/timelines/orders/<order-id>
```

## Notes

- The current repo is scaffolded for Java `21+`; your machine already has Java installed.
- Maven was not available in the current environment while I created this project, so the code structure and configs are ready, but I could not run a full local build here yet.
- If you want, I can next add tests, Dockerfiles for each service, or GitHub Actions CI.
