# Meridian — Backend

> Spring Boot REST API for the [Meridian Student Management Platform](https://github.com/assafadato/meridian).

**Frontend repo:** [assafadato/meridian-frontend](https://github.com/assafadato/meridian-frontend)

---

## Tech Stack

| Layer | Technology |
|---|---|
| Runtime | **Java 21** (Amazon Corretto 21 recommended) |
| Framework | Spring Boot 3.2 · Spring Security · Spring Data JPA |
| Concurrency | Project Loom virtual threads (`spring.threads.virtual.enabled=true`) |
| Database | MySQL 8 via Docker Compose |
| Authentication | JWT (HS256) · BCrypt |
| API Docs | SpringDoc OpenAPI / Swagger UI |
| Build | Maven 3.8+ |

---

## Prerequisites

- **Java 21+** — set `JAVA_HOME` to your JDK 21 installation
- **Maven 3.8+**
- **Docker** and Docker Compose

> On macOS with multiple JDKs:
> ```bash
> export JAVA_HOME=$(/usr/libexec/java_home -v 21)
> ```

---

## Getting Started

### 1 — Start the database

```bash
docker compose up -d
```

MySQL 8 starts on port `3306`. Data is persisted in `./data/mysql`.

### 2 — Configure environment (optional)

```bash
cp .env.example .env
# edit .env as needed
```

The defaults in `application.properties` work out of the box for local development.

### 3 — Start the API

```bash
mvn spring-boot:run
```

API available at **http://localhost:8080**  
Swagger UI at **http://localhost:8080/swagger-ui.html**

---

## Key API Endpoints

| Method | Path | Role | Description |
|---|---|---|---|
| `POST` | `/api/auth/login` | Public | Obtain JWT token |
| `GET/PUT` | `/api/users/me` | All | Current user profile |
| `GET` | `/api/students/me` | STUDENT | Student self-view |
| `POST` | `/api/enrollments/me/course/{id}` | STUDENT | Self-enrol |
| `GET` | `/api/grades/me` | STUDENT | Own grades |
| `POST` | `/api/grades/teacher` | TEACHER | Add grade (own courses) |
| `POST` | `/api/attendance/teacher` | TEACHER | Add attendance (own courses) |
| `POST` | `/api/messages` | All | Send message |
| `POST` | `/api/inquiries` | STUDENT | Submit grade inquiry |

Full interactive reference: **http://localhost:8080/swagger-ui.html**

---

## Project Structure

```
meridian-backend/
├── docker-compose.yml          # MySQL service
├── pom.xml
└── src/main/
    ├── java/com/example/studentmanagement/
    │   ├── config/             # CORS, Security, OpenAPI
    │   ├── controller/         # REST endpoints
    │   ├── dto/                # Records (Java 21)
    │   ├── model/              # JPA entities
    │   ├── repository/         # Spring Data interfaces
    │   ├── security/           # JWT filter & UserDetailsService
    │   └── service/            # Business logic
    └── resources/
        └── application.properties
```

---

## Default Admin Credentials

| Username | Password |
|---|---|
| `admin` | `admin123` |

Additional users are created through the Admin portal in the frontend.

---

## License

MIT
