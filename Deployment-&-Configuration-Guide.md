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

### `docker-compose.yml`

The `docker-compose.yml` file is used to configure and run all services in the project, including databases, Keycloak, Kafka, Debezium, and the application itself.

#### Service: `backend-db`
The service for the PostgreSQL database used by the application.
- `POSTGRES_DB`: The name of the database (default: `chipin`).
- `POSTGRES_USER`: The database username.
- `POSTGRES_PASSWORD`: The password for the database connection.

#### Service: `backend`
The service for the application.
- `CHIPIN_HOST`: The base URL for the application.
- `DB_HOST`: The host for connecting to the database (default: `backend-db`).
- `DB_PORT`: The port for connecting to the database (default: `5432`).
- `DB_USER`: The database username.
- `DB_PASS`: The database password.
- `KC_HOST`: The host for Keycloak.
- `KC_PORT`: The port for Keycloak (default: `8081`).

#### Service: `keycloak-db`
The service for the PostgreSQL database that stores Keycloak data.
- `POSTGRES_DB`: The name of the Keycloak database.
- `POSTGRES_USER`: The Keycloak database username.
- `POSTGRES_PASSWORD`: The Keycloak database password.

#### Service: `keycloak`
The service for running Keycloak.
- `KC_DB_URL`: The database URL for Keycloak.
- `KC_DB_USERNAME`: The Keycloak database username.
- `KC_DB_PASSWORD`: The Keycloak database password.
- `KC_HOSTNAME_URL`: The hostname URL for Keycloak.

#### Service: `zookeeper` and `kafka`
The services for Kafka and Zookeeper.
- `KAFKA_ZOOKEEPER_CONNECT`: The Zookeeper connection string for Kafka.

#### Service: `connect`
The service for connecting Debezium to Kafka.
- `BOOTSTRAP_SERVERS`: The Kafka server address.
- `GROUP_ID`: The Kafka Connect group ID.
- `CONFIG_STORAGE_TOPIC`, `OFFSET_STORAGE_TOPIC`, `STATUS_STORAGE_TOPIC`: Topics for storing Kafka Connect configurations, offsets, and statuses.

### `nginx.conf`

The `nginx.conf` file is used to configure Nginx, which proxies requests to Keycloak. This is necessary for proper routing and access via the web.

- `server_name`: Specifies the server name, typically `localhost` or your service's domain name.
- `location /`: Defines the rule for proxying all requests to Keycloak.
  - `proxy_pass`: Routes all requests to Keycloak running on `keycloak:8081`.
  - `proxy_set_header`: Configures headers for proxying to preserve the original request information.

### `Dockerfile` (for the application)

The `Dockerfile` is used to build the container for your application.

- `JAR_NAME`: The name of the JAR file to be run in the container.
- `APP_HOME`: The working directory where all application files are located.
- `nginx.conf`: The Nginx configuration file to be copied into the container.

This file builds the application using Gradle and starts Nginx in the container before running your application.

### `keycloak/Dockerfile`

The `keycloak/Dockerfile` is used to build the container for Keycloak. It sets up Keycloak and imports the `chipin-realm.json` configuration.

- `chipin-realm.json`: The file with Keycloak configuration, including information about realms and users.

### `debezium/sink-config.json`

The `sink-config.json` file configures Debezium to write data from Kafka into PostgreSQL.

- `connection.url`: The URL for connecting to the PostgreSQL database to write data.
- `connection.username` and `connection.password`: The username and password for the database connection.
- `insert.mode`: The insert mode (e.g., `upsert` for update or insert).
- `primary.key.mode`: Defines how record keys are used.

### `debezium/source-config.json`

The `source-config.json` file configures Debezium to read changes from the Keycloak's database and send them to Kafka.

- `database.hostname`: The host of the PostgreSQL database.
- `database.user` and `database.password`: The username and password for the database connection.
- `plugin.name`: The plugin for capturing changes in PostgreSQL (`pgoutput`).
- `snapshot.mode`: The snapshot mode, usually `initial` for the first database scan.
- `table.include.list`: The list of tables to track (e.g., `public.user_entity`).

## Build Instructions

Before proceeding with building the application, ensure that you have configured the necessary environment variables and settings as outlined in the **Configuration** section above. This includes setting up the database, Keycloak, Kafka, and Debezium connectors.

### Steps to Build the Application:

1. **Clone the Repository**:
   If you haven't already, clone the repository to your machine:
   ```bash
   git clone https://github.com/team-chipin/chipin.git
   cd chipin
   ```

2. **Build the Docker Images**:
   ```bash
   docker-compose build
   ```

3. **Verify the Build**:
   ```bash
   docker images
   ```

## Running the Application

Once you have built the application as described in the **Build Instructions** section, 
you can proceed to run the application using Docker Compose.

### Steps to Run the Application:

1. **Start the Services**:
   To start all services defined in the `docker-compose.yml` file, run the following command:
   ```bash
   docker-compose up
   ```

2. **Verify Kafka Topics**:
    To ensure Debezium is capturing changes from Keycloak and streaming them to Kafka, you can list the Kafka topics:
   ```bash
   docker-compose exec kafka kafka-topics --list --bootstrap-server kafka:9092
   ```

3. **Access the Services**:
   Depending on your configuration, you can access the Keycloak admin console and the backend API using the host and port settings defined 
   in your environment variables.

   - **Keycloak Admin Console**:  
     If you're running locally and using the default configuration from `docker-compose.yml`, Keycloak will be accessible at:  
     [http://localhost:8081](http://localhost:8081)  
     Use the admin credentials defined in the environment:  
     ```
     Username: admin
     Password: opA!Wow
     ```

   - **Backend API**:  
     The backend API will be accessible at:  
     [http://localhost:8080](http://localhost:8080)  
     You can adjust this URL based on the value of `CHIPIN_HOST` and the exposed port in `docker-compose.yml`.
 

## Logs

### Backend Logs

Spring Boot logs are enabled by default and printed to the container console.  
To view them, run:

```bash
docker-compose logs backend
```

To stream logs in real-time:

```bash
docker-compose logs -f backend
```

### Nginx Logs

Nginx logs can be found inside the container at:

- /var/log/nginx/access.log – access logs

- /var/log/nginx/error.log – error logs