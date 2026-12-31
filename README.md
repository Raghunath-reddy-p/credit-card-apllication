# AuraBank CardFlow

A hackathon prototype for credit card applications, credit rating, decisions, simulated card lifecycle stages, and audit history. Built with Java, Spring Boot, React, and MySQL.

> This is a demonstration using fictional customer data. Card references and PIN workflow stages are simulated. The prototype does not collect or store real card numbers, CVVs, or PINs.

## Architecture

```text
React (5173)
    |
API Gateway (8080)
    |
Application Service (8085)
    |-- Customer Service (8081)
    |-- Credit Rating Service (8082)
    |-- Decision Service (8083)
    `-- Audit Service (8084)

Services persist their data in MySQL (3306).
```

The gateway routes client requests. The application service coordinates customer data, scoring, decisions, and audit events.

## Project structure

```text
credit-card-system/
├── api-gateway/
├── customer-service/
├── credit-rating-service/
├── decision-service/
├── audit-service/
├── application-service/
├── frontend/
├── database/
│   ├── schema.sql
│   └── seed.sql
├── pom.xml
├── docker-compose.yml
├── API_DOCUMENTATION.md
└── README.md
```

## Features

- Submit and view credit card applications
- Retrieve existing scores or calculate scores using the demo rules
- View decisions, limits, and matched scoring rules
- Review application status and audit history
- Explore simulated card lifecycle stages
- Validate requests and return consistent API errors

## Technology stack

- Java 21, Spring Boot, Spring Data JPA, Maven
- React and Vite
- MySQL 8
- Docker Compose
- JUnit and Mockito
- H2 demo profile for local runs

## Business rules

An existing score takes priority. Without one, the existing-card rule is evaluated before salary rules.

| Condition | Score |
|---|---:|
| Two or more existing cards | 300 |
| Salary above $200,000 | 500 |
| Salary $50,000–$200,000 inclusive | 150 |
| Salary below $50,000 | 50 |

| Score | Decision | Limit |
|---|---|---:|
| 500 | Platinum | $40,000 |
| 300 | Gold | $20,000 |
| 150 | Visa | $10,000 |
| 50 | Request additional documents | N/A |
| Other | Manual review | N/A |

## Prerequisites

- JDK 21
- Maven 3.9+
- Node.js 20+ and npm
- Docker Desktop with Docker Compose for the MySQL option

## Run locally with Docker and MySQL

From the repository root, build the Java services first. Compose mounts the resulting JAR files.

```powershell
mvn clean package
docker compose up -d
docker compose ps
```

MySQL initializes from `database/schema.sql` and `database/seed.sql` when the database volume is first created.

In a separate terminal, start the frontend.

```powershell
cd frontend
npm install
npm run dev
```

Open http://localhost:5173. The gateway health endpoint is http://localhost:8080/api/gateway/health.

View service logs with `docker compose logs -f` from the repository root. Stop the containers with `docker compose down`. The named MySQL volume is retained by default.

## Run with the H2 demo profile

Build with `mvn clean package`, then start each command in a separate terminal from the repository root.

```powershell
java -jar customer-service/target/customer-service-1.0.0.jar --spring.profiles.active=demo
java -jar credit-rating-service/target/credit-rating-service-1.0.0.jar --spring.profiles.active=demo
java -jar decision-service/target/decision-service-1.0.0.jar --spring.profiles.active=demo
java -jar audit-service/target/audit-service-1.0.0.jar --spring.profiles.active=demo
java -jar application-service/target/application-service-1.0.0.jar --spring.profiles.active=demo
java -jar api-gateway/target/api-gateway-1.0.0.jar
```

Start the frontend using the commands above. H2 demo data is in memory.

## API overview

Requests go through `http://localhost:8080`.

| Method | Endpoint | Purpose |
|---|---|---|
| GET | /api/gateway/health | Aggregated service health |
| POST | /api/applications | Submit an application |
| GET | /api/applications | List applications |
| GET | /api/applications/{id} | View an application |
| GET | /api/applications/{id}/audit | View audit history |
| PATCH | /api/applications/{id}/decision | Update a decision |
| POST | /api/credit-ratings/evaluate | Evaluate a score |
| POST | /api/decisions/evaluate | Evaluate a decision |

See [API_DOCUMENTATION.md](API_DOCUMENTATION.md) for request examples and the complete endpoint reference.

## Demo walkthrough

1. Open the application form and use a fictional sample applicant.
2. Submit an application and view its score and decision.
3. Try a $250,000 salary with two existing cards to demonstrate rule priority. The resulting score is 300.
4. View the application audit timeline.
5. Explore the simulated card workflow for an eligible application.

## Tests

```powershell
mvn test
```

## Scope

This is a hackathon prototype. Real banking card issuance and PIN processing are outside the demo scope. Use fictional data only.
