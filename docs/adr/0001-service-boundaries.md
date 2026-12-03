# ADR 0001 — Split ShopApp into four services and a gateway

- **Status:** Accepted
- **Date:** 2026-12-03
- **Course reference:** Module 1 (Service Design & Boundaries), Module 11 requirement "Context map + ADR"
- **Related:** [Context map](../context-map.md)

## Context

ShopApp is an online shop: customers place orders and pay; stock goes down; the customer is notified.

The course gives clear advice in Module 0 and Module 1:
- Start with a **modular monolith**. Split into services only when the boundaries are proven.
- Microservices fit when there are **many teams**, **proven boundaries**, and a **ready platform** (CI/CD and observability).

Honest assessment of this project against that advice:

| Course question | Answer for this project |
| --- | --- |
| Many teams on one app? | No. One developer |
| Boundaries proven? | Not by us. They are given by the course design |
| CI/CD and observability ready? | Not yet. They are built in Phases D and E |

By the course's own decision tree, a real product in this situation should be a modular monolith.

## Decision

We split ShopApp into **order-service, payment-service, inventory-service, notification-service** and an **api-gateway**, each service with its own database.

We do this **on purpose, as a learning project**. The goal of the Module 11 capstone is to practise the patterns that only exist between services: timeouts, circuit breaker, idempotency, outbox, idempotent consumers, contract tests, tracing across services, service tokens and canary deploys. A modular monolith would not let us practise them.

This is not a recommendation for a real one-person product.

## The "before creating a new service" checklist (Module 1, section 4)

| Service | Clear business capability and owner? | Owns its data? | Deploys on its own? | Can be supported in production? |
| --- | --- | --- | --- | --- |
| order-service | Yes — taking and tracking orders | Yes — `orders` database | Yes — others depend only on its API and its event, both versioned | Yes — has traces, dashboards and alerts on checkout |
| payment-service | Yes — charging money. In real life it also needs separate security (PCI) | Yes — `payments` database | Yes — its API is protected by a contract test | Yes |
| inventory-service | Yes — stock levels | Yes — `inventory` database | Yes — it only consumes a versioned event | Yes |
| notification-service | Weak — it is small and has no rules of its own | Yes — `notifications` database | Yes | Yes |
| api-gateway | Not a business capability — it is the edge | No data | Yes | Yes |

In this project "owner" means a role, because there is one developer. In a real company each row would need a named team.

## Why these boundaries (signals from Module 1, section 2)

| Signal | What it tells us |
| --- | --- |
| Data ownership | Orders, payments and stock each have one natural owner. No table is needed by two services |
| Change together | Order rules and payment rules change for different reasons. Stock rules change for other reasons again |
| Scale / security | Payments needs isolated security. Reading stock gets much more traffic than paying |
| Sync or async | Only payment needs an answer now. Stock and notification can happen a moment later, so they are events |

## Consequences

**Good**
- A slow or broken payment-service cannot stop customers from creating or viewing orders.
- Inventory or notification can be down and orders still complete; they catch up from Kafka.
- Each service can be released alone, protected by API versions and the contract test.

**Costs we accept**
- Five things to run, build and deploy instead of one. On this 8 GB machine they cannot all run at once together with the full tooling.
- Stock is correct **a moment later**, not at once (eventual consistency).
- No single transaction across services. We need the outbox, idempotent consumers and an idempotency key to stay correct.
- Debugging needs tracing; logs of one service are not enough.

**Known weak spot**
- notification-service is close to a nano-service. In a real system it would stay a module inside order-service until it has its own rules, team or scaling need. We keep it separate only because Module 11 lists it and it gives a second consumer of the same event.

## Rules that follow from this decision

1. One database per service. No service reads another service's tables. No foreign keys across databases.
2. order-service → payment-service is the only synchronous service-to-service call. It always has a timeout and a circuit breaker.
3. State changes are announced as versioned events through the outbox. Consumers are idempotent.
4. The gateway has no business logic.
5. If two services ever have to be deployed together every time, we merge them (Module 1, section 3).

## Alternatives considered

| Alternative | Why not chosen |
| --- | --- |
| Modular monolith with Spring Modulith (the course's default advice) | Best choice for a real product of this size, but it does not exercise the cross-service patterns the capstone must demonstrate |
| Merge notification into order-service | More sensible in real life; rejected only to match the Module 11 service list |
| One shared database with a schema per service | Simpler to run, but it lets services couple through tables, which the course forbids ("shared databases quietly rebuild the monolith") |
