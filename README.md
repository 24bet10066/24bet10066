<div align="center">

# Aditya Gupta

### Associate Solutions Architect · Cloud Engineering · Java Backend Systems

**I start with the operational bottleneck, design for trade-offs and cost, and build systems that hold up under real constraints.**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/aditya-gupta-40b532339/)
[![Wrenchy Live](https://img.shields.io/badge/Wrenchy-Live%20Platform-0F766E?style=for-the-badge&logo=googlechrome&logoColor=white)](https://wrenchy.in/)
[![Email](https://img.shields.io/badge/Email-adityaguptazz72%40gmail.com-181717?style=for-the-badge&logo=gmail&logoColor=white)](mailto:adityaguptazz72@gmail.com)

</div>

---

### About

Third-year **B.E. Information Technology** student at Chandigarh University (Expected May 2028), targeting **Associate Solutions Architect**, **Cloud Engineering**, and **Java Backend** roles.

I focus on translating messy operational workflows and cloud cost constraints into clean, verifiable backend architectures—balancing consistency, fault tolerance, and unit economics rather than adding unnecessary complexity.

---

### Featured Systems

#### 1. [Wrenchy](https://github.com/24bet10066/wrenchy) — Distributed Service & Spare-Parts Operations Backend ([Live: wrenchy.in](https://wrenchy.in/))
Modeled on real appliance repair and spare-parts distribution workflows (SK Electronics — ~80 monthly jobs, ~200 freelance technicians, ~250 SKUs).
* **Architecture:** 9 Spring Boot 3.3 microservices behind Spring Cloud Gateway, using OpenFeign for synchronous queries and 9 Apache Kafka topics for asynchronous workflows.
* **Data & State Integrity:** 10-state job finite state machine (FSM) with full audit trail; 23 Flyway migrations across 7 isolated PostgreSQL 16 databases; OTP auth, JWT/RBAC, and Redis 7 rate limiting.
* **Domain Engines:** Weighted technician dispatch engine (skill 50%, workload 30%, trust 20%), trust-tier credit tracking, Trie + PostgreSQL full-text parts search, and weekly EWMA reorder alerts.
* **Verification & Infra:** 100+ JUnit 5/Mockito tests, path-filtered GitHub Actions CI, deployed via Docker Compose, Caddy (HTTPS), and Cloudflare (DNS) on an Azure VM.

#### 2. [CloudTrim](https://github.com/24bet10066/cloudtrim) — Multi-Tenant B2B Cloud FinOps & Spring AI SaaS
Built as a modular monolith in Java 21, Spring Boot 4.2, and Spring AI 2.1 to detect cloud infrastructure waste and generate deterministic cost-reduction briefings.
* **Multi-Tenant Security:** Signed JWT tenant claims, thread-scoped `TenantContext`, `ADMIN`/`VIEWER` RBAC, PostgreSQL 16 composite tenant foreign keys (Flyway V1–V3), and RFC 7807 error responses.
* **Deterministic FinOps Engine:** Read-only scanner interface evaluating 4 waste rules (idle VMs, unattached storage, unused public IPs, oversized non-prod databases) with idempotent daily scans and copy-ready AWS/Azure CLI remediation commands.
* **Hallucination-Safe AI Layer:** Spring AI 2.1 structured output and tenant-scoped read-only tool calling layered over deterministic math, with an automatic zero-API-key fallback.
* **Verification & Infra:** Savings-snapshot history, weekly cost-digest APIs, Finance CSV export, 18+ integration/security tests, and a non-root multi-stage Docker image with GitHub Actions CI.

---

### Core Technical Stack

| Domain | Technologies |
| :--- | :--- |
| **Languages & Core** | Java 21 (OOP, Collections, Concurrency), SQL, Bash |
| **Backend & Messaging** | Spring Boot (3.3 / 4.2), Spring Cloud Gateway, Spring Security (JWT/RBAC), Spring Data JPA, Spring AI, Apache Kafka, OpenFeign, REST / OpenAPI |
| **Databases & Caching** | PostgreSQL 16, Flyway Migrations, Redis 7 |
| **Cloud, Containers & CI** | Microsoft Azure (VM), Linux, Docker, Docker Compose, GitHub Actions CI, Caddy, Cloudflare |
| **Testing & Architecture** | JUnit 5, Mockito, MockMvc, Multi-Tenant Isolation, FinOps & Unit Economics, System Trade-off Analysis |
