# 📚 Student Management API

A simple and efficient Student Management REST API built using **Spring Boot**, **Spring Data JPA**, **Hibernate**, and **MySQL**. This project demonstrates CRUD (Create, Read, Update, Delete) operations for managing student records.

---

## 🚀 Features

- ➕ Add a new student
- 📄 View all students
- 🔍 Get student details by ID
- ✏️ Update student information
- ❌ Delete a student
- 💾 MySQL database integration
- 🌐 RESTful APIs
- ⚡ Spring Boot framework

---

## 🛠️ Tech Stack

- Java 21
- Spring Boot
- Spring Data JPA
- Hibernate
- MySQL
- Maven
- Eclipse IDE
- Postman

---

## 📁 Project Structure

```
Student_Management_Api_Project
│
├── src
│   ├── main
│   │   ├── java
│   │   │   └── student.management.api
│   │   │       ├── controller
│   │   │       ├── entity
│   │   │       ├── repository
│   │   │       ├── service
│   │   │       └── StudentManagementApiProjectApplication.java
│   │   │
│   │   └── resources
│   │       └── application.properties
│
├── pom.xml
└── README.md
```

---

## 🗄️ Database Configuration

Update the `application.properties` file with your MySQL credentials.

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/studentdb
spring.datasource.username=root
spring.datasource.password=your_password

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
```

---

## ▶️ Running the Project

### 1. Clone the repository

```bash
git clone https://github.com/your-username/Student_Management_Api_Project.git
```

### 2. Open the project

Import it into Eclipse or Spring Tool Suite as a Maven project.

### 3. Create the database

```sql
CREATE DATABASE studentdb;
```

### 4. Run the application

Run:

```
StudentManagementApiProjectApplication.java
```

The application will start at:

```
http://localhost:8080
```

---

## 📬 API Endpoints

| Method | Endpoint | Description |
|---------|----------|-------------|
| POST | `/api/students` | Add Student |
| GET | `/api/students` | Get All Students |
| GET | `/api/students/{id}` | Get Student by ID |
| PUT | `/api/students/{id}` | Update Student |
| DELETE | `/api/students/{id}` | Delete Student |

---

## 📷 Testing

Use **Postman** to test all REST API endpoints.

Example JSON:

```json
{
  "name": "Abhishek Tiwari",
  "email": "abhishek@gmail.com",
  "course": "Computer Engineering"
}
```

---

## 📌 Future Enhancements

- Input Validation
- Exception Handling
- Swagger/OpenAPI Documentation
- Spring Security & JWT Authentication
- Pagination and Sorting
- Docker Support

---

## 👨‍💻 Author

**Abhishek Tiwari**

- Java Developer
- Spring Boot Enthusiast


---

## ⭐ Support

If you found this project useful, please give it a ⭐ on GitHub!
