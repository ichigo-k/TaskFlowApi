# TaskFlow API

A REST API for managing tasks, built with Spring Boot 3, Spring Data JPA and MySQL. Tasks have a title, description, priority, status and tags.

## Endpoints

Base path: `/api/v1`

| Method | Path | Description |
| --- | --- | --- |
| `GET` | `/tasks` | List all tasks |
| `POST` | `/tasks` | Create a task |
| `GET` | `/tasks/{id}` | Get one task by UUID |
| `PUT` | `/tasks/{id}` | Update a task |
| `DELETE` | `/tasks/{id}` | Delete a task |

### Task shape

```json
{
  "id": "6f1c2b9e-1a7d-4a5b-9a0e-2c7d1f3b8e44",
  "title": "Write API docs",
  "description": "Document every endpoint in the README",
  "status": "PENDING",
  "priority": "HIGH",
  "tags": ["docs", "api"]
}
```

- `status` is `PENDING` or `COMPLETED`. New tasks default to `PENDING`.
- `priority` is `LOW`, `MEDIUM` or `HIGH`.

### Example

```bash
curl -X POST http://localhost:8080/api/v1/tasks \
  -H "Content-Type: application/json" \
  -d '{"title":"Write API docs","description":"Document every endpoint","priority":"HIGH","tags":["docs"]}'
```

## Running locally

You need Java 17+ and Docker.

Start MySQL:

```bash
docker compose up -d
```

Make sure the datasource in `src/main/resources/application.yml` matches the database credentials in `docker-compose.yaml`. Then run:

```bash
./mvnw spring-boot:run
```

The API runs on http://localhost:8080. Hibernate creates the schema automatically (`ddl-auto: update`).

## Project layout

```
Controllers/    REST endpoints
Servicies/      business logic
Repositories/   Spring Data JPA repository
Entities/       Task, TaskStatus, TaskPriority
```

## Tech stack

Java 17 · Spring Boot 3 · Spring Data JPA / Hibernate · MySQL 8 · Docker Compose · Maven
