# Student-Management System

> A Spring Boot CRUD application for managing students with a REST API and embedded H2 database for local development.

## Features

- Create, read, update, and delete student records
- RESTful API endpoints under `/api/students`
- In-memory H2 database by default for easy local startup
- Optional MySQL support via profile configuration

## Technologies

- Java 21
- Spring Boot 3.2
- Spring Data JPA
- H2 Database (default)
- MySQL Connector (optional)

## Running locally

### Prerequisites

- Maven
- Java 21

### Start the application

```bash
mvn spring-boot:run
```

The application starts on `http://localhost:9090`.

## API Endpoints

| Method | Path | Description |
|---|---|---|
| POST | `/api/students` | Create a new student |
| GET | `/api/students` | Retrieve all students |
| GET | `/api/students/{id}` | Retrieve a student by ID |
| PUT | `/api/students/{id}` | Update an existing student |
| DELETE | `/api/students/{id}` | Delete a student by ID |

## Student JSON Example

```json
{
  "firstName": "John",
  "lastName": "Doe",
  "email": "john.doe@example.com",
  "age": 20,
  "course": "Computer Science"
}
```

## Database Configuration

By default, the application uses an in-memory H2 database. To use MySQL instead, the project includes a profile-specific config file at `src/main/resources/application-mysql.properties`.

The MySQL profile file contains the connection settings for `student_db` on `localhost`.

Run the application with the MySQL profile:

```bash
mvn spring-boot:run -Dspring-boot.run.profiles=mysql
```

If you prefer to override values manually, use these properties:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/student_db?createDatabaseIfNotExist=true
spring.datasource.username=root
spring.datasource.password=root
spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver
spring.jpa.database-platform=org.hibernate.dialect.MySQLDialect
```

## Notes

- `spring.jpa.hibernate.ddl-auto=update` is enabled, so JPA will create/update tables automatically.
- The default in-memory database resets on each application restart.

## Project Structure

- `src/main/java/com/example/student/controller` - REST controllers
- `src/main/java/com/example/student/service` - service layer
- `src/main/java/com/example/student/repository` - Spring Data repository
- `src/main/java/com/example/student/model` - JPA entity model
- `src/main/resources/application.properties` - configuration
