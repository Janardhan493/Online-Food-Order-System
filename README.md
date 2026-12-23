# Student Course Registration API

> **Repository name note:** This repository is currently named `Online-Food-Order-System`, but the source code implements a **Student Course Registration** REST API. It does not currently contain food-ordering functionality. Consider renaming the repository after reviewing this change.

A Spring Boot REST API for creating, viewing, updating, and deleting student course-registration records. Student records contain a name, course name, email address, and age.

## Features currently present

- Create a student record
- List all student records
- Retrieve a student by ID
- Update a student record
- Delete a student record
- Persist student records with Spring Data JPA and MySQL
- Separate controller, service, repository, and entity classes

## Technology stack

- Java 17
- Spring Boot 4.1.2
- Spring Web MVC
- Spring Data JPA / Hibernate
- MySQL Connector/J
- Jakarta Validation annotations on the entity
- Maven

## Project structure

```text
src/main/java/com/jaan/student_course/
├── StudentCourseRegistrationApplication.java
├── controller/
│   └── StudentController.java
├── entity/
│   └── Student.java
├── repository/
│   └── StudentRepository.java
└── service/
    └── StudentService.java

src/main/resources/
└── application.properties
```

## Prerequisites

- JDK 17 or later
- MySQL Server
- PowerShell or a terminal

## Database setup

Create the database:

```sql
CREATE DATABASE student_course_db;
```

The application reads its database connection settings from environment variables. In PowerShell, set them for the current terminal session:

```powershell
$env:DB_USERNAME = "root"
$env:DB_PASSWORD = "your_mysql_password"
```

The default JDBC URL is `jdbc:mysql://localhost:3306/student_course_db`. Override it if your MySQL host, port, or database differs:

```powershell
$env:DB_URL = "jdbc:mysql://localhost:3306/student_course_db"
```

Do not commit real database passwords to Git.

## Run locally

From the repository root:

```powershell
.\mvnw.cmd clean compile
.\mvnw.cmd spring-boot:run
```

The configured server port is **8082**. The API base URL is:

```text
http://localhost:8082/api/students
```

## REST API

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/students` | List all students |
| GET | `/api/students/{id}` | Get one student |
| POST | `/api/students` | Create a student |
| PUT | `/api/students/{id}` | Update a student |
| DELETE | `/api/students/{id}` | Delete a student |

### Example request

Create a student with **POST** `/api/students`:

```json
{
  "studentName": "Aarav Kumar",
  "courseName": "Java Full Stack",
  "email": "aarav@example.com",
  "age": 22
}
```

## Architecture

The request flow is:

```text
HTTP request
    ↓
StudentController
    ↓
StudentService
    ↓
StudentRepository
    ↓
MySQL database
```

## Current limitations and next improvements

- Add request validation with `@Valid` in controller methods so the entity's validation annotations are enforced.
- Replace generic runtime errors with structured exception handling and suitable HTTP status codes.
- Add automated tests for CRUD operations and invalid input.
- Add API documentation with OpenAPI / Swagger.
- Add authentication and authorization if the API is exposed beyond local development.

## Author

Janardhan — [GitHub profile](https://github.com/Janardhan493)
