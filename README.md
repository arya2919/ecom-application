# E-Commerce Backend Application — Java & Spring Boot

[![Java](https://img.shields.io/badge/Java-25-ED8B00?style=flat-square&logo=openjdk&logoColor=white)](https://openjdk.org/)
[![Spring Boot](https://img.shields.io/badge/Spring_Boot-4.1-6DB33F?style=flat-square&logo=springboot&logoColor=white)](https://spring.io/projects/spring-boot)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue?style=flat-square)](LICENSE)

A layered RESTful e-commerce backend built with **Java**, **Spring Boot**, **Spring Data JPA**, **Hibernate**, and **H2**, managing users, products, shopping carts, and customer orders.

> For a distributed microservices evolution of this domain (Kafka, Redis, Elasticsearch, PostgreSQL, Kubernetes, and k6 benchmarks), see [FlashCart](https://github.com/arya2919/flashcart).

---

## Features

- **User Management:** Create, list, fetch by ID, and update user accounts with embedded address details.
- **Product Catalog:** Create, list, update, delete, and keyword-search products.
- **Shopping Cart:** Add items, list cart contents, and remove items per user (`X-User-ID` header).
- **Order Placement:** Convert a user's cart into a persisted order with line items and order status tracking.
- **Layered Architecture:** Clean separation across `controller`, `service`, `repository`, `model`, and `dto` packages.

---

## Architecture

```mermaid
flowchart LR
    Client[REST Client / Postman] --> Controllers[Controllers<br/>User · Product · Cart · Order]
    Controllers --> Services[Services<br/>Business Logic & DTO Mapping]
    Services --> Repositories[Spring Data JPA Repositories]
    Repositories --> DB[(H2 In-Memory Database)]
```

---

## Project Structure

```text
src/main/java/com/app/ecom/
├── EcomApplication.java
├── User.java
├── controller/
│   ├── CartController.java
│   ├── OrderController.java
│   ├── ProductController.java
│   └── UserController.java
├── dto/
│   ├── AddressDTO.java
│   ├── CartItemRequest.java
│   ├── OrderItemDTO.java
│   ├── OrderResponse.java
│   ├── ProductRequest.java
│   ├── ProductResponse.java
│   ├── UserRequest.java
│   └── UserResponse.java
├── model/
│   ├── Address.java
│   ├── CartItem.java
│   ├── Order.java
│   ├── OrderItem.java
│   ├── OrderStatus.java
│   ├── Product.java
│   └── UserRole.java
├── repository/
│   ├── CartItemRepository.java
│   ├── OrderRepository.java
│   ├── ProductRepository.java
│   └── UserRepository.java
└── service/
    ├── CartService.java
    ├── OrderService.java
    ├── ProductService.java
    └── UserService.java
```

---

## Tech Stack

| Layer | Technology |
| :--- | :--- |
| Language | Java (`25` configured in `pom.xml`) |
| Framework | Spring Boot (`4.1.2`), Spring Web MVC |
| Persistence | Spring Data JPA, Hibernate, H2 Database |
| Utilities & Observability | Lombok, Spring Boot Actuator |
| Build Tool | Maven (`./mvnw`) |

---

## API Endpoints

### Users (`/api/users`)
| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/api/users` | List all users |
| `GET` | `/api/users/{id}` | Get user by ID |
| `POST` | `/api/users` | Create a new user |
| `PUT` | `/api/users/{id}` | Update user by ID |

### Products (`/api/products`)
| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/api/products` | List all products |
| `GET` | `/api/products/search?keyword=...` | Search products by keyword |
| `POST` | `/api/products` | Create a product |
| `PUT` | `/api/products/{id}` | Update a product |
| `DELETE` | `/api/products/{id}` | Delete a product |

### Cart (`/api/cart`)
| Method | Endpoint | Headers | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/cart` | `X-User-ID` | Retrieve user's cart items |
| `POST` | `/api/cart` | `X-User-ID` | Add item to cart |
| `DELETE` | `/api/cart/items/{productId}` | `X-User-ID` | Remove product from cart |

### Orders (`/api/orders`)
| Method | Endpoint | Headers | Description |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/orders` | `X-User-ID` | Create an order from the user's cart |

---

## Local Development Setup

### Prerequisites
- JDK 25 (per `pom.xml`; or update `<java.version>` to `21` if targeting LTS)
- Maven 3.9+ (or included `./mvnw`)

### Run Locally

```bash
./mvnw spring-boot:run
```

The API runs on `http://localhost:8080`.

### Run Tests

```bash
./mvnw test
```

---

## Known Limitations & Planned Improvements

- **Test Coverage:** Currently contains only the default context-load test (`EcomApplicationTests`); unit and MockMvc integration tests for services and controllers are planned.
- **Package Hygiene:** `User.java` currently resides in `com.app.ecom` instead of `com.app.ecom.model`.
- **Configuration:** `application.yml` indentation for `spring.datasource.url` and `management` needs alignment.
- **Validation & Security:** Add Bean Validation (`@Valid`), centralized `@RestControllerAdvice` error handling, and JWT authentication.

---

## License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.
