---
name: microservices-spring-boot
description: "Master microservices architecture patterns with Java/Spring Boot. Covers service decomposition, inter-service communication (RestTemplate/WebClient/Feign), Saga pattern for distributed transactions, Circuit Breaker, retry/timeout, Gradle multi-module setup, API Gateway, event-driven architecture, observability, and resilience patterns. Use when designing service boundaries, implementing inter-service calls, managing distributed data, building resilient distributed systems, or decomposing monoliths."
---

# Microservices Patterns for Java / Spring Boot

Master microservices architecture patterns including service boundaries, inter-service communication, data management, and resilience patterns for building distributed systems with Spring Boot.

## When to Use This Skill

- Decomposing monoliths into microservices
- Designing service boundaries and API contracts
- Implementing inter-service communication (sync/async)
- Managing distributed data and transactions
- Building resilient distributed systems
- Implementing service discovery and load balancing
- Designing event-driven architectures
- Setting up Gradle/Maven multi-module Spring Boot projects

## Reference Guide

Load detailed guidance based on context:

| Topic | Reference | Load When |
|-------|-----------|-----------|
| Project Structure | `references/project-structure.md` | Gradle multi-module setup, settings.gradle, build.gradle, directory layout |
| Communication | `references/communication.md` | RestTemplate, WebClient, OpenFeign, Kafka, sync vs async |
| Saga Pattern | `references/saga.md` | Distributed transactions, compensating actions, orchestration |
| Resilience | `references/resilience.md` | Circuit Breaker, retry, timeout, bulkhead, fallback |
| Observability | `references/observability.md` | Correlation ID, health checks, logging, distributed tracing |
| Exception Handling | `references/exception-handling.md` | Global error handling, ApiResponse, ErrorResponse, service call exceptions |

---

## Core Concepts

### 1. Service Decomposition Strategies

**By Business Capability**

- Organize services around business functions
- Each service owns its domain
- Example: OrderService, PaymentService, InventoryService

**By Subdomain (DDD)**

- Core domain, supporting subdomains
- Bounded contexts map to services
- Clear ownership and responsibility

**Strangler Fig Pattern**

- Gradually extract from monolith
- New functionality as microservices
- Proxy routes to old/new systems

### 2. Communication Patterns

**Synchronous (Request/Response)**

- REST APIs (RestTemplate, WebClient, OpenFeign)
- gRPC

**Asynchronous (Events/Messages)**

- Event streaming (Kafka, Spring Cloud Stream)
- Message queues (RabbitMQ, SQS)
- Pub/Sub patterns (Spring ApplicationEvent)

See `references/communication.md` for full implementations.

### 3. Data Management

**Database Per Service**

- Each service owns its data exclusively
- No shared databases between services
- Loose coupling through API calls only

**Saga Pattern**

- Distributed transactions via compensating actions
- Orchestration (central coordinator) or Choreography (event-driven)
- Eventual consistency

See `references/saga.md` for full implementations.

### 4. Resilience Patterns

**Circuit Breaker** — Fail fast on repeated errors, prevent cascade failures
**Retry with Backoff** — Transient fault handling with exponential backoff
**Bulkhead** — Isolate resources per service call, limit failure impact

See `references/resilience.md` for full implementations.

---

## Design Checklist

### MUST DO

Before creating each service, all answers must be "yes":

- Does this service exclusively own its data?
- Does it have a clear public API contract (Controller + DTO)?
- Can it be independently deployed (separate port, separate jar)?
- Does every inter-service call have an explicit timeout?
- Is there a fallback for every external call failure?
- Is Saga applied where distributed transactions are needed?
- Are health checks and readiness probes implemented?
- Is API versioning in place?
- Is Correlation ID propagated across all service calls?

### MUST NOT

- Create distributed monoliths (services split but still tightly coupled)
- Share databases between services (no cross-service table JOINs)
- Use `@Transactional` across multiple services
- Make external calls without Circuit Breaker
- Use synchronous calls for long-running operations
- Skip distributed tracing implementation
- Create chatty service interfaces (too many inter-service calls)
- Deploy without observability

### Key Principle

```java
// CORRECT: service-A calls service-B via REST
paymentClient.processPayment(request);

// WRONG: service-A directly queries service-B's database
paymentRepository.findByOrderId(orderId); // NEVER DO THIS
```

---

## Best Practices

1. **Service Boundaries**: Align with business capabilities, not technical layers
2. **Database Per Service**: No shared databases — ever
3. **API Contracts**: Versioned, backward compatible DTOs
4. **Async When Possible**: Events over direct calls for cross-aggregate operations
5. **Circuit Breakers**: Fail fast on service failures, always provide fallback
6. **Distributed Tracing**: Correlation ID in every request, propagated across services
7. **Health Checks**: Liveness and readiness probes on every service
8. **Timeout Everything**: Connect timeout + read timeout on every RestTemplate/WebClient
9. **Compensate on Failure**: Saga pattern for multi-service transactions
10. **Idempotency**: All APIs should be safe to retry (use idempotency keys)

## Common Pitfalls

- **Distributed Monolith**: Services split but still tightly coupled via shared DB or synchronous chains
- **Chatty Services**: Too many inter-service calls per request — consider aggregation
- **Shared Databases**: Tight coupling through data; breaks independent deployment
- **No Circuit Breakers**: One service failure cascades to all dependent services
- **Synchronous Everything**: Long chains of sync calls; one slow service blocks everything
- **No Compensation Logic**: Multi-service operations that can't be undone on failure
- **Ignoring Network Failures**: Assuming inter-service calls always succeed
- **Missing Correlation IDs**: Cannot trace a request across services when debugging
- **Premature Microservices**: Starting with microservices before understanding the domain
