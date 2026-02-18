# AGENTS.md

## Cloud-specific instructions

### Product overview
Spring PetClinic — a Spring Boot MVC web app (Thymeleaf + H2 in-memory DB by default) running on port 8080.

### Running the application
```
./mvnw spring-boot:run
```
The app starts with an embedded H2 database (no external services needed). Access at `http://localhost:8080/`.

### Lint / format validation
```
./mvnw validate
```
This runs Spring Java Format checks and nohttp Checkstyle in the `validate` phase.

### Running tests
```
./mvnw test -Dtest='!MySqlIntegrationTests,!PostgresIntegrationTests'
```
The `MySqlIntegrationTests` and `PostgresIntegrationTests` tests require Docker (Testcontainers / Docker Compose). Docker is **not available** in the cloud VM, so exclude those tests. All other tests use the embedded H2 database and pass without external dependencies.

### Key gotchas
- **Java 17+ required** — JDK 21 is pre-installed on the cloud VM.
- Spring Boot Devtools is on the classpath, so hot-reload is active during `spring-boot:run`.
- The H2 console is exposed at `http://localhost:8080/h2-console`; the JDBC URL (with a UUID) is printed at startup.
- CSS is pre-compiled; only re-compile via `./mvnw package -P css` if you change `.scss` files.
