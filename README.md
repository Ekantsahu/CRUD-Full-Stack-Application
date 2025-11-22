# Employee Management System

## Overview

The Employee Management System is a full-stack CRUD (Create, Read, Update, Delete) application built using Spring Boot for the backend and React for the frontend. The application provides a simple interface to manage employee information such as name, email, phone, and department.

## Features

- **Create Employee:** Add new employees with name, email, phone, and department.
- **Read Employee:** View a list of all employees and see detailed employee profiles.
- **Update Employee:** Edit existing employee details (name, email, phone, department).
- **Delete Employee:** Remove employee records when necessary.

## Technology Stack

- **Backend (Spring Boot):** Java, Spring Boot, Spring Data JPA, RESTful API
- **Frontend (React):** React, React Router, built-in `fetch` for HTTP requests (optionally Redux for state management)
- **Database:** MySQL

## Repository Layout

- `employee/` : Spring Boot backend (Java)
- `employeeweb/` : React frontend (JavaScript)

## Prerequisites

- Java 17+ or appropriate JDK used by the project
- Maven (the project includes the wrapper `mvnw` / `mvnw.cmd`)
- Node.js + npm (for the React frontend)
- MySQL server

## Database Setup (MySQL)

1. Start MySQL and create a database:

```sql
CREATE DATABASE employee;
```

2. Update connection details (if different) in `employee/src/main/resources/application.properties`:

```
spring.datasource.url=jdbc:mysql://localhost:3306/employee
spring.datasource.username=root
spring.datasource.password=your_password_here
```

The repository currently has these settings in `employee/src/main/resources/application.properties`:

```
spring.datasource.url=jdbc:mysql://localhost:3306/employee
spring.datasource.username=root
spring.datasource.password=sqlx2x2
```

## Running the Backend (Spring Boot)

From the workspace root run (Windows PowerShell):

```powershell
cd .\employee
.\mvnw.cmd spring-boot:run
```

This starts the backend on port `8080` (default). The controller prefixes endpoints with `/api`.

## Running the Frontend (React)

From the workspace root run:

```powershell
cd .\employeeweb
npm install
npm start
```

This will start the dev server (by default on `http://localhost:3000`) and the frontend will communicate with the backend REST API.

If the frontend code expects a different API origin, update the fetch base URL in the React project (look for calls to `/api` or a configured base URL inside `employeeweb/src` files).

## API Endpoints (from `EmployeeController`)

Base path: `http://localhost:8080/api`

- `GET /employees` : Get all employees
- `GET /employee/{id}` : Get an employee by ID
- `POST /employee` : Create a new employee (JSON body)
- `PATCH /employee/{id}` : Update an employee partially (JSON body)
- `DELETE /employee/{id}` : Delete an employee by ID

Sample `POST` request body:

```json
{
  "name": "Jane Doe",
  "email": "jane.doe@example.com",
  "phone": "123-456-7890",
  "department": "Engineering"
}
```

Sample curl calls (backend running on `localhost:8080`):

```powershell
curl -X GET http://localhost:8080/api/employees

curl -X POST http://localhost:8080/api/employee -H "Content-Type: application/json" -d '{"name":"Jane","email":"jane@example.com","phone":"123","department":"HR"}'

curl -X PATCH http://localhost:8080/api/employee/1 -H "Content-Type: application/json" -d '{"phone":"555-5555"}'

curl -X DELETE http://localhost:8080/api/employee/1
```

## Notes & Tips

- The backend is configured to update the database schema automatically via `spring.jpa.hibernate.ddl-auto=update`. For production, consider a managed migration strategy (Flyway/Liquibase) and use safer settings.
- CORS is enabled (`@CrossOrigin("*")`) to allow the React dev server to call the API. Lock this down for production.

## Contributing

- Report issues or open pull requests for improvements.

## License

This project does not include a license file; add one if you plan to open-source it.
