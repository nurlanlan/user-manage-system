# User Management API

A Java 17 Spring Boot practice application for managing user records. It uses Spring Web for HTTP endpoints and Spring Data JPA with PostgreSQL for persistence. The controller handles requests and delegates business operations to the service layer.

## Run locally

Create a local PostgreSQL database and user. Run from the repository root with Java 17:

```bash
export SPRING_DATASOURCE_URL='jdbc:postgresql://localhost:5432/users_local'
export SPRING_DATASOURCE_USERNAME='users_local'
export SPRING_DATASOURCE_PASSWORD='<local-password>'
bash ./gradlew bootRun
```

The controller is mounted at `/api/v1/users`. It supports listing users, reading by ID, creating, updating, deleting, counting, and updating the profile photo field. For a read-only smoke check against your local instance:

```bash
curl http://localhost:8080/api/v1/users/all
curl http://localhost:8080/api/v1/users/count
```

Run `bash ./gradlew test` with an appropriate local test configuration. Use disposable records when exercising write or delete operations.
