# 🍽️ ServeSmart — Digital Mess Management System

ServeSmart is a modern, digital mess and canteen management system designed to streamline meal bookings, menu publication, and real-time meal verification. Built with **Spring Boot**, **Java 21**, and a lightweight static frontend, ServeSmart uses automated QR code generation and email dispatch to replace manual paper coupon systems.

---

## 🌟 Key Features

### 👨‍🎓 1. Student Portal
*   **Meal Booking:** Book lunch, dinner, or both for the current day.
*   **Automated QR Codes:** Every booking generates a unique, secure 8-character ID encoded into a QR code.
*   **Email Confirmation:** Receives the booking details and the QR code directly via email as a PNG attachment.
*   **Booking History:** View a dashboard of past bookings and their verification status (Opted, Not Opted, Verified).

### 🧑‍🍳 2. Mess In-Charge Portal
*   **Menu Publication:** Post the daily menu description for Lunch and Dinner.
*   **Real-time Count:** View all registered bookings for the current day to manage ingredient preparation.
*   **QR Code Verification:** Scan or input the unique booking ID to check students in. Instantly updates the database to prevent duplicate claims.

### 🔑 3. Administrator Portal
*   **User Management:** Add, update, view, and delete user accounts (Students, Mess In-Charges, Admins).
*   **Bulk Student Import:** Upload an Excel spreadsheet (`.xlsx`) to register hundreds of students instantly.

---

## 🛠️ Tech Stack

*   **Backend Framework:** Spring Boot 3.4.2 (Java 21)
*   **Data Persistence:** Spring Data JPA & Hibernate
*   **Database:** MySQL
*   **Frontend:** Vanilla HTML5, CSS3, and JavaScript (SPA architecture hosted in static resources)
*   **QR Code Engine:** Google ZXing (Core & Java SE integration)
*   **Excel Parsing:** Apache POI (OOXML)
*   **Notifications:** Spring Boot Starter Mail (SMTP Integration)
*   **Build Tool:** Maven

---

## 📂 Project Structure

```text
ServeSmart/
├── src/
│   ├── main/
│   │   ├── java/com/mypackage/servesmart/
│   │   │   ├── controller/      # REST API Controllers (Auth, Student, Mess, Admin)
│   │   │   ├── dto/             # Data Transfer Objects (LoginRequest, BookingRequest, etc.)
│   │   │   ├── model/           # JPA Entities (User, Booking, MealDetails, Role)
│   │   │   ├── repository/      # Spring Data Repositories
│   │   │   ├── service/         # Business Logic (Email, QR Code, Admin, Student)
│   │   │   └── utils/           # Utility classes (QR Code Generator)
│   │   └── resources/
│   │       ├── static/          # Web frontend (HTML, CSS, JS)
│   │       └── application.properties # Main application configuration
├── pom.xml                      # Maven dependencies configuration
└── mvnw / mvnw.cmd              # Maven wrapper scripts
```

---

## ⚙️ Setup and Installation

### Prerequites
*   **Java Development Kit (JDK) 21** or higher.
*   **MySQL Server** running locally or in the cloud.
*   **SMTP Mail Server** credentials (e.g., Gmail App Password) to send QR emails.

### 1. Database Setup
Create a MySQL database named `servesmart`:
```sql
CREATE DATABASE servesmart;
```

### 2. Configuration
Edit the database and SMTP credentials in `src/main/resources/application.properties`:
```properties
# Database Configuration
spring.datasource.url=jdbc:mysql://localhost:3306/servesmart?createDatabaseIfNotExist=true&useSSL=false&serverTimezone=UTC
spring.datasource.username=YOUR_MYSQL_USERNAME
spring.datasource.password=YOUR_MYSQL_PASSWORD

# Mail Configuration
spring.mail.host=smtp.gmail.com
spring.mail.port=587
spring.mail.username=YOUR_SMTP_EMAIL@gmail.com
spring.mail.password=YOUR_SMTP_APP_PASSWORD
```

### 3. Build & Run
Run the Spring Boot application using Maven:
```bash
# On Windows
./mvnw.cmd spring-boot:run

# On Linux/macOS
./mvnw spring-boot:run
```

Once running, navigate to `http://localhost:8080/landing.html` in your browser.

---

## 📡 API Reference

### 🔐 Authentication
*   `POST /api/auth/login` - Authenticate a user and redirect based on role.

### 👨‍🎓 Student Endpoints
*   `POST /api/student/book-meal` - Book lunch/dinner and send QR email.
*   `GET /api/student/past-bookings/{userId}` - Retrieve past bookings for a user.

### 🧑‍🍳 Mess In-Charge Endpoints
*   `POST /api/mess/post-meal` - Publish today's meal description.
*   `GET /api/mess/today-bookings` - Fetch list of today's bookings.
*   `POST /api/mess/verify-qr?bookingId={id}` - Verify a student's QR code.

### 🔑 Admin Endpoints
*   `GET /api/admin/users` - Retrieve all users.
*   `POST /api/admin/users` - Create a user.
*   `PUT /api/admin/users/{id}` - Update a user.
*   `DELETE /api/admin/users/{id}` - Remove a user.
*   `POST /api/admin/upload-students` - Bulk upload students via Excel sheet.

---

## 📄 License
This project is open-source and licensed under the MIT License.
