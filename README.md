# QuickBite (backend)

> Food-delivery platform (Zomato / Swiggy style) designed as Spring Boot microservices.

## Status: scaffold stage. Not functional yet.

This repository currently contains the **project skeleton only**. There is no business logic, no database schema and no working endpoint yet. It is published to show the intended architecture, not a finished system.

### What exists today

- A Maven multi-module build on Spring Boot 3.3 with these modules: `common-lib`, `api-gateway`, `auth-service`, `restaurant-service`, `order-service`, `payment-service`, `notification-service`, `delivery-service`.
- An empty Spring Boot application class and a context-load test in each service.
- Declared dependencies for the next steps: Spring Cloud Gateway (`api-gateway`), JJWT (`auth-service`, `api-gateway`), Spring Kafka (`order-service`).

### What does not exist yet

Controllers, entities, repositories, service logic, inter-service communication, Kafka usage, Docker setup and tests beyond context loading.

## Planned architecture

| Module | Intended responsibility |
| :--- | :--- |
| `api-gateway` | Single entry point, routing, JWT validation |
| `auth-service` | Registration, login, token issuing |
| `restaurant-service` | Restaurants and menus |
| `order-service` | Order placement and lifecycle |
| `payment-service` | Payment handling |
| `notification-service` | Order status notifications |
| `delivery-service` | Delivery assignment and tracking |
| `common-lib` | Shared DTOs and utilities |


## Roadmap

1. `auth-service`: register / login with JWT and a database
2. `restaurant-service`: menu CRUD
3. `order-service`: place and track orders
4. Gateway routing, then event-driven communication


## Build

```bash
./mvnw clean verify   # run from a module directory, e.g. auth-service/
```

## Author

**Sandeep Meena** · [GitHub](https://github.com/Sandeep-meena57) · [LinkedIn](https://www.linkedin.com/in/sandeep-meena57)
