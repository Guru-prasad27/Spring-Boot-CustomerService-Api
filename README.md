![Java](https://img.shields.io/badge/Java-17-orange)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-4.x-brightgreen)
![Maven](https://img.shields.io/badge/Maven-Build-blue)
![H2 Database](https://img.shields.io/badge/Database-H2-lightgrey)
![License](https://img.shields.io/badge/License-MIT-green)

# Customer Service Microservice

A Spring Boot-based Customer Service microservice that manages customer information and communicates with the Product Service using RestTemplate.

## 📌 Features

- Create Customer
- Retrieve Customer Details
- Communicate with Product Service API
- Spring Data JPA Integration
- H2 In-Memory Database
- RESTful APIs
- Maven Build Tool

## 🛠️ Tech Stack

- Java 17
- Spring Boot 4.x
- Spring Web
- Spring Data JPA
- H2 Database
- Maven
- RestTemplate
- Lombok

## 📂 Project Structure

```
CustomerService
│── controller
│── service
│── repository
│── model
│── config
│── application.properties
└── pom.xml
```

## ⚙️ Dependencies

- Spring Boot Starter Web
- Spring Boot Starter Data JPA
- H2 Database
- Lombok
- Spring Boot Starter Test

## 🚀 Getting Started

### Clone the Repository

```bash
git clone https://github.com/<your-username>/CustomerService.git
```

### Navigate to the Project

```bash
cd CustomerService
```

### Build the Project

```bash
mvn clean install
```

### Run the Application

```bash
mvn spring-boot:run
```

The application will start on:

```
http://localhost:8080
```

---

## 🗄️ H2 Database

Access the H2 Console:

```
http://localhost:8080/h2-console
```

Example Configuration

| Property | Value |
|----------|-------|
| JDBC URL | jdbc:h2:mem:customerdb |
| Username | sa |
| Password | (leave empty) |

---

## 📡 Sample REST APIs

### Create Customer

```
POST /customers
```

### Get All Customers

```
GET /customers
```

### Get Customer By ID

```
GET /customers/{id}
```

---

## 🔗 Microservice Communication

This project uses **RestTemplate** to communicate with the Product Service.

Example Flow

```
Client
   │
   ▼
Customer Service
   │
RestTemplate
   │
   ▼
Product Service
```

---

## 📦 Future Improvements

- API Gateway
- Service Registry (Eureka)
- OpenFeign Client
- MySQL Database
- Spring Security
- Docker
- Kubernetes
- Circuit Breaker (Resilience4j)

---

## 👨‍💻 Author

**Guru**

BE Computer Science Engineering Student

---

## 📄 License

This project is created for learning Spring Boot Microservices and educational purposes.
