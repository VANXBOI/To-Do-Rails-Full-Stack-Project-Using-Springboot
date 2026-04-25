# T-Rails — Todo Management Application

> **Disclaimer:** This project was completed as part of an Amazon training course. The starter code was provided by the course, with my own implementations of TODOs 1-24.

A full-stack web application for managing tasks with priorities, due dates, and secure user authentication. Built using Spring Boot, Spring Security, MySQL, and Thymeleaf.

---

## Overview

T-Rails provides a structured way to manage daily tasks with role-based access, secure authentication, and an intuitive dashboard. It demonstrates clean backend architecture, security practices, and MVC design.

---

## Features

### User Management

* User registration with client-side and server-side validation
* Secure login using Spring Security
* Role-based access control (USER / ADMIN)
* Password change with verification
* Session management with logout

### Task Management

* Create tasks with title, description, priority, due date, and type
* Edit and update tasks
* Mark tasks as completed with tracking
* Delete tasks with ownership validation
* View detailed task information

### Dashboard

* Tasks grouped by priority (High / Medium / Low)
* Today's tasks overview
* Task statistics (completed vs pending)
* Tasks sorted by due date
* Responsive layout

### Security

* BCrypt password hashing
* Method-level authorization (`@PreAuthorize`)
* Custom login page with error handling
* Restricted access to protected routes

---

## Tech Stack

| Layer      | Technology                  |
| ---------- | --------------------------- |
| Backend    | Spring Boot 3.3.4           |
| Web        | Spring MVC                  |
| Security   | Spring Security             |
| Database   | MySQL 8.0                   |
| ORM        | Hibernate / Spring Data JPA |
| Frontend   | Thymeleaf, HTML, CSS, JS    |
| Build Tool | Maven                       |
| Testing    | JUnit 5, Mockito            |

---

## Project Structure

```
todo-rails/
├── src/main/java/org/todo/todorails/
│   ├── config/
│   ├── controller/
│   ├── model/
│   │   └── repository/
│   ├── service/
│   └── TodoRailsApplication.java
│
├── src/main/resources/
│   ├── static/
│   ├── templates/
│   └── application.properties
│
├── src/test/
├── pom.xml
└── README.md
```

---

## Prerequisites

* Java 17+
* MySQL 8.0+
* Maven 3.6+

---

## Setup Instructions

### 1. Clone Repository

```bash
git clone https://github.com/yourusername/todo-rails.git
cd todo-rails
```

### 2. Create Database

```sql
CREATE DATABASE IF NOT EXISTS todorails;
```

### 3. Configure Database

```bash
cp src/main/resources/application-example.properties src/main/resources/application.properties
```

Update:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/todorails?useSSL=false&allowPublicKeyRetrieval=true
spring.datasource.username=root
spring.datasource.password=YOUR_PASSWORD
```

### 4. Run Application

```bash
./mvnw spring-boot:run
```

or

```bash
mvn spring-boot:run
```

### 5. Access Application

```
http://localhost:8080
```

---

## Database Schema

### User Table

| Column                | Type    | Description     |
| --------------------- | ------- | --------------- |
| id                    | BIGINT  | Primary key     |
| username              | VARCHAR | Unique          |
| email                 | VARCHAR | Unique          |
| password              | VARCHAR | Encrypted       |
| role                  | VARCHAR | USER / ADMIN    |
| highest_qualification | VARCHAR | Education       |
| hobbies               | VARCHAR | Comma-separated |
| terms_accepted        | BOOLEAN | Acceptance      |

### Task Table

| Column          | Type    | Description     |
| --------------- | ------- | --------------- |
| id              | BIGINT  | Primary key     |
| title           | VARCHAR | Task name       |
| description     | TEXT    | Details         |
| priority        | VARCHAR | High/Medium/Low |
| due_date        | DATE    | Due date        |
| type            | VARCHAR | Category        |
| completed       | BOOLEAN | Status          |
| date_added      | DATE    | Created         |
| completion_date | DATE    | Completed       |
| user_id         | BIGINT  | Foreign key     |

---

## API Endpoints

| Method | Endpoint       | Description     | Access        |
| ------ | -------------- | --------------- | ------------- |
| GET    | /              | Home            | Public        |
| GET    | /login         | Login page      | Public        |
| GET    | /register      | Register page   | Public        |
| POST   | /register      | Register user   | Public        |
| GET    | /dashboard     | Dashboard       | Authenticated |
| POST   | /addtask       | Create task     | Authenticated |
| POST   | /task/markDone | Complete task   | Authenticated |
| POST   | /task/delete   | Delete task     | Authenticated |
| GET    | /changepasswd  | Change password | Authenticated |
| POST   | /changepasswd  | Update password | Authenticated |
| GET    | /logout        | Logout          | Authenticated |

---

## Testing

Run tests:

```bash
./mvnw test
```

Includes:

* Repository validation
* Service layer logic
* Security configuration
* Form validation

---

## Troubleshooting

**MySQL Connection Issues**

* Ensure MySQL is running
* Verify credentials

**Port Conflict**

```properties
server.port=8081
```

**White Label Error**

* Check logs
* Ensure DB tables are created

---

## Contributing

```bash
git checkout -b feature/your-feature
git commit -m "Add feature"
git push origin feature/your-feature
```

Open a pull request.

---

## License

MIT License

---

## Author

Vansh Agarwal

