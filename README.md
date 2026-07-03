# SmartCampus 🎓
An AI-powered campus management system for Students, Faculty, and Admins — built with Spring Boot.


---

## Tech Stack

| Layer | Tech |
|---|---|
| Backend | Java 17, Spring Boot 4.0.3 |
| Security | Spring Security + JWT (JJWT 0.11.5) |
| Database | MySQL 8+ |
| ORM | Spring Data JDBC |
| Templating | Thymeleaf |
| AI | Ollama (TinyLlama) — runs locally |
| Email | Spring Mail (Gmail SMTP) |
| Build | Maven |
| Utilities | Lombok, Jackson |

---

## Features

- 🔐 Captcha-protected login with JWT auth (HttpOnly cookie)
- 👤 Three roles — Admin, Faculty, Student
- 📋 QR-based attendance system with geolocation validation
- 📊 Grade management and semester results
- 🗓️ Timetable management
- 🤖 On-device AI — notes, doubt solver, summarizer, MCQ generator
- 💬 Rule-based campus chatbot
- 📧 Auto email credentials on registration

---

## Workflow

```
User → Login (Captcha → JWT Cookie)
         ↓
   Role-based Redirect
    ├── Admin    → Manage departments, subjects, faculty, timetable
    ├── Faculty  → Start QR session → Students scan → Mark attendance
    │              Upload grades per subject/semester
    └── Student  → View timetable, grades, attendance records
         ↓
   AI Assistant (all roles)
    └── Text → Ollama (TinyLlama) → Notes / Summary / MCQ / Chat
```

---

## Project Structure

```
src/main/java/com/smart/
├── config/        # JWT, Security, Email, Captcha
├── controller/    # Login, Admin, Faculty, Student, Attendance, AI
├── model/         # Student, Faculty, Grade, Timetable, etc.
├── service/       # Interfaces
└── serviceImpl/   # Business logic + Ollama AI client

src/main/resources/
├── templates/     # Thymeleaf HTML (admin / faculty / student)
└── static/css/    # Stylesheet
```

---

## Database Tables

| Table | Purpose |
|---|---|
| `users` | Credentials + role |
| `student_details` | Student profiles |
| `faculty_details` | Faculty profiles |
| `department_master` | Departments |
| `subject_master` | Subjects |
| `timetable` | Class schedule |
| `student_grades` | Grades per subject/semester |
| `attendance_session` | QR session metadata |
| `attendance` | Per-student attendance records |
| `chatbot_knowledge` | Q&A for campus chatbot |

---

## Setup

### Prerequisites
- Java 17+
- MySQL 8+
- Maven
- [Ollama](https://ollama.com/download) with TinyLlama

### Steps

```bash
# 1. Clone the repo
git clone https://github.com/Mayurakhidixit1/SmartCampus.git
cd SmartCampus

# 2. Create the database
mysql -u root -p
CREATE DATABASE smartcampus;

# 3. Run the SQL schema
# Copy and run everything from sql.md in your MySQL client

# 4. Create application.properties under src/main/resources/ and add:
spring.application.name=SmartCampus
server.port=8080
server.address=0.0.0.0
spring.datasource.url=jdbc:mysql://localhost:3306/smartcampus?createDatabaseIfNotExist=true
spring.datasource.username=YOUR_DB_USERNAME
spring.datasource.password=YOUR_DB_PASSWORD
spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver
spring.thymeleaf.prefix=classpath:/templates/
spring.thymeleaf.suffix=.html
spring.thymeleaf.cache=false
spring.thymeleaf.mode=HTML
spring.mail.host=smtp.gmail.com
spring.mail.port=587
spring.mail.username=YOUR_EMAIL@gmail.com
spring.mail.password=YOUR_GMAIL_APP_PASSWORD
spring.mail.properties.mail.smtp.auth=true
spring.mail.properties.mail.smtp.starttls.enable=true

# 5. Start Ollama
ollama pull tinyllama
ollama run tinyllama

# 6. Run the app
./mvnw spring-boot:run
```

App runs at → **http://localhost:8080**

Default admin login → username: `admin` | password: `Admin@123`

---

## API Overview

| Role | Base Path |
|---|---|
| Public | `/login`, `/studentregister`, `/facultyregister` |
| Admin | `/admin/**` |
| Faculty | `/faculty/**`, `/attendance/**` |
| Student | `/student/**` |
| AI | `/api/ai/notes`, `/api/ai/doubt`, `/api/ai/summary`, `/api/ai/mcq`, `/api/ai/chat` |
| Chatbot | `/api/chatbot/ask` |

---

## ⚠️ Note
`application.properties` is excluded from this repo via `.gitignore` to protect credentials.
Use the configuration template in Step 4 above to set it up locally.
