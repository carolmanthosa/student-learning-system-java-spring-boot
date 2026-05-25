# 📚 Student Learning System — React + Java Spring Boot

A full-stack Student Learning Management System. The front end was built with **React** and the back end was originally developed in **NestJS**, then migrated to **Java Spring Boot** as part of exploring and learning the Spring Boot ecosystem.

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| **Front End** | React, JavaScript, CSS |
| **Back End** | Java, Spring Boot |
| **Security** | Spring Security |
| **Database** | MySQL |
| **ORM** | Spring Data JPA / Hibernate |
| **Build Tool** | Maven |

---

## ⚙️ Project Setup

### Prerequisites

- Java 17+
- Node.js & npm
- MySQL

### Back-End Setup

1. **Clone the repository**
```bash
git clone https://github.com/carolmanthosa/student-learning-system-java-spring-boot.git
cd student-learning-system-java-spring-boot
```

2. **Create the database**
```sql
CREATE DATABASE student_learning_db;
```

3. **Configure `src/main/resources/application.properties`**
```properties
spring.datasource.url=jdbc:mysql://localhost:3306/student_learning_db
spring.datasource.username=your_username
spring.datasource.password=your_password
spring.jpa.hibernate.ddl-auto=update
```

4. **Run the back end**
```bash
./mvnw spring-boot:run
```

API runs at `http://localhost:8080`

### Front-End Setup

1. **Navigate to the frontend folder**
```bash
cd frontend
```

2. **Install dependencies**
```bash
npm install
```

3. **Start the React app**
```bash
npm start
```

App runs at `http://localhost:3000`

---

## 🔗 API Endpoints

### Auth
| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/auth/register` | Register a new user |
| POST | `/api/auth/login` | Login |

### Courses
| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/courses` | Get all courses |
| POST | `/api/courses` | Create a course |
| PUT | `/api/courses/{id}` | Update a course |
| DELETE | `/api/courses/{id}` | Delete a course |

### Enrollments
| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/enrollments` | Enroll a student |
| DELETE | `/api/enrollments/{id}` | Unenroll a student |
| GET | `/api/enrollments/student/{id}` | Get student enrollments |

### Grades
| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/grades` | Assign a grade |
| GET | `/api/grades/student/{id}` | Get student grades |
| PUT | `/api/grades/{id}` | Update a grade |

---

## 👤 Author

- **carolmanthosa** — [github.com/carolmanthosa](https://github.com/carolmanthosa)



