<div align="center">

# Aditya Gupta

### Java Backend · Cloud Engineering · Solutions Architecture

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/aditya-gupta-arch/)
[![Wrenchy Live](https://img.shields.io/badge/Wrenchy-Live%20Platform-0F766E?style=for-the-badge&logo=googlechrome&logoColor=white)](https://wrenchy.in/)
[![Email](https://img.shields.io/badge/Email-adityaguptazz72%40gmail.com-181717?style=for-the-badge&logo=gmail&logoColor=white)](mailto:adityaguptazz72@gmail.com)

</div>

---

### About

I study Information Technology at **Chandigarh University** and graduate in May 2028. I'm available for part-time remote work now and full-time internships across India in **summer 2027**.

At my family's appliance repair shop in Banda, a technician can be free and a repair can still be delayed because one part is missing. That experience shaped how I designed Wrenchy. I also built CloudTrim to help teams spot cloud resources they may be paying for unnecessarily.

---

### Featured Systems

#### 1. [Wrenchy](https://github.com/24bet10066/Wrenchy) · Repair and spare-parts operations · [Live site](https://wrenchy.in/)

I modelled the workflows on SK Electronics, where we handle around 80 repair jobs a month, supply parts to about 200 independent technicians and track roughly 250 spare-part SKUs.

- **Architecture.** Nine Spring Boot 3.3 services behind Spring Cloud Gateway. OpenFeign handles synchronous calls and Kafka carries events across nine topics.
- **Data and access.** A ten-state repair workflow records the history of each job. I used 23 Flyway migrations across seven PostgreSQL databases, OTP login, JWT, role checks and Redis rate limiting.
- **Dispatch and inventory.** Technician ranking weighs skill (50%), workload (30%) and trust (20%). Parts lookup combines a trie with PostgreSQL full-text search. Weekly reorder alerts use a moving average of demand.
- **Testing and deployment.** 100+ JUnit and Mockito tests, GitHub Actions builds for changed services, Docker Compose on an Azure VM, Caddy for HTTPS and Cloudflare for DNS.

#### 2. [CloudTrim](https://github.com/24bet10066/cloudtrim) · Cloud cost analysis and FinOps

CloudTrim imports AWS and Azure inventory from CSV files. I kept the application as a modular monolith so the scanner, rules and dashboard ship together.

- **Workspace isolation.** Signed JWT tenant claims, role checks and PostgreSQL composite foreign keys keep customer data separate. Only administrators can import inventory.
- **Cost analysis.** Four Java rules flag idle VMs, unattached storage, unused public IPs and oversized non-production databases. The dashboard shows estimated monthly waste and suggested commands for review.
- **Spring AI.** Read-only tools provide workspace-specific explanations. Java calculates the amounts, and a built-in fallback produces a briefing without an AI key.
- **Reporting and delivery.** Savings snapshots, weekly cost digests, CSV exports, JUnit and MockMvc tests, Maven verification and Docker builds in GitHub Actions.

---

### Core Technical Stack

| Area | Technologies |
| :--- | :--- |
| Languages | Java 21, SQL, Bash |
| Backend and messaging | Spring Boot, Spring Cloud Gateway, Spring Security, Spring Data JPA, Spring AI, Apache Kafka, OpenFeign, REST, OpenAPI |
| Data | PostgreSQL, Flyway, Redis |
| Cloud and delivery | AWS administration, Microsoft Azure VM, Linux, Docker, Docker Compose, GitHub Actions, Caddy, Cloudflare |
| Testing and design | JUnit 5, Mockito, MockMvc, multi-tenant systems, FinOps, unit economics |
