# Bazaar: E-Commerce Microservices Platform

Bazaar is an e-commerce platform with five Spring Boot business services, an API gateway, and a discovery server. Services communicate through REST APIs and Kafka events.

**Live demo:** https://bazaar-3ih2.onrender.com

> The first request may take a while if the services are idle.

## Features

- Single entry point through an API gateway, with service discovery
- Email OTP verification and JWT authentication using Spring Security
- MongoDB product catalog with Redis caching
- Razorpay payment integration
- Kafka-driven order events that trigger HTML confirmation emails
- Swagger/OpenAPI documentation
- Dockerized services deployed on Render

## Architecture

```mermaid
flowchart LR
    UI[React Frontend] --> GW[API Gateway]
    GW --> US[User Service]
    GW --> PS[Product Service]
    GW --> OS[Order Service]
    GW --> PAY[Payment Service]
    GW -.-> DS[Discovery Server]
    PS --> MDB[(MongoDB)]
    PS --> RD[(Redis)]
    PAY --> RZ[Razorpay]
    OS -->|Order events| K{{Kafka}}
    K --> ES[Email Service]
```

## Repositories

| Component | Responsibility | Repository |
|---|---|---|
| API Gateway | Routes client requests | [api-gateway](https://github.com/vitthalkhemnar/api-gateway) |
| Discovery Server | Service registration and discovery | [discovery-server](https://github.com/vitthalkhemnar/discovery-server) |
| User Service | Email OTP and JWT authentication | [user-service](https://github.com/vitthalkhemnar/user-service) |
| Product Service | Product catalog and caching | [product-service](https://github.com/vitthalkhemnar/product-service) |
| Order Service | Order management and events | [booking-service](https://github.com/vitthalkhemnar/booking-service) |
| Payment Service | Razorpay payments | [payment-service](https://github.com/vitthalkhemnar/payment-service) |
| Email Service | Order confirmation emails | [email-service](https://github.com/vitthalkhemnar/email-service) |
| Frontend | React user interface | [ecom-frontend](https://github.com/vitthalkhemnar/ecom-frontend) |

## Tech Stack

- **Backend:** Java, Spring Boot, Spring Security
- **Messaging:** Apache Kafka
- **Data and caching:** MongoDB, Redis
- **Frontend:** React, TypeScript
- **Integrations:** Razorpay, Thymeleaf emails
- **Tools:** Docker, Maven, Swagger/OpenAPI, Render

## Running Locally

1. Clone the repositories above.
2. Start Kafka, MongoDB, and Redis.
3. Set the environment variables listed in each service's configuration.
4. Start the discovery server, then the business services, then the API gateway, using `./mvnw spring-boot:run` in each.
5. In `ecom-frontend`, run `npm install`, then `[npm run dev or npm start]`.

## Author

**Vitthal Khemnar**, Java Backend Developer
[Portfolio](https://vitthal-dev.web.app/) | [LinkedIn](https://linkedin.com/in/vitthalkhemnar) | [GitHub](https://github.com/vitthalkhemnar)
