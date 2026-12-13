<div align="center">

# Poorna Chandra Rao

**Java Backend Engineer | Spring Boot | Microservices | Distributed Systems**

Designing and implementing backend systems with an emphasis on API security, data integrity, service boundaries, and reliable application workflows.

[LinkedIn](https://www.linkedin.com/in/poorna-chandra-rao-rikki-9699892a4/) · [GitHub](https://github.com/Poornachandra333) · [LeetCode](https://leetcode.com/u/poornachandra5/)

</div>

---

## Professional Focus

Computer Science and Engineering undergraduate graduating in 2027, focused on Java backend engineering and software development. I work primarily with Java and Spring Boot, building RESTful services, data-driven applications, and multi-service systems.

My engineering interests include backend architecture, secure API design, relational data modeling, transaction management, asynchronous processing, and performance-aware data access.

## Core Competencies

| Area | Technologies and Concepts |
|---|---|
| **Languages** | Java 21, SQL, Python |
| **Backend Development** | Spring Boot, Spring MVC, Spring Security, Spring Data JPA, Hibernate, REST APIs |
| **Security** | JWT, role-based access control (RBAC), resource ownership validation |
| **Data & Persistence** | MySQL, relational modeling, transactions, query optimization, Flyway |
| **Distributed Systems** | Microservices, service-to-service REST, Apache Kafka, asynchronous processing |
| **Caching & Reliability** | Redis, caching strategies, Resilience4j, retry and circuit-breaker patterns |
| **AI Integration** | Spring AI, retrieval workflows, tool calling |
| **Engineering Tools** | Maven, Git, GitHub, Docker, Docker Compose |

## Selected Engineering Projects

### [ParcelFlow](https://github.com/Poornachandra333/ParcelFlow)
**Distributed Logistics and Shipment Management Platform** · Java 21 · Spring Boot · MySQL · Spring Cloud Gateway · React · Docker

A multi-service logistics application covering customer shipment booking, operational dispatch, delivery-partner workflows, tracking, and delivery accountability.

- Structured the backend into independently built services for identity, shipment, pricing, dispatch, tracking, accountability, and notifications, with a dedicated API Gateway.
- Implemented JWT-based authentication and service-level authorization, including customer resource-ownership checks and partner assignment scoping.
- Applied service-owned MySQL schemas and Flyway migrations to maintain data ownership across backend boundaries.
- Built three role-specific React portals for customers, administrators, and delivery partners.
- Containerized the local multi-service environment with Docker Compose and manually verified the cross-service shipment-to-delivery workflow using synthetic data.

[Repository](https://github.com/Poornachandra333/ParcelFlow) · [Architecture](https://github.com/Poornachandra333/ParcelFlow/blob/main/docs/architecture.md)

### [EventEase](https://github.com/Poornachandra333/EventEase)
**Event Booking Platform with AI-Assisted Discovery** · Java 21 · Spring Boot · Spring Security · MySQL · Redis · Kafka · Spring AI · React

A full-stack event platform with authenticated booking workflows, ticket inventory management, asynchronous processing, and an AI assistant.

- Implemented transactional booking and cancellation workflows with guarded atomic ticket reservation and request-key idempotency.
- Integrated Kafka for asynchronous booking-related event processing and Redis for caching.
- Built an AI assistant using Spring AI with context-aware tool calling for event discovery and booking-related queries.
- Improved paginated event-search data fetching with Spring Data JPA `@EntityGraph` to fetch the required to-one venue association alongside event results.
- Configured Hibernate lazy batch fetching with a batch size of 32 to support grouped initialization of eligible lazy associations.
- Preserved booking inventory and idempotency safeguards while implementing these data-access changes.

[Repository](https://github.com/Poornachandra333/EventEase)

*The event-search and Hibernate batch-fetching changes are published on a feature branch. Reproducible before-and-after performance benchmarks have not yet been collected; no percentage gains are claimed.*

### [LeetCode Solutions](https://github.com/Poornachandra333/LeetCode-Problems)
**Algorithmic Problem Solving** · Java · Data Structures · Algorithms

A maintained collection of solutions organized by LeetCode problem topics and difficulty, covering common data structures and algorithmic patterns.

[Solutions Repository](https://github.com/Poornachandra333/LeetCode-Problems) · [LeetCode Profile](https://leetcode.com/u/poornachandra5/)

## Professional Experience

**Software Development Engineer Intern — SmartBridge**  
*Remote | May 2026 – July 2026*

- Collaborated in a four-member Agile team on Java and Spring Boot backend development.
- Worked on REST API validation, database integration, authentication, and exception handling.
- Used Git and GitHub for collaborative development, code reviews, debugging, and merge-conflict resolution.

## Problem Solving

- **750+** problems solved on LeetCode.
- **1600+** LeetCode contest rating.
- Regular practice across arrays, strings, hashing, binary search, trees, graphs, recursion, greedy algorithms, and dynamic programming.

[View LeetCode Profile](https://leetcode.com/u/poornachandra5/)

## Education

**Bachelor of Technology — Computer Science and Engineering**  
Aditya College of Engineering and Technology  
Expected graduation: **2027** · CGPA: **8.25 / 10**

## Contact

- **LinkedIn:** [Poorna Chandra Rao](https://www.linkedin.com/in/poorna-chandra-rao-rikki-9699892a4/)
- **GitHub:** [Poornachandra333](https://github.com/Poornachandra333)
- **LeetCode:** [poornachandra5](https://leetcode.com/u/poornachandra5/)

---

<sub>Focused on backend engineering, sound system design, and building software that is secure, maintainable, and verifiable.</sub>
