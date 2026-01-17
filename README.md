# Investment Management (Microservices)

This repository contains a Maven multi-module Spring Boot microservices backend implementing the **Database-per-Service** pattern:

- **investor-service** (port **8081**) → MySQL **investor_db** (host port **3307**)
- **portfolio-service** (port **8082**) → MySQL **portfolio_db** (host port **3308**)
- **investment-service** (port **8083**) → MySQL **investment_db** (host port **3309**)

## Prerequisites
- Java 17+
- Docker + Docker Compose

## Start MySQL databases
```bash
docker compose up -d
```

## Build all services
```bash
mvn clean install
```

## Run services (separate terminals)
```bash
mvn -pl investor-service spring-boot:run
mvn -pl portfolio-service spring-boot:run
mvn -pl investment-service spring-boot:run
```

## Verify DB connections
On startup each service should create/update its schema (`spring.jpa.hibernate.ddl-auto=update`).

## Notes
This ZIP contains the **MySQL database-per-service setup** (docker-compose + application.yml) and Maven dependencies for Spring Data JPA.

Next step in implementation: add `@Entity` + `JpaRepository` and replace in-memory stores with DB persistence.
