# Payments Service (demo)
Microservicio de pagos **simulado** con arquitectura hexagonal. Incluye
PostgreSQL, migraciones con Flyway, tests con Testcontainers y CI con GitHub
Actions.
## Stack
- Java 21, Spring Boot 3
- PostgreSQL 16, Flyway
- JUnit 5, Testcontainers
- Docker & Docker Compose
## Endpoints rápidos
- `POST /api/accounts` — crear cuenta
- `POST /api/payments` — autorizar
- `POST /api/payments/{id}/capture` — capturar
- `POST /api/payments/{id}/refund` — (TODO)
> Todas las peticiones requieren `X-API-KEY` y soportan `Idempotency-Key`.
## Correr en local
```bash
make docker-up # levanta Postgres + app
curl -H "X-API-KEY: changeme-dev-key" -H "Content-Type: application/json"
 -d '{"ownerName":"Ada","currency":"EUR","initialBalance":10000}'
 http://localhost:8080/api/accounts
