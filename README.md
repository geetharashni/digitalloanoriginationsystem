# Digital Loan Origination System

## Overview

The Digital Loan Origination System is a full-stack web application that streamlines the end-to-end loan application process. It enables customers to securely submit loan applications, upload supporting documents, and track application status, while providing loan officers with the tools to review, verify, and manage applications efficiently.

The application is built using Spring Boot for the backend and React with Vite for the frontend, following a RESTful architecture with secure authentication and database integration.

---

## Features

- User registration and authentication
- Secure login using Spring Security
- Loan application submission
- Document upload and management
- Loan application tracking
- Loan officer dashboard
- Application review and approval workflow
- Audit logging
- Credit bureau integration (Mock Bureau)
- RESTful API architecture

---

## Technology Stack

### Frontend

- React
- Vite
- React Router
- Axios
- Tailwind CSS

### Backend

- Java 17
- Spring Boot
- Spring Security
- Spring Data JPA
- Hibernate
- Maven

### Database

- PostgreSQL

### DevOps

- Docker
- Docker Compose

---

## Project Structure

```text
digitalloanoriginationsystem/
│
├── backend/
│   └── application/
│       ├── src/
│       ├── Dockerfile
│       └── pom.xml
│
├── frontend/
│   ├── public/
│   ├── src/
│   ├── package.json
│   └── vite.config.js
│
└── docker-compose.yml
```

---

## Backend Modules

- Authentication
- Loan Application Management
- Document Management
- Audit Logging
- Officer Management
- Credit Bureau Integration
- Security Configuration

---

## Security Features

- Spring Security
- JWT-based Authentication
- Password Encryption
- Protected REST APIs
- Request Validation
- Secure Database Access

---

## API Capabilities

The backend exposes REST APIs for:

- User Registration
- User Login
- Loan Application Submission
- Loan Status Retrieval
- Document Upload
- Loan Officer Operations
- Audit Log Management

---

## Installation

### Clone the Repository

```bash
git clone https://github.com/geetharashni/digitalloanoriginationsystem.git
```

### Backend

```bash
cd backend/application
mvn clean install
mvn spring-boot:run
```

### Frontend

```bash
cd frontend
npm install
npm run dev
```

---

## Running with Docker

```bash
docker-compose up --build
```

---

## Learning Outcomes

Through this project, I gained practical experience in:

- Full Stack Web Development
- REST API Development
- Spring Boot Application Development
- React Frontend Development
- JWT Authentication
- Database Design using PostgreSQL
- Docker Containerization
- Secure Application Development
- Client-Server Architecture

---

## Future Enhancements

- Email notifications
- Loan eligibility prediction
- Credit score integration
- Admin dashboard
- Role-based access control
- Report generation
- Cloud deployment
- CI/CD pipeline integration



## License

This project is intended for educational and learning purposes.
