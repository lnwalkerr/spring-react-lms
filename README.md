# Spring React LMS - Learning Management System

A comprehensive Learning Management System built with Spring Boot backend and React frontend, featuring role-based access control for Admin, Mentors, and Students.

## 🚀 Features

### User Management
- **Multi-role Authentication**: Admin, Mentor, and Student roles
- **JWT-based Security**: Secure authentication and authorization
- **Profile Management**: User registration and profile updates

### Course Management
- **Course Creation**: Mentors can create and manage courses
- **Course Sections**: Organize courses into sections and topics
- **Media Support**: Video streaming and document downloads
- **Category Organization**: Categorize courses for easy navigation

### Learning Experience
- **Course Enrollment**: Students can purchase and enroll in courses
- **Progress Tracking**: Track learning progress through course sections
- **Dashboard Analytics**: Mentor dashboard with revenue and enrollment metrics
- **File Downloads**: Download course notes and materials

### Administrative Features
- **User Management**: Admin can manage all users and roles
- **Category Management**: Create and manage course categories
- **System Monitoring**: Comprehensive admin controls

## 🛠️ Tech Stack

### Backend
- **Java 17**
- **Spring Boot 3.3.1**
- **Spring Security** (JWT Authentication)
- **Spring Data JPA** (MySQL Database)
- **Maven** (Build Tool)
- **Swagger/OpenAPI** (API Documentation)
- **OpenPDF** (Document Generation)

### Frontend
- **React 18**
- **React Router DOM** (Navigation)
- **React Bootstrap** (UI Components)
- **Axios** (HTTP Client)
- **React Toastify** (Notifications)

## 📋 Prerequisites

- Java 17 or higher
- Node.js 16 or higher
- MySQL 8.0 or higher
- Maven 3.6 or higher

## 🔧 Installation & Setup

### Backend Setup
```bash
cd lms-backend-master
mvn clean install
# Configure database in application.properties
mvn spring-boot:run
```

### Frontend Setup
```bash
cd lms-frontend-master
npm install
npm start
```

## 📖 API Documentation

Once the backend is running, visit:
- **Swagger UI**: `http://localhost:8080/swagger-ui.html`
- **API Docs**: `http://localhost:8080/v3/api-docs`

## 🗄️ Database Configuration

Update `lms-backend-master/src/main/resources/application.properties`:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/lms_db
spring.datasource.username=your_username
spring.datasource.password=your_password
spring.jpa.hibernate.ddl-auto=update
```

## 🎯 Usage

1. **Admin Login**: Access admin panel for system management
2. **Mentor Registration**: Create courses, sections, and track earnings
3. **Student Enrollment**: Browse courses, enroll, and track progress
4. **Course Management**: Upload videos, documents, and organize content

## 📁 Project Structure

```
spring-react-lms/
├── lms-backend-master/          # Spring Boot Backend
│   ├── src/main/java/com/lms/   # Source Code
│   ├── src/main/resources/      # Configuration Files
│   └── pom.xml                  # Maven Dependencies
├── lms-frontend-master/         # React Frontend
│   ├── src/                     # React Components
│   ├── public/                  # Static Assets
│   └── package.json             # Dependencies
└── README.md                    # Project Documentation
```

## 🔐 Default Credentials

- **Admin**: demo.admin2@demo.com / 123456
- **Mentor**: Register as new mentor
- **Student**: Register as new student

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Push to the branch
5. Open a Pull Request

## 📝 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 📧 Contact

For questions or support, please open an issue in this repository.

---

**Happy Learning! 📚**
