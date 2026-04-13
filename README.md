# 🚀 Quantity Measurement Microservices System

A scalable **Spring Boot Microservices-based application** for performing quantity operations such as **conversion, comparison, arithmetic operations, and history tracking**, with secure authentication using **JWT and OAuth2 (Google)**.

---

## 🧩 Architecture Overview

This project follows a **Microservices Architecture** pattern by decomposing a monolithic system into independently deployable services.

### 🔹 Services

| Service                         | Description                                                |
| ------------------------------- | ---------------------------------------------------------- |
| **Auth Service**                | Handles authentication, JWT generation, OAuth2 login       |
| **Quantity Service**            | Handles core business logic (convert, compare, operations) |
| **API Gateway**                 | Entry point for routing and security                       |
| **Service Registry (Optional)** | Eureka server for service discovery                        |

---

## Project Structure

```
quantity-measurement-microservices/
│
├── auth-service/
│   ├── controller/
│   ├── service/
│   ├── repository/
│   ├── entity/
│   ├── config/
│   ├── util/
│   └── application.properties
│
├── quantity-service/
│   ├── controller/
│   ├── service/
│   ├── repository/
│   ├── dto/
│   ├── units/
│   └── application.properties
│
├── api-gateway/
│   ├── config/
│   └── application.yml
│
├── service-registry/ (optional)
│   └── EurekaServerApplication.java
│
└── README.md
```

---

## ⚙️ Tech Stack

* **Backend:** Spring Boot 3.x
* **Security:** Spring Security, JWT
* **OAuth:** Google OAuth2
* **Database:** MySQL / H2
* **API Docs:** Swagger (OpenAPI)
* **Microservices:** Spring Cloud Gateway, OpenFeign
* **Build Tool:** Maven
* **Deployment:** Render

---

## 🔐 Authentication Flow

1. User logs in via:

    * Email/Password OR Google OAuth
2. Auth Service generates JWT
3. Client sends JWT in headers:

   ```
   Authorization: Bearer <token>
   ```
4. Gateway validates token and routes request

---

## 🔁 Request Flow

```
Client → API Gateway → Auth Service (validate) → Quantity Service → Response
```

---

## 📦 Services Breakdown

---

### 🔐 Auth Service

Handles:

* User Registration & Login
* JWT Token Generation & Validation
* Google OAuth2 Login

#### Key Components:

* `AuthController`
* `JwtUtil`
* `SecurityConfig`
* `UserRepository`

---

### ⚙️ Quantity Service

Handles:

* Convert quantities
* Compare values
* Add, subtract, divide
* Maintain operation history

#### Key APIs:

| Endpoint    | Method | Description        |
| ----------- | ------ | ------------------ |
| `/convert`  | POST   | Convert units      |
| `/compare`  | POST   | Compare values     |
| `/add`      | POST   | Add quantities     |
| `/subtract` | POST   | Subtract           |
| `/divide`   | POST   | Divide             |
| `/history`  | GET    | Fetch user history |

---

### 🌐 API Gateway

Handles:

* Routing requests
* Centralized authentication
* Entry point for all services

---

### 📡 Service Registry (Optional)

* Enables service discovery using Eureka
* Useful for scaling systems

---

## 🔗 API Documentation (Swagger)

Swagger UI available at:

```
http://<service-url>/swagger-ui/index.html
```

---

## 🛠️ Setup Instructions

---

### 🔹 1. Clone Repository

```bash
git clone https://github.com/your-username/qma-microservice.git
cd quantity-measurement-microservices
```

---

### 🔹 2. Build Services

```bash
mvn clean install
```

---

### 🔹 3. Run Services Individually

```bash
cd auth-service
mvn spring-boot:run
```

Repeat for other services.

---

### 🔹 4. Environment Variables

Set the following:

```
JWT_SECRET=your_secret_key
JWT_EXPIRATION=86400000
GOOGLE_CLIENT_ID=your_client_id
GOOGLE_CLIENT_SECRET=your_secret
OAUTH_REDIRECT_URI=your_redirect_url
```

---

## 🚀 Deployment (Render)

Deploy each service separately:

| Service          | Example URL                           |
| ---------------- | ------------------------------------- |
| Auth Service     | https://auth-service.onrender.com     |
| Quantity Service | https://quantity-service.onrender.com |
| API Gateway      | https://api-gateway.onrender.com      |

---

## 🔀 Git Branching Strategy

```
main                    → Stable production
develop                 → Integration branch
feature/auth-service    → Auth microservice
feature/quantity-service→ Quantity microservice
feature/api-gateway     → Gateway setup
```

---

## Best Practices Followed

* ✅ Stateless Authentication (JWT)
* ✅ Separation of Concerns
* ✅ Database per Service
* ✅ Loose Coupling via APIs
* ✅ Scalable Architecture
* ✅ Secure API Gateway

---

## ❗ Common Issues & Fixes

| Issue                 | Solution                                  |
| --------------------- | ----------------------------------------- |
| Swagger not loading   | Allow `/swagger-ui/**` in security config |
| 401 Unauthorized      | Check JWT token                           |
| CORS errors           | Configure allowed origins                 |
| Service not reachable | Check Gateway routing                     |

---

## 📈 Future Enhancements

* Add Redis caching
* Implement Circuit Breaker (Resilience4j)
* Add centralized logging (ELK Stack)
* Cloud deployment

---

## 👨‍💻 Author

**Manas Verma**
Aspiring Software Engineer | MERN & Spring Boot Developer

---

## 📜 License

This project is licensed under the MIT License.
