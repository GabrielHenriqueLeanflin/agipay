# AgiPay

A personal **Java 21 + Spring Boot 3** project that I am building from scratch by hand (no *vibecoding*) to review and solidify the backend, architecture, and AI engineering fundamentals I use in real-world financial systems.

The goal is to simulate a banking mini-core (account opening, transfers, statements, concurrency, messaging, and a planned AI assistant module), evolving the codebase step by step and only introducing patterns, databases, queues, or agents when a real problem calls for them.

## Why build it by hand?

In day-to-day work it is easy to apply frameworks and patterns on autopilot without pausing to organize *why* each technical decision makes sense. By writing each class and test manually, the focus is on locking in real trade-offs (and knowing when to use, and when **not** to use, each pattern).

## What I am practicing here

- **Design & Architecture:** SOLID, practical Design Patterns (`Strategy`, `Factory`, `Adapter`, `Observer`, `Proxy`), Hexagonal Architecture, and tactical/strategic DDD.
- **Java & Spring:** Java 21 (`Records`, `Sealed Classes`, `Virtual Threads`), Spring Boot 3, Spring Data JPA, Spring Security (JWT), and Spring internals (`@Transactional`, `OSIV`).
- **Databases & Concurrency:** PostgreSQL + Flyway, MVCC, isolation levels, locking (`@Version` vs `FOR UPDATE`), N+1, `EXPLAIN ANALYZE`, Redis (*Idempotency-Key*, caching), and MongoDB (statements and audit logs).
- **Messaging & Distributed Systems:** Kafka (*Partitions*, *Keys*, *DLT*), RabbitMQ (*Exchanges*, *DLQ*), *Transactional Outbox*, end-to-end idempotency, Saga, and Resilience4j.
- **AI Engineering (planned module):** LLM API integration with **Spring AI**, **RAG** with a vector store (`pgvector`), **Guardrails** (prompt injection protection, PII masking, output validation), **Tool Calling / Agents**, structured outputs, response evaluation, and latency/token cost control.
- **Testing & Quality:** JUnit 5, Testcontainers, ArchUnit, and CI/CD.

## Structure

- `agipay-core/`: main API (accounts, business rules, ledger, and transfers).
- `agipay-notifier/` *(planned)*: async service for statements, audit logs, and notifications.
- `agipay-ai-assistant/` *(planned)*: isolated service built with Spring AI (RAG, Guardrails, and Tool Calling) consuming the core without coupling transactional flows to LLM calls.
- `docker-compose.yml`: local infrastructure (PostgreSQL, Redis, MongoDB, Kafka, and RabbitMQ).

## Running locally

```powershell
# Start local services
docker compose up -d

# Run the main application
cd agipay-core
mvn spring-boot:run
```
