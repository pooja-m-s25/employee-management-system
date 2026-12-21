<<<<<<< HEAD
# Employee Management System

A RESTful Employee Management backend built with Java 21, Spring Boot 4, Gradle, Spring Data JPA and MySQL. Docker, Jenkins and Kubernetes starter files are included.

## Features
- Create an employee
- List all employees
- Find an employee by ID
- Update an employee
- Delete an employee
- Request validation and consistent HTTP error responses
- Duplicate email protection

## Requirements
- Java 21
- MySQL 8 (or Docker)
- Gradle (or add a Gradle wrapper)

## Configure local MySQL
Create a database and application user:

```sql
CREATE DATABASE employee_db;
CREATE USER 'employee_user'@'localhost' IDENTIFIED BY 'change_me';
GRANT ALL PRIVILEGES ON employee_db.* TO 'employee_user'@'localhost';
FLUSH PRIVILEGES;
```

Update `src/main/resources/application.properties` or set `DB_URL`, `DB_USERNAME`, and `DB_PASSWORD` environment variables. Change the example password before using this outside a local learning environment.

## Run locally
```bash
gradle bootRun
```
The API listens on `http://localhost:8081`.

## Run with Docker Compose
```bash
docker compose up --build
```

## API endpoints
Base URL: `/api/employees`

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/employees` | Create employee |
| GET | `/api/employees` | List employees |
| GET | `/api/employees/{id}` | Get employee |
| PUT | `/api/employees/{id}` | Update employee |
| DELETE | `/api/employees/{id}` | Delete employee |

### Example request body
```json
{
  "name": "Ananya Rao",
  "email": "ananya@example.com",
  "department": "Engineering",
  "salary": 65000.00
}
```

### Example curl commands
```bash
curl -i http://localhost:8081/api/employees

curl -i -X POST http://localhost:8081/api/employees \
  -H 'Content-Type: application/json' \
  -d '{"name":"Ananya Rao","email":"ananya@example.com","department":"Engineering","salary":65000.00}'

curl -i http://localhost:8081/api/employees/1

curl -i -X PUT http://localhost:8081/api/employees/1 \
  -H 'Content-Type: application/json' \
  -d '{"name":"Ananya Rao","email":"ananya@example.com","department":"Platform","salary":70000.00}'

curl -i -X DELETE http://localhost:8081/api/employees/1
```

## Jenkins
The included `Jenkinsfile` assumes a Jenkins JDK tool named `JDK21`, Gradle installed on the agent, a working Docker daemon, and a Jenkins agent with permission to run Docker commands. Configure those prerequisites in Jenkins before running the pipeline.

## Kubernetes
The manifests are learning templates, not production-ready deployment configurations. Replace example passwords and image names, create the namespace and secret first, and ensure the image is available to the cluster. Spring Boot Actuator health is enabled for the readiness probe.

Example with Minikube:
```bash
kubectl apply -f k8s/app.yaml
kubectl apply -f k8s/mysql-secret.example.yaml
kubectl apply -f k8s/mysql.yaml
# Build/load the application image into Minikube before applying the app Deployment:
minikube image build -t employee-management-system:1.0 .
kubectl apply -f k8s/app.yaml
```

For a real deployment, use managed database services, externally managed secrets, resource requests/limits, TLS, monitoring, backups, and a registry-hosted immutable image tag.
=======
# employee-management-system
Project
>>>>>>> caccedf8edf742a87b25b65543de8910139f3dae
