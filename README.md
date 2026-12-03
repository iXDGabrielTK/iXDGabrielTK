# Hi, I'm Gabriel Ferrari 👋

**Software Developer** · Backend (**Java & Spring Boot**) · Full-Stack (**React & TypeScript**)

Systems Analysis and Development (ADS) graduate focused on building reliable, maintainable, and testable backend systems — with hands-on experience across the full stack and a strong emphasis on software quality, automated testing, and clean architecture.

*Open to Backend and Full-Stack opportunities.*

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat)](https://www.linkedin.com/in/gabriel-ferrari-tanaka/)
[![Email](https://img.shields.io/badge/Email-gabrielferraritanaka%40gmail.com-1F2937?style=flat&logo=gmail&logoColor=EA4335)](mailto:gabrielferraritanaka@gmail.com)

---

### 🚀 Featured Project — Petshop Management & POS System

A distributed system designed for Pet Shop & Point-of-Sale operations, split into a backend ecosystem and a modern web frontend.

- **[petshop-microservices](https://github.com/iXDGabrielTK/petshop-microservices)** *(Backend — Active)*
  - **Hybrid Architecture:** Edge microservices (`api-gateway`, `auth-service`, `mail-service`) paired with a DDD **Modular Monolith** core (`inv-service`: Checkout, Finance, Inventory, and Dashboard).
  - **Security & Messaging:** Centralized OAuth2 / OIDC with Spring Authorization Server (RSA), Redis rate limiting, and **Transactional Outbox** (`FOR UPDATE SKIP LOCKED`) with RabbitMQ.
  - **Data Integrity & Concurrency:** Atomic SQL inventory updates, append-only financial ledger with CQRS projections, and idempotent payment/event handling.
  - **Quality & Observability:** Integration and concurrency tests with **Testcontainers**, modular boundary enforcement with **ArchUnit** and **Spring Modulith**, plus Prometheus & Grafana dashboards and documented ADRs.

- **[petshop-frontend](https://github.com/iXDGabrielTK/petshop-frontend)** *(Frontend — Temporarily paused)*
  - SPA dashboard & POS interface built with **React 19**, **TypeScript**, **Vite**, **Tailwind CSS**, **Radix UI**, **Zustand**, and **React Hook Form + Zod**.
  - *Currently on hold while major architectural improvements are being finalized on the backend.*

---

### 🛠️ Tech Stack

**Backend**  
![Java 21](https://img.shields.io/badge/Java_21-1F2937?style=flat&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-1F2937?style=flat&logo=springboot&logoColor=6DB33F)
![Spring Security](https://img.shields.io/badge/Spring_Security_%7C_OAuth2-1F2937?style=flat&logo=springsecurity&logoColor=6DB33F)
![Spring Cloud Gateway](https://img.shields.io/badge/Spring_Cloud_Gateway-1F2937?style=flat&logo=spring&logoColor=6DB33F)
![Spring Modulith](https://img.shields.io/badge/Spring_Modulith-1F2937?style=flat&logo=spring&logoColor=6DB33F)
![Hibernate / JPA](https://img.shields.io/badge/Hibernate_%2F_JPA-1F2937?style=flat&logo=hibernate&logoColor=BCAE79)
![Flyway](https://img.shields.io/badge/Flyway-1F2937?style=flat&logo=flyway&logoColor=CC0200)

**Data, Messaging & Observability**  
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-1F2937?style=flat&logo=postgresql&logoColor=699ECA)
![Redis](https://img.shields.io/badge/Redis-1F2937?style=flat&logo=redis&logoColor=FF4438)
![RabbitMQ](https://img.shields.io/badge/RabbitMQ-1F2937?style=flat&logo=rabbitmq&logoColor=FF6600)
![Docker](https://img.shields.io/badge/Docker-1F2937?style=flat&logo=docker&logoColor=2496ED)
![Prometheus](https://img.shields.io/badge/Prometheus-1F2937?style=flat&logo=prometheus&logoColor=E6522C)
![Grafana](https://img.shields.io/badge/Grafana-1F2937?style=flat&logo=grafana&logoColor=F46800)

**Testing & Architecture**  
![JUnit 5](https://img.shields.io/badge/JUnit_5-1F2937?style=flat&logo=junit5&logoColor=25A162)
![Mockito](https://img.shields.io/badge/Mockito-1F2937?style=flat)
![Testcontainers](https://img.shields.io/badge/Testcontainers-1F2937?style=flat)
![ArchUnit](https://img.shields.io/badge/ArchUnit-1F2937?style=flat)

**Frontend**  
![React](https://img.shields.io/badge/React-1F2937?style=flat&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-1F2937?style=flat&logo=typescript&logoColor=3178C6)
![Vite](https://img.shields.io/badge/Vite-1F2937?style=flat&logo=vite&logoColor=646CFF)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-1F2937?style=flat&logo=tailwindcss&logoColor=06B6D4)
![Zustand](https://img.shields.io/badge/Zustand-1F2937?style=flat)
![Zod](https://img.shields.io/badge/Zod-1F2937?style=flat&logo=zod&logoColor=3E67B1)

---

### 🎯 Currently Focusing On

- Refining domain boundaries, transactional consistency, and automated test suites in `petshop-microservices`.
- Strengthening backend engineering fundamentals (DDD, concurrency, distributed messaging, and observability).
- Preparing the next phase of integration with `petshop-frontend`.
