# Task Management (Spring Boot) - Starter

This project is a minimal RESTful Task Management service using:
- Java 17
- Spring Boot (Web, Data JPA)
- H2 in-memory database
- OpenAPI UI (springdoc)

Build & run:
```bash
./mvnw spring-boot:run
# or
mvn clean package
java -jar target/task-management-0.0.1-SNAPSHOT.jar
```

API endpoints (examples):
- Create task
  curl -X POST http://localhost:8080/api/tasks \
    -H "Content-Type: application/json" \
    -d '{"title":"Write docs","description":"Write README","priority":2}'

- Get task
  curl http://localhost:8080/api/tasks/{id}

- List tasks (paged)
  curl 'http://localhost:8080/api/tasks?page=0&size=10&sort=createdAt,desc'

- Update status
  curl -X PATCH http://localhost:8080/api/tasks/{id}/status -H "Content-Type: application/json" -d '"IN_PROGRESS"'

H2 console: http://localhost:8080/h2-console (JDBC URL: jdbc:h2:mem:tasksdb)

OpenAPI UI: http://localhost:8080/swagger-ui.html

Next ideas:
- Add authentication (JWT / OAuth2)
- Add user ownership and permissions
- Add filtering/search, tags, attachments
- Add UI (React/Angular) and Dockerfile / CI