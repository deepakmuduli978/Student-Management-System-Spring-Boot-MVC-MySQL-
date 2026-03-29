# 🎓 Student Management System (Spring Boot - MVC + MySQL)

## 🚀 Introduction

This is a **Student Management System** built using **Spring Boot** following the **MVC (Model-View-Controller) architecture** with **MySQL database integration**.

This project is part of my learning journey to understand:

* How backend systems work
* How to build REST APIs
* How to connect Spring Boot with a database

---

## 🧠 Key Concepts Learned

* MVC Architecture (Controller, Service, Repository, Model)
* REST API development
* Spring Data JPA & Hibernate
* MySQL database integration

---

## 🏗️ Project Architecture (MVC)

### 📌 Controller

Handles HTTP requests and responses
➡️ `StudentController.java`

### 📌 Service

Contains business logic
➡️ `StudentService.java`

### 📌 Repository

Handles database operations using JPA
➡️ `StudentRepository.java`

### 📌 Model

Represents the database entity
➡️ `Student.java`

---

## 📂 Project Structure

```id="5xg64j"
src/main/java/com/demo/studentapp
│── controller
│   └── StudentController.java
│── model
│   └── Student.java
│── repository
│   └── StudentRepository.java
│── service
│   └── StudentService.java
│── StudentappApplication.java
```

---

## ⚙️ Technologies Used

* ☕ Java
* 🌱 Spring Boot
* 🗄️ MySQL
* 🔗 Spring Data JPA
* 📦 Maven

---

## 🗄️ Database Configuration

```properties id="pm0xv2"
spring.application.name=studentapp
spring.datasource.url=jdbc:mysql://localhost:3306/student_db
spring.datasource.username=root
spring.datasource.password=your_password
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
```

---

### 📌 Database Setup

1. Open MySQL
2. Create database:

```sql id="33tq6u"
CREATE DATABASE student_db;
```

3. Run the Spring Boot application
   👉 Tables will be created automatically

---

## ✨ Features

* ✅ Get all students
* ✅ Get student by ID
* ✅ Add new student
* ✅ Delete student
* ✅ Data stored in MySQL database

---

## 📌 API Endpoints

### 🔹 Get All Students

* **Method:** GET
* **URL:** `/student`

---

### 🔹 Get Student by ID

* **Method:** GET
* **URL:** `/student/{id}`

---

### 🔹 Add Student

* **Method:** POST
* **URL:** `/student`
* **Body:**

```json id="25oylt"
{
  "id": 1,
  "name": "Rahul",
  "course": "Java"
}
```

---

### 🔹 Delete Student

* **Method:** DELETE
* **URL:** `/student/{id}`

---

## ▶️ How to Run the Project

1. Clone the repository

```bash id="wn6t05"
git clone <your-repo-link>
```

2. Open in IDE (IntelliJ / VS Code)

3. Configure MySQL in `application.properties`

4. Run:

```bash id="rxtbnm"
StudentappApplication.java
```

5. Access API:

```bash id="s8vdfu"
http://localhost:8080/student
```

---

## 🧪 Testing APIs

* Browser → For GET requests
* Use API tool like Postman → For POST & DELETE

---

## 🔮 Future Enhancements

* 🔄 Add Update API (PUT)
* ✅ Add validation & exception handling
* 🔐 Add authentication (Spring Security)
* 🌐 Build frontend (React / Angular)

---

## ⚠️ Security Note

Do NOT expose your database password in GitHub.
Always replace with:

```properties id="n8x4g1"
spring.datasource.password=your_password
```

---

## 🙌 Conclusion

This project helped me understand how to build a **real-world backend application using Spring Boot, MVC architecture, and MySQL**.
It serves as a strong foundation for developing scalable web applications.

---

## 👨‍💻 Author

**Deepak Muduli**
*java backend developer*

---
