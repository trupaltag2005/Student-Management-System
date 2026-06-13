# Student Management System

A full-stack Student Management System built using Spring Boot, MySQL, HTML, CSS, and JavaScript.

## Features

- Add Student
- View Students
- Update Student
- Delete Student
- REST API Integration
- MySQL Database Storage
- Responsive UI

## Technologies Used

### Backend
- Java
- Spring Boot
- Spring Data JPA
- MySQL

### Frontend
- HTML5
- CSS3
- JavaScript

## Project Structure

src
├── controller
├── service
├── repository
├── model
├── exception
└── resources

## Database Configuration

Update application.properties:

spring.datasource.url=jdbc:mysql://localhost:3306/student_db
spring.datasource.username=root
spring.datasource.password=your_password

## Run Project

mvn clean install
mvn spring-boot:run

Open:
http://localhost:8081

## Author

Trupal Tagade
