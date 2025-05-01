# Deployment & Configuration Guide

## Technology Stack
| Category             | Technology                                       |
|----------------------|--------------------------------------------------|
| Language             | Java 17                                          |
| Backend Framework    | Spring Boot 3                                    |
| Security             | Spring Security, Keycloak 22                     |
| Database             | PostgreSQL 15 (for backend & Keycloak)           |
| Object Mapping       | MapStruct                                        |
| Build Tool           | Gradle                                           |
| Quality & Security   | OWASP Dependency Check                           |
| API Documentation    | Springdoc OpenAPI (Swagger UI)                   |
| Containerization     | Docker, Docker Compose                           |
| Reverse Proxy        | Nginx (bundled into backend image)               |
| Change Data Capture  | Kafka, Zookeeper, Debezium                       |
| BOM Management       | keycloak-adapter-bom 22.0.5                      |

## Required Dependencies
### Gradle Dependencies
- `org.springframework.boot:spring-boot-starter`  Spring Boot starter for basic application setup.

- `org.mapstruct:mapstruct`   Library for automatic creation of mappers between objects.

- `org.projectlombok:lombok`  Library for reducing boilerplate code in Java (e.g., getters, setters).

- `org.postgresql:postgresql`  JDBC driver for PostgreSQL.

- `org.springdoc:springdoc-openapi-starter-webmvc-ui`  Library for integrating OpenAPI (Swagger UI) into a Spring Boot application.

- `spring-boot-starter-data-jpa`  Starter package for working with JPA (Java Persistence API) in Spring Boot.

- `spring-boot-starter-validation`  Starter package for data validation in the application.

- `spring-boot-starter-mail`  Library for sending emails from a Spring Boot application.

- `spring-boot-starter-oauth2-resource-server`  Library for OAuth2 integration and working with resource servers.

- `spring-boot-starter-security`  Starter package for configuring security in Spring Boot applications.

- `spring-boot-starter-web`  Library for building web applications (REST API) in Spring Boot.

### Plugins
- `io.spring.dependency-management`  Plugin for managing dependencies in Gradle.

- `org.owasp.dependencycheck`  Plugin for performing security analysis of project dependencies.

### Additional
- **BOM**: `org.keycloak.bom:keycloak-adapter-bom:22.0.5`  BOM for Keycloak integration, ensuring dependency compatibility.

- **Lombok MapStruct Binding**: `lombok-mapstruct-binding:0.2.0`  Library for binding Lombok and MapStruct together.

## Configuration

## Build Instructions

## Running the Application

## Logging
