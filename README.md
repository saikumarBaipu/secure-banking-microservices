
# Secure Banking Microservices System

A production-style **banking application** built using **Spring Boot Microservices architecture**, focusing on security, scalability, and cloud-ready deployment.

This project demonstrates real-world backend engineering practices such as API Gateway, Service Discovery, JWT-based authentication, and transactional data handling.

---

##  Features

- User Registration & Authentication (JWT-based)
- Account Management (Create, View Balance)
- Fund Transfer between Accounts
- Transaction History Tracking
- API Gateway for centralized routing
- Service Discovery using Eureka
- Secure REST APIs
- Microservices-based architecture
- Cloud & Docker ready

---

##  Microservices Overview

- **auth-service** – User authentication & JWT token generation
- **account-service** – Account creation & balance management
- **transaction-service** – Fund transfer & transaction records
- **api-gateway** – Central entry point for all services
- **discovery-server** – Service registry (Eureka)

---

## Tech Stack

### Backend
- Java 8+
- Spring Boot
- Spring Security (JWT)
- Spring Cloud (Eureka, Gateway)
- Hibernate / JPA

### Database
- MySQL

### DevOps & Cloud
- Docker
- Docker Compose
- AWS (EC2 – deployment ready)

### Tools
- Maven
- Git
- Postman

---

##  Architecture

Microservices Architecture with:
- Centralized API Gateway
- Independent service deployments
- Secure inter-service communication
- Database-per-service approach

---

##  How to Run Locally

### Prerequisites
- Java 8+
- Maven
- MySQL
- Docker (optional)

### Steps
```bash
# Clone repository
git clone https://github.com/saikumarBaipu/secure-banking-microservices.git

# Navigate to project
cd secure-banking-microservices

# Start discovery server first
# Then start other services
