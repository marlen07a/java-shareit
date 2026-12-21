# ShareIt

A backend for a sharing service: people list things they are ready to lend (a drill, a tent, a camera), others book them for dates, and users can post requests for items nobody has listed yet. Built with **Java 21 and Spring Boot 3**, split into a **gateway** and a **server**, with **PostgreSQL** and **Docker Compose**.

Project from the Yandex Practicum Java Developer program.

## Architecture

```
client ──▶ gateway :8080 ──(RestTemplate)──▶ server :9090 ──▶ PostgreSQL
           validates input                    business logic
```

| Module | What it does |
| --- | --- |
| `gateway` | Public entry point. Validates every request (Bean Validation) and rejects bad input before it reaches the server, then forwards valid requests over HTTP |
| `server` | Business logic and data access with Spring Data JPA |

The current user is passed in the `X-Sharer-User-Id` header.

## Features

- **Users:** create, update, delete; e-mail must be unique.
- **Items:** owners add and edit their items; anyone can search available items by text. The owner sees the last and next booking of each item.
- **Bookings:** a user books an item for a date range; the owner approves or rejects it.
  - Status lifecycle: `WAITING → APPROVED / REJECTED`.
  - Checks: valid date range, item must be available, the owner cannot book their own item, only the owner can approve.
  - Filter bookings by state: `ALL`, `CURRENT`, `PAST`, `FUTURE`, `WAITING`, `REJECTED`, for both the booker and the owner, with pagination.
- **Comments:** a user can review an item only after their booking of it has ended.
- **Item requests:** users post a request for something they need; other users can answer by adding an item linked to the request. Requests are listed with pagination.
- Central error handling with clear messages and status codes (400, 404, 409, 500).

## Tech stack

Java 21 · Spring Boot 3.3 · Spring Data JPA / Hibernate · PostgreSQL 16 · RestTemplate · Bean Validation · Maven (multi-module) · Docker Compose · Lombok · JUnit 5 · Mockito · MockMvc · Postman

## Run it

Requirements: JDK 21, Maven, Docker with Docker Compose.

```bash
git clone https://github.com/marlen07a/java-shareit.git
cd java-shareit
mvn clean package -DskipTests   # the Dockerfiles copy the built JARs
docker compose up --build
```

The API is available through the gateway at http://localhost:8080.

Example:

```bash
# Create a user
curl -X POST localhost:8080/users -H 'Content-Type: application/json' \
  -d '{"name":"Marlen","email":"marlen@example.com"}'

# Add an item as user 1
curl -X POST localhost:8080/items -H 'X-Sharer-User-Id: 1' -H 'Content-Type: application/json' \
  -d '{"name":"Drill","description":"Cordless drill","available":true}'

# Owner approves booking 1
curl -X PATCH 'localhost:8080/bookings/1?approved=true' -H 'X-Sharer-User-Id: 1'
```

## Tests

```bash
mvn test
```

- **Controller tests** with MockMvc for users, items, bookings and requests.
- **Integration tests** of the service layer with the full Spring context and an in-memory H2 database (`@SpringBootTest`).
- **JSON tests** (`@JsonTest`) for DTO serialization, including date formats.
- Postman collection: [`postman/sprint.json`](postman/sprint.json).

## Database

Tables: `users`, `items`, `bookings`, `comments`, `requests`, with foreign keys and indexes on the most-used lookups (item owner, booker, booking status). See [`schema.sql`](server/src/main/resources/schema.sql).
