# 🏥 Smart Healthcare System — Distributed Healthcare & Appointment Management Platform

[![React](https://img.shields.io/badge/Frontend-React%2018-blue?style=for-the-badge&logo=react)](https://reactjs.org/)
[![Spring Boot](https://img.shields.io/badge/Backend-Spring%20Boot%203-green?style=for-the-badge&logo=springboot)](https://spring.io/projects/spring-boot)
[![Apache Kafka](https://img.shields.io/badge/Messaging-Apache%20Kafka-231F20?style=for-the-badge&logo=apachekafka)](https://kafka.apache.org/)
[![MongoDB](https://img.shields.io/badge/Database-MongoDB-47A248?style=for-the-badge&logo=mongodb)](https://www.mongodb.com/)
[![Docker](https://img.shields.io/badge/Infrastructure-Docker-blue?style=for-the-badge&logo=docker)](https://www.docker.com/)

---

## 🚀 Overview

**Smart Healthcare System** is a **distributed microservices-based platform** designed to manage **patient records, doctor profiles, appointment scheduling, and asynchronous email notifications** at scale.

The system supports **multiple user roles (`ROLE_ADMIN`, `ROLE_DOCTOR`, `ROLE_PATIENT`)** while ensuring **fault tolerance, decoupled event-driven communication, centralized API routing, and live service observability**.

---

## 🎯 Problem Statement

Traditional monolithic healthcare management systems often suffer from:

* Tightly coupled modules that are difficult to scale independently
* Blocking notification workflows that slow down appointment booking APIs
* Single points of failure without circuit breaking or graceful fallbacks
* Lack of centralized health monitoring across distributed components

---

## 💡 Solution

Smart Healthcare System addresses these challenges using:

* **Microservices architecture** with clear domain boundaries (`auth`, `doctor`, `patient`, `appointment`, `notification`)
* **Event-driven messaging (Apache Kafka)** to decouple appointment workflows from email delivery
* **Centralized API Gateway (Spring Cloud Gateway)** with **JWT validation** and **Resilience4j circuit breakers**
* **Role-Based Access Control (RBAC)** across backend authentication and React protected routes
* **Centralized Monitoring (Spring Boot Admin)** for real-time actuator metrics and service health

👉 Result: **Responsive appointment workflows, resilient fault isolation, and modular scalability**

---

## 🏗️ High-Level Architecture

```mermaid
flowchart LR
    Client["React 18 UI (Nginx :9090)"] -->|REST + JWT| Gateway["API Gateway (:8080)<br/>JWT Filter + Resilience4j"]

    Gateway -->|/api/auth/**| Auth["Auth Service"]
    Gateway -->|/api/v1/doctor/**| Doctor["Doctor Service"]
    Gateway -->|/api/v1/patient/**| Patient["Patient Service"]
    Gateway -->|/api/v1/appointments/**| Appointment["Appointment Service"]

    Appointment -->|REST Validation| Doctor
    Appointment -->|REST Validation| Patient

    Auth --> Mongo[("MongoDB (:27017)")]
    Doctor --> Mongo
    Patient --> Mongo
    Appointment --> Mongo

    Appointment -->|Publish Event| Kafka["Apache Kafka KRaft (:9092)<br/>Topic: appointments"]
    Kafka -->|Consume Event| Notification["Notification Service"]
    Notification -->|SMTP| Mail["Email / SMTP Server"]

    Admin["Spring Boot Admin (:9093)"] -.->|Actuator Health & Metrics| Gateway
    Admin -.-> Auth
    Admin -.-> Doctor
    Admin -.-> Patient
    Admin -.-> Appointment
    Admin -.-> Notification
```

---

## 🧩 Microservices Breakdown

| Service | Responsibility | Tech / Key Capabilities |
| :--- | :--- | :--- |
| **Gateway Service** (`gateway-service`) | Centralized API entry point, routing, CORS, and fault tolerance | Spring Cloud Gateway (Reactive), JWT `AuthenticationFilter`, Resilience4j Circuit Breaker & Fallbacks |
| **Auth Service** (`auth-service`) | User registration, login, JWT issuance, and startup data seeding | Spring Security, JWT (`jjwt`), MongoDB (`users`, `roles`), RBAC |
| **Doctor Service** (`doctor-service`) | Doctor profile creation, lookup (ID/email), updates, and deletion | Spring Boot Web, MongoDB, Jakarta Bean Validation |
| **Patient Service** (`patient-service`) | Patient profile management and lookup (ID/email) | Spring Boot Web, MongoDB, Jakarta Bean Validation |
| **Appointment Service** (`appointment-service`) | Appointment booking, status lifecycle management, and event publishing | `RestTemplate` service calls, MongoDB, Kafka Producer (`appointments` topic) |
| **Notification Service** (`notification-service`) | Asynchronous email alerts on appointment status transitions | Spring Kafka Consumer, `JavaMailSender` (SMTP) |
| **Admin Service** (`admin-service`) | Centralized monitoring dashboard for all microservices | Spring Boot Admin Server + UI, Actuator integration |
| **UI Service** (`ui-component`) | Role-based web portal for admins, doctors, and patients | React 18, Vite, React Router 7, Axios, Bootstrap 5, Nginx |

---

## 🔄 Request Flow (System Design)

1. User signs in via the **React UI** (`POST /api/auth/signin`) and receives a signed **JWT token**.
2. Subsequent API requests pass through the **API Gateway** (`http://localhost:8080`).
3. `AuthenticationFilter` validates the JWT on secured routes using `RouterValidator` and forwards the authenticated `email` header downstream.
4. When a patient books or updates an appointment, **Appointment Service** validates the doctor and patient records via **Doctor Service** and **Patient Service**.
5. The appointment is persisted to **MongoDB** with status `PENDING` (or updated to `CONFIRMED`, `REJECTED`, `COMPLETED`).
6. **Appointment Service** asynchronously publishes the serialized appointment event to the **Kafka** `appointments` topic.
7. **Notification Service** consumes the event and dispatches a status-specific email notification via SMTP.

---

## 🧠 System Design Decisions

### 1. Microservices Architecture

* Services are organized by domain (`auth`, `doctor`, `patient`, `appointment`, `notification`) and containerized independently
* Loose coupling via REST boundaries and asynchronous messaging

👉 Benefit: **Independent scaling + cleaner separation of concerns**

---

### 2. API Gateway & Circuit Breakers (Spring Cloud Gateway + Resilience4j)

* Single external entry point on port `8080` (`gateway-service`)
* Global Resilience4j configuration (`4s` timeout, `50%` failure rate threshold, sliding window of `2`, `1000ms` open-state wait) with `/fallback/*` endpoints for each downstream service

👉 Benefit: **Prevents cascading failures and simplifies client-side integration**

---

### 3. Event-Driven Notifications (Apache Kafka in KRaft Mode)

* Uses `bitnami/kafka:3.6` with KRaft enabled (eliminating ZooKeeper operational overhead)
* Appointment booking does not block on slow external SMTP servers

👉 Benefit: **Lower API latency + resilient asynchronous email delivery**

---

### 4. MongoDB Document Store

* Flexible document schema suited for healthcare profiles and appointment snapshots
* Shared container deployment with isolated domain collections (`users`, `roles`, `doctors`, `patients`, `appointments`)

👉 Trade-off:

* Lacks multi-document relational joins across services
* Simplifies schema evolution and rapid iteration

---

### 5. Centralized Observability (Spring Boot Admin)

* Every microservice exposes Actuator endpoints and auto-registers with `admin-service` (`http://localhost:9093`)

👉 Benefit: **Unified health checks, environment inspection, and live logging visibility**

---

## 📈 Scalability Strategy

* Stateless JWT authentication enables horizontal scaling of backend services
* Asynchronous Kafka consumer groups allow parallel processing of notification events
* Containerized builds across all 7 backend services, React Nginx UI, Kafka, and MongoDB via Docker Compose

---

## ⚠️ Trade-offs

* Increased operational complexity compared to a single deployable monolith
* Synchronous `RestTemplate` validation between `appointment-service`, `doctor-service`, and `patient-service` introduces inter-service network hops
* Eventual consistency between appointment persistence and downstream email notifications

---

## 🛡️ Security Model

* **Stateless JWT Authentication**: Signed tokens with 24-hour expiration (`86400000 ms`)
* **Gateway Enforcement**: `AuthenticationFilter` + `RouterValidator` intercept protected routes before forwarding requests
* **Role-Based Access Control (RBAC)**:
  * `ROLE_ADMIN`: Full system overview and doctor onboarding (`/newdoctor`)
  * `ROLE_DOCTOR`: Manage and update assigned appointments
  * `ROLE_PATIENT`: Browse doctors and book appointments (`/newappointment`)
* **CORS Policy**: Configured at the Gateway for frontend origins (`http://localhost:9090`, `http://localhost:5173`)

---

## ⚡ Key Features

* Multi-role portal (`Admin`, `Doctor`, `Patient`) with protected UI routes
* Full appointment lifecycle (`PENDING`, `CONFIRMED`, `REJECTED`, `COMPLETED`)
* Event-driven email alerts triggered via Kafka on booking and status updates
* Fault-tolerant API Gateway with Resilience4j circuit breakers and fallback handlers
* Live microservices monitoring via Spring Boot Admin UI
* Automatic startup seeding of demo roles, users, and sample records (`DataInitializer`)

---

## 🛠️ Tech Stack

### Frontend (`ui-component`)

* React 18 (Vite 6)
* TypeScript & JSX
* React Router DOM 7
* Axios
* Bootstrap 5, FontAwesome, SweetAlert2

### Backend

* Java 17 & Maven
* Spring Boot 3 (3.0.x – 3.4.0)
* Spring Cloud Gateway & Resilience4j
* Spring Security + JWT (`jjwt`)
* Spring Kafka & Spring Boot Mail
* Spring Boot Admin & Actuator
* MongoDB (Spring Data MongoDB)

### Infrastructure

* Docker & Docker Compose
* Apache Kafka 3.6 (KRaft)
* Nginx (serving production React build)

---

## 📊 Service Ports & API Routes

All client requests route through the **API Gateway** (`http://localhost:8080`):

| Service / Portal | Endpoint / Port | Purpose |
| :--- | :--- | :--- |
| **React Frontend (Docker)** | `http://localhost:9090` | Production UI served via Nginx |
| **React Frontend (Dev)** | `http://localhost:5173` | Local Vite development server |
| **API Gateway** | `http://localhost:8080` | Unified API entry point & JWT filter |
| **Spring Boot Admin** | `http://localhost:9093` | Microservices monitoring dashboard |
| **MongoDB** | `localhost:27017` | Primary document database |
| **Apache Kafka** | `localhost:9092` | Event streaming broker |

### Core Gateway API Endpoints

| Domain | Endpoints |
| :--- | :--- |
| **Auth** | `POST /api/auth/signin`, `POST /api/auth/signup` |
| **Doctors** | `GET /api/v1/doctor/all`, `GET /api/v1/doctor/{id}`, `GET /api/v1/doctor/email/{email}`, `POST /api/v1/doctor`, `PUT /api/v1/doctor/{id}`, `DELETE /api/v1/doctor/{id}` |
| **Patients** | `GET /api/v1/patient/all`, `GET /api/v1/patient/{id}`, `GET /api/v1/patient/email/{email}`, `POST /api/v1/patient/`, `PATCH /api/v1/patient/{id}` |
| **Appointments** | `POST /api/v1/appointments/create`, `GET /api/v1/appointments/all`, `GET /api/v1/appointments/doctor/{doctorId}`, `GET /api/v1/appointments/patient/{patientId}`, `PUT /api/v1/appointments` |

---

## 🧪 Testing & Quality Strategy

* **Backend Testing**: JUnit, Spring Boot Test (`spring-boot-starter-test`), Spring Security Test, and Reactor Test (`reactor-test`)
* **Frontend Linting**: ESLint (`npm run lint`)

---

## 🚦 Getting Started

### Prerequisites

* [Docker & Docker Compose](https://www.docker.com/products/docker-desktop/)
* [Java 17](https://openjdk.org/) & [Maven](https://maven.apache.org/) (for local backend builds)
* [Node.js 18+](https://nodejs.org/) (for local frontend development)

### 1. Configure Environment Variables

Update SMTP credentials in `docker-compose.yml` under `notification-service` if you want real email delivery:

* `MAIL_SERVER_USERNAME`
* `MAIL_SERVER_PASSWORD`

### 2. Run Full System (Docker)

```bash
docker-compose up --build
```

Once running, access:
* **Web UI**: `http://localhost:9090`
* **API Gateway**: `http://localhost:8080`
* **Admin Monitoring Panel**: `http://localhost:9093`

### 3. Run Frontend Locally (Optional)

```bash
cd ui-component
npm install
npm run dev
```

### Seeded Demo Credentials

On first startup, `auth-service` (`DataInitializer`) seeds default roles and demo accounts:

| Role | Username | Password |
| :--- | :--- | :--- |
| **Admin** | `admin` | `admin123` |
| **Doctor** | `doctor` | `doctor123` |
| **Patient** | `patient` | `patient123` |

### Stop the System

```bash
docker-compose down
```

---

## 🚀 Future Improvements

* Service discovery with Eureka / Consul and dynamic load balancing
* Distributed tracing (Micrometer Tracing + Zipkin/Jaeger)
* Centralized log aggregation (ELK / Loki stack)
* API documentation aggregation using OpenAPI / Swagger UI at the Gateway
* Redis caching for doctor availability and frequently accessed lookups

---

## 📌 Key Learnings

* Designing domain-driven microservices with Spring Boot 3 and Spring Cloud Gateway
* Implementing resilient inter-service communication with Resilience4j circuit breakers
* Decoupling side effects (email notifications) using Apache Kafka in KRaft mode
* Securing distributed APIs with stateless JWT validation and role-based UI routing
* Monitoring multi-container systems with Spring Boot Admin and Docker Compose

---

## 👨‍💻 Author

**Swaraj Bhoite**  
Backend Software Engineer | Java | Spring Boot | Distributed Systems

* 📧 swarajbhoite.dev@gmail.com
* 🔗 https://www.linkedin.com/in/swarajbhoite/

---

⭐ If you found this project useful, consider giving it a star!
