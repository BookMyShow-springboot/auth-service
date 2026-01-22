# 🔐 Auth Service – DL Asset Track

Authentication and Authorization microservice for the **DL Asset Track Logistics Platform**.
This service is responsible for **user registration, login, JWT token generation, and token validation**.

---

## 📌 Overview

The **Auth Service** acts as the **security backbone** of the platform.
It handles identity verification and issues **JWT tokens** that are later validated by the **API Gateway** and downstream microservices.

> ⚠️ This service does **NOT** store business or profile data.
> It only manages **credentials, roles, and authentication logic**.

---

## 🧠 Responsibilities

* User registration
* User login (email + password)
* Password encryption using BCrypt
* JWT token generation
* JWT token validation
* Role management (USER, ADMIN, etc.)
* Stateless authentication (no sessions)

---

## 🏗️ High-Level Architecture

![Image](https://miro.medium.com/v2/resize%3Afit%3A2000/1%2AEmSulWumywk8w1dol4rpLA.jpeg)

![Image](https://bs-uploads.toptal.io/blackfish-uploads/uploaded_file/file/412345/image-1602672495860.085-952930c83f53503d7e84d1371bec3775.png)

![Image](https://www.xoriant.com/sites/default/files/uploads/2018/08/JWT-Authentication.png)

---

## 🛠️ Tech Stack

| Layer            | Technology                  |
| ---------------- | --------------------------- |
| Language         | Java 21                     |
| Framework        | Spring Boot 4.0.1           |
| Security         | Spring Security 7           |
| Authentication   | JWT (jjwt)                  |
| Database         | MySQL                       |
| ORM              | Spring Data JPA (Hibernate) |
| Password Hashing | BCrypt                      |

---

## 📂 Project Structure

```text
auth-service
├── controller
│   └── AuthController.java
├── service
│   └── AuthService.java
├── repository
│   ├── UserRepository.java
│   └── RoleRepository.java
├── entity
│   ├── User.java
│   └── Role.java
├── dto
│   ├── RegisterRequest.java
│   └── LoginRequest.java
├── security
│   ├── SecurityConfig.java
│   ├── JwtUtil.java
│   ├── JwtAuthenticationFilter.java
│   └── CustomUserDetailsService.java
└── AuthServiceApplication.java
```

---

## 🗄️ Database Schema

### `users`

| Column     | Type             |
| ---------- | ---------------- |
| id         | BIGINT           |
| email      | VARCHAR (UNIQUE) |
| password   | VARCHAR          |
| enabled    | BOOLEAN          |
| created_at | TIMESTAMP        |

### `roles`

| Column | Type             |
| ------ | ---------------- |
| id     | BIGINT           |
| name   | VARCHAR (UNIQUE) |

### `user_roles`

| Column  | Type   |
| ------- | ------ |
| user_id | BIGINT |
| role_id | BIGINT |

---

## 🔑 API Endpoints

### 🔹 Register User

```
POST /auth/register
```

**Request**

```json
{
  "email": "test@example.com",
  "password": "password123"
}
```

**Response**

```
201 Created
User registered successfully
```

---

### 🔹 Login User

```
POST /auth/login
```

**Request**

```json
{
  "email": "test@example.com",
  "password": "password123"
}
```

**Response**

```text
<JWT_TOKEN>
```

---

### 🔹 Validate Token (Used by API Gateway)

```
GET /auth/validate
```

**Header**

```
Authorization: Bearer <JWT_TOKEN>
```

**Response**

```json
true
```

---

## 🔐 JWT Details

* Algorithm: **HS256**
* Stateless authentication
* Token contains:

    * `sub` → user email
    * `iat` → issued time
    * `exp` → expiry time

### JWT Configuration (`application.yml`)

```yaml
jwt:
  secret: dl-asset-track-secret-key-very-secure
  expiration-ms: 3600000
```

---

## 🚦 Security Design

* Stateless authentication (no sessions)
* JWT validated on every request
* Passwords never stored in plain text
* Authentication logic isolated from business services
* Ready for API Gateway integration

---

## 🧪 Running Locally

### 1️⃣ Create Database

```sql
CREATE DATABASE dl_auth_db;
```

### 2️⃣ Update `application.yml`

```yaml
spring:
  datasource:
    url: jdbc:mysql://localhost:3306/dl_auth_db
    username: root
    password: root
```

### 3️⃣ Run Application

```bash
mvn clean install
mvn spring-boot:run
```

App runs on:

```
http://localhost:8081
```

---

## 📈 Future Enhancements

* Refresh token support
* Role-based authorization (`@PreAuthorize`)
* OAuth2 / OpenID Connect
* Token revocation (Redis / blacklist)
* Public key JWT validation for gateway

---

## 👨‍💻 Author

**Ashish Tripathi**
Java Backend Engineer
Spring Boot • Microservices • Security • Kafka

---

## ⭐ Notes

This service is designed following **enterprise microservice best practices**:

* Clear separation of concerns
* Security-first design
* Gateway-friendly authentication
* Interview-ready architecture

---
