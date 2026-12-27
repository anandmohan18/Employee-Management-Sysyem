# Employee Management System

A RESTful Employee Management System developed using **Java, Spring Boot, Spring Data JPA, Hibernate, and MySQL**. This project allows users to perform CRUD (Create, Read, Update, Delete) operations to manage employee records.

## 🚀 Technologies Used

- Java 21
- Spring Boot 4.2.0
- Spring Data JPA
- Hibernate
- MySQL
- Maven
- REST APIs
- Postman
- VS Code

## ✨ Features

- Add a new employee
- View all employees
- View employee details by ID
- Update employee information
- Delete employee records
- Automatically generated employee IDs
- Database integration using Spring Data JPA

## 📂 Project Structure

```text
employee-management/
│
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/example/employee_management/
│   │   │       │
│   │   │       ├── controller/
│   │   │       │   └── EmployeeController.java
│   │   │       │
│   │   │       ├── entity/
│   │   │       │   └── Employee.java
│   │   │       │
│   │   │       ├── repository/
│   │   │       │   └── EmployeeRepository.java
│   │   │       │
│   │   │       ├── service/
│   │   │       │   └── EmployeeService.java
│   │   │       │
│   │   │       └── EmployeeManagementApplication.java
│   │   │
│   │   └── resources/
│   │       └── application.properties
│   │
│   └── test/
│
├── pom.xml
└── README.md
```

## ⚙️ Prerequisites

Make sure you have installed:

- Java JDK 21
- Maven
- MySQL Server
- Postman (for API testing)
- VS Code or IntelliJ IDEA

## 🛠️ Installation and Setup

### 1. Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### 2. Navigate to the Project Directory

```bash
cd employee-management
```

### 3. Configure MySQL Database

Create a database in MySQL:

```sql
CREATE DATABASE employee_db;
```

### 4. Configure application.properties

Open `src/main/resources/application.properties` and add:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/employee_db
spring.datasource.username=root
spring.datasource.password=YOUR_MYSQL_PASSWORD

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.MySQLDialect

server.port=8080
```

Replace `YOUR_MYSQL_PASSWORD` with your actual MySQL password.

### 5. Run the Application

Using Maven Wrapper on Windows:

```powershell
.\mvnw.cmd spring-boot:run
```

Or using Maven:

```bash
mvn spring-boot:run
```

The application will start at:

```text
http://localhost:8080
```

## 🔗 REST API Endpoints

Base URL:

```text
http://localhost:8080/api/employee
```

| HTTP Method | Endpoint | Description |
|---|---|---|
| POST | `/api/employee` | Add a new employee |
| GET | `/api/employee` | Get all employees |
| GET | `/api/employee/{id}` | Get employee by ID |
| PUT | `/api/employee/{id}` | Update employee |
| DELETE | `/api/employee/{id}` | Delete employee |

## 📝 API Testing

You can test all REST API endpoints using Postman.

### 1. Add Employee

**POST** `/api/employee`

Request Body (JSON):

```json
{
    "name": "Rahul Sharma",
    "email": "rahul@gmail.com",
    "department": "IT",
    "salary": 50000
}
```

### 2. Get All Employees

**GET** `/api/employee`

### 3. Get Employee By ID

**GET** `/api/employee/1`

### 4. Update Employee

**PUT** `/api/employee/1`

Request Body (JSON):

```json
{
    "name": "Rahul Sharma",
    "email": "rahul.sharma@gmail.com",
    "department": "Development",
    "salary": 60000
}
```

### 5. Delete Employee

**DELETE** `/api/employee/1`

## 🏗️ Architecture

This project follows a three-layer architecture:

1. **Controller Layer:** Handles incoming HTTP requests and returns API responses.
2. **Service Layer:** Contains business logic and processes employee operations.
3. **Repository Layer:** Interacts with the MySQL database using Spring Data JPA.

The Employee entity represents the employee table in the database.

## 🎯 Learning Outcomes

- Understanding Java and Spring Boot fundamentals.
- Building RESTful APIs.
- Implementing CRUD operations.
- Working with Spring Data JPA and Hibernate.
- Connecting Spring Boot applications with MySQL.
- Understanding layered architecture and dependency injection.
- Testing REST APIs using Postman.

## 👨‍💻 Author

**Anandmohan Jiledar Kanojia**

---

⭐ If you find this project useful, feel free to star the repository!
