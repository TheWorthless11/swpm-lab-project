# University Management (SWPM Lab Project)

A Spring Boot web app for managing students, teachers, courses and departments. It has a REST API and a Thymeleaf dashboard.

## Built with

- Java 21 and Spring Boot 4
- Spring Data JPA and PostgreSQL
- Spring Security with student and teacher roles
- Thymeleaf
- Maven and GitHub Actions, which runs the tests on pull requests to `main`

## Run it

You need JDK 21 and Docker.

```bash
docker compose up -d
./mvnw spring-boot:run
```

Then open <http://localhost:8080/dashboard>.

The demo users are defined in `SecurityConfig.java`. The logins and database password in this project are only for local use, so change them before you deploy it.

## API

| Path | Methods |
|---|---|
| `/api/students` | GET, POST |
| `/api/students/{id}` | DELETE |
| `/api/teachers` | GET, POST |
| `/api/courses` | GET, POST |
| `/api/departments` | GET, POST |

All API paths need a login.

## Run the tests

```bash
./mvnw test
```
