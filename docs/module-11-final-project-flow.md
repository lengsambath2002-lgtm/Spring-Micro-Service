# Module 11 — Final Project (ShopApp): full guide for this project

Source: *Spring Boot Microservices Playbook — Guidelines & Lessons Learned* (Notion, v6).
This guide has no application code on purpose. It tells you **what to build**, **how to build it step by step**, **how to run it**, and **what to do next**. Labels M1…M10 show where the code example is in the course.

Contents:
1. Where you are now and what to do next
2. Services
3. Databases
4. Schema (tables)
5. Endpoints
6. Events (Kafka)
7. How to run
8. How to do it — 40 steps in 6 phases
9. Demo script, self-review, requirement map

> Items marked **(course)** come straight from the course. Items marked **(added)** are not in the course text; the capstone needs them to work, so they are my proposal and you may change them.

---

## 1. Where you are now and what to do next

**Now**

| Item | State |
| --- | --- |
| Code | One empty Spring Boot app in package `com.lsb.springmicroservice`. No web, no database. **The modules are not created yet — you do that by hand, following the README** |
| Build | Gradle 9.9.3, Spring Boot 4.2.0, Java 25 (Temurin 25.0.5.1 is installed). `./gradlew build` is green |
| Section 8.0 | Part A (Java 25) done. Parts B–F are yours to do |
| Step 5 — local infrastructure | Not done on `main` |
| Ports | ShopApp uses 8090–8094 and 5441–5444, **not** 8080–8084 and 5432–5435. Another project on this Mac already uses 8080, 8081, 5433 and 3000 |
| Git | Branch `main` on `github.com/lengsambath2002-lgtm/Spring-Micro-Service` |
| Reference branch | `reference/auto-setup` holds a generated, tested version of section 8.0 B–E and Step 5 (7 modules + `compose.yaml`). Use it only to compare when you are stuck |
| Step 1 — tools | Done: Docker 29.10.1 + Compose, `kubectl` 1.36.1, kind 0.33.0, Argo Rollouts plugin 1.10.2 |
| Step 2 — design | Done: [context map](context-map.md) and [ADR 0001](adr/0001-service-boundaries.md) |
| Services, databases, endpoints below | **Not built yet** — they are the target |

**Decisions — checked on 2026-12-03 against Spring Initializr (start.spring.io)**

| Decision | Recommendation | What the check showed |
| --- | --- | --- |
| Build tool | Keep **Gradle** | Less rework than converting to Maven |
| Spring Boot | Stay on **4.2.0** | It is the Initializr default. Spring Cloud **2026.0.0** is the release that goes with Boot 4.2 (the course's 2025.1.x is for Boot 4.1) |
| Java | **25** | Supported by Initializr and it is the course standard. JDK 25 must be installed — see section 8.0 |
| Contract testing | **Open — decide before Step 22** | Initializr no longer lists Spring Cloud Contract. It lists a replacement called "Stubborn Contract", but only for Boot below 4.2. Options: check for a Boot 4.2 release of it, use Pact (the course names it as an alternative), or go down to Boot 4.1.3 |
| Image registry | GitHub Container Registry (GHCR) | Simplest with the GitHub repo |

**Next actions, in order**

1. Create the shared versions and the 7 modules by hand. *(section 8.0 B–F, also in the README)*
2. Write `compose.yaml` for the 4 databases and Kafka. *(Step 5)*
3. Fill the platform starter and finish the service config. *(Steps 4 and 6)*
4. Follow section 8 from Step 7.

---

## 2. Services

| Service | Local port **(added)** | Job | Database | Calls / listens | Reached from outside? |
| --- | --- | --- | --- | --- | --- |
| api-gateway | 8090 | Single entry point: checks the token, routes, no business logic | — | Routes to order-service and inventory-service | Yes — the only public door |
| order-service | 8091 | Create orders, list them, pay them | `orders` | Calls payment-service over HTTP. Publishes `OrderCompleted` through the outbox | Only through the gateway |
| payment-service | 8092 | Charge an order | `payments` | — | No. Internal only, needs a service token |
| inventory-service | 8093 | Keep stock, show stock by SKU | `inventory` | Listens to `OrderCompleted` | Only through the gateway |
| notification-service | 8094 | Tell the customer the order is complete | `notifications` | Listens to `OrderCompleted` | No. Has no public API |

**Shared modules (not services)**

| Module | Job |
| --- | --- |
| `platform/shop-parent` | One place for all versions (Boot, Spring Cloud, Java) |
| `platform/shop-platform-starter` | Shared error format (ProblemDetail + `traceId`), logging, tracing, Actuator and security defaults |

**Supporting tools (run in Docker locally)** — ports are **(added)**

| Tool | Port | Used for |
| --- | --- | --- |
| Kafka | 9092 | Events between services |
| Keycloak | 8180 | Login, tokens (realm `shop`) |
| Grafana LGTM | 3100 (UI), 4317 / 4318 (OTLP) | Logs, metrics, traces, alerts |

**Folder layout**

```txt
spring-micro-service/
 ├─ platform/shop-parent/
 ├─ platform/shop-platform-starter/
 ├─ api-gateway/
 ├─ order-service/
 ├─ payment-service/
 ├─ inventory-service/
 ├─ notification-service/
 ├─ compose.yaml
 ├─ deploy/            Kubernetes manifests + Argo Rollout
 ├─ docs/              context map, ADRs, runbooks, this file
 └─ .github/workflows/ one pipeline per service
```

Inside every service the packages are `api / application / domain / infrastructure / config` (M2).

---

## 3. Databases

Rule (M6): **one database per service.** No service reads another service's tables. Each service changes its own schema only with Flyway migrations, and JPA is set to `validate`.

| Database | Owner service | Engine | Local port **(added)** | Local user **(added)** |
| --- | --- | --- | --- | --- |
| `orders` | order-service | PostgreSQL 17 | 5441 | `orders` |
| `payments` | payment-service | PostgreSQL 17 | 5442 | `payments` |
| `inventory` | inventory-service | PostgreSQL 17 | 5443 | `inventory` |
| `notifications` | notification-service | PostgreSQL 17 | 5444 | `notifications` |

Local passwords are throw-away values in the `local` profile only. In Kubernetes the URL comes from a ConfigMap and the user/password from a Secret that is never in Git (M3).

---

## 4. Schema (tables)

### 4.1 `orders` database — order-service

**`orders` (course)**

| Column | Type | Notes |
| --- | --- | --- |
| id | bigint, PK | Auto number |
| customer_id | varchar(64), not null | Always the token subject (alice, bob). Never from the request |
| status | varchar(20), not null | `CREATED` → `PAID`, or `PAYMENT_PENDING` → `PAID` / `PAYMENT_FAILED`; `CANCELLED` |
| total | numeric(12,2), not null | Sum of the lines |
| created_at | timestamptz, not null | Default now |

**`order_items` (course)**

| Column | Type | Notes |
| --- | --- | --- |
| id | bigint, PK | |
| order_id | bigint, FK → orders.id | |
| sku | varchar | |
| quantity | int | Must be > 0 |
| unit_price | numeric(12,2) | **(added)** price at purchase time, needed to compute `total` |

**`outbox_event` (course)**

| Column | Type | Notes |
| --- | --- | --- |
| id | uuid, PK | Also used as the event ID |
| aggregate_id | varchar(64), not null | The order ID. Used as the Kafka key |
| type | varchar(100), not null | `OrderCompleted` |
| payload | jsonb, not null | The event body |
| created_at | timestamptz, not null | |
| published_at | timestamptz, null | Null = not sent yet. Index on unpublished rows |

**`idempotency_key` (added — the course says "store key + result for about 24h" but gives no table)**

| Column | Type | Notes |
| --- | --- | --- |
| key | varchar, PK | Value of the `Idempotency-Key` header |
| customer_id | varchar(64) | A key belongs to one customer |
| response | jsonb | The stored pay result |
| created_at | timestamptz | Delete rows older than 24h |

**`sku_price` (added)** — `sku` PK, `price` numeric. A small seed table so the server decides the price, not the client. The course does not say where prices come from; this is the simplest safe choice.

### 4.2 `payments` database — payment-service

**`payments` (added — the course shows only the API contract)**

| Column | Type | Notes |
| --- | --- | --- |
| id | varchar or uuid, PK | Returned as `paymentId` |
| order_id | bigint, not null | Just a number here — no foreign key across databases |
| amount | numeric(12,2), not null | |
| currency | varchar(3), not null | |
| status | varchar(20), not null | `PAID`, `FAILED` |
| idempotency_key | varchar, unique | Same key → same payment, no second charge |
| created_at | timestamptz | |

### 4.3 `inventory` database — inventory-service

**`stock` (added)**

| Column | Type | Notes |
| --- | --- | --- |
| sku | varchar, PK | |
| available | int, not null | Goes down when an order completes |
| updated_at | timestamptz | |

**`processed_event` (course)**

| Column | Type | Notes |
| --- | --- | --- |
| event_id | uuid, PK | Insert first; if it already exists, skip the event |
| processed_at | timestamptz, not null | |

### 4.4 `notifications` database — notification-service

**`notification` (added)** — `id` PK, `order_id`, `customer_id`, `message`, `sent_at`.
**`processed_event` (course pattern)** — same as in inventory.

---

## 5. Endpoints

### 5.1 Public — through the gateway (course, Module 11 table)

Base URL locally: `http://localhost:8090`. Every call needs `Authorization: Bearer <token>` and the `API-Version` header. Default version is `1.0`, so 2.0 endpoints must send the header.

| Method | Path | Scope | API-Version | Goes to |
| --- | --- | --- | --- | --- |
| POST | `/api/orders` | `orders:write` | 2.0 | order-service |
| GET | `/api/orders?page=0&size=20` | `orders:read` | 2.0 | order-service |
| GET | `/api/orders/{id}` | `orders:read` | 1.0 and 2.0 | order-service |
| POST | `/api/orders/{id}/pay` + header `Idempotency-Key` | `orders:write` | 2.0 | order-service |
| GET | `/api/inventory/{sku}` | `inventory:read` | 1.0 | inventory-service |

**What each one does**

| Endpoint | Request | Success answer | Important rules |
| --- | --- | --- | --- |
| Create order | Lines: SKU + quantity | The new order with status `CREATED` | Empty SKU or quantity ≤ 0 → 400. Customer = token subject |
| List orders | `page`, `size` | One page of **my** orders only | Always paginated |
| Get order | — | v1.0: amount is a number. v2.0: amount is an object with value + currency | Not my order → 404 (not 403) |
| Pay order | Header `Idempotency-Key` (one new value per tap on Pay) | `PAID`, or `PENDING` when payment is slow or down | Same key again → same stored answer, no second charge. Missing header → 400 |
| Get stock | — | SKU + available quantity | |

### 5.2 Internal — not routed by the gateway

| Method | Path | Service | Caller | Auth |
| --- | --- | --- | --- | --- |
| POST | `/payments` (course) | payment-service | order-service only | Service token (client credentials) with scope `payments:write` |

Request: order ID, amount, currency. Answer: payment ID + status `PAID`. This is the contract tested in Step 22.

### 5.3 Operations — every service

| Path | Use |
| --- | --- |
| `/actuator/health/liveness` | Kubernetes: is the process alive? Does not check the database |
| `/actuator/health/readiness` | Kubernetes and the CI smoke test: ready for traffic? Checks the database |
| `/actuator/info` | Build info |

Nothing else from Actuator is exposed (M9).

### 5.4 Error answers — same in every service

| Status | When |
| --- | --- |
| 400 | Invalid body, unsupported `API-Version`, missing `Idempotency-Key` |
| 401 | No token or invalid token |
| 403 | Valid token but missing scope |
| 404 | Not found, **or not the owner** (BOLA protection) |

Every error body is a `ProblemDetail` with `type`, `title`, `status`, `detail`, `instance` and `traceId`.

---

## 6. Events (Kafka)

| Item | Value |
| --- | --- |
| Topic (course) | `shop.orders.order-completed.v1` — naming: domain.aggregate.event.version |
| Sent by | order-service, **only through the outbox** (never directly inside the transaction) |
| Key | Order ID |
| Body (course) | event ID, order ID, lines (SKU + quantity), time it happened |
| Consumer group `inventory-service` | Reduces stock |
| Consumer group `notification-service` | Records / sends a notification |
| Delivery | At least once → consumers must be idempotent (check `processed_event`) |
| Failures | Messages that keep failing go to a dead-letter topic |
| Changes | Add fields only, never remove. A breaking change is a new topic `.v2` |

---

## 7. How to run

### 7.1 Today (before any step)

There is only the single empty app. It builds, and when started it stops at once because it has no web server.

| Goal | Command (from the project folder) |
| --- | --- |
| Build and run the test | `./gradlew build` |
| Start the app | `./gradlew bootRun` |

### 7.2 Local run (after section 8.0 and Step 5; full flow after Phase B)

Start things in this order.

| # | What | Command |
| --- | --- | --- |
| 1 | Databases, Kafka (later also Keycloak and Grafana) | `docker compose up -d` |
| 2 | payment-service | `SPRING_PROFILES_ACTIVE=local ./gradlew :payment-service:bootRun` |
| 3 | inventory-service | `SPRING_PROFILES_ACTIVE=local ./gradlew :inventory-service:bootRun` |
| 4 | notification-service | `SPRING_PROFILES_ACTIVE=local ./gradlew :notification-service:bootRun` |
| 5 | order-service | `SPRING_PROFILES_ACTIVE=local ./gradlew :order-service:bootRun` |
| 6 | api-gateway | `SPRING_PROFILES_ACTIVE=local ./gradlew :api-gateway:bootRun` |

- Use one terminal per service, or IntelliJ run configurations with the `local` profile.
- Flyway creates the tables when each service starts.
- Without the `local` profile and without environment variables a service must **refuse to start**. That is correct behaviour (M3).
- Stop everything: Ctrl+C in each terminal, then `docker compose down` (add `-v` to also delete the data).

### 7.3 Try the flow by hand

Use curl, Postman or IntelliJ's HTTP client against `http://localhost:8090`.

| # | Call | Expect |
| --- | --- | --- |
| 1 | Get a token for alice from Keycloak (realm `shop`, token URL under `http://localhost:8180/realms/shop`) — needed from Phase D on | A JWT with the scopes and audience `shop-api` |
| 2 | GET `/api/inventory/{sku}` with `API-Version: 1.0` | Current stock |
| 3 | POST `/api/orders` with `API-Version: 2.0` | Order `CREATED` |
| 4 | POST `/api/orders/{id}/pay` with `API-Version: 2.0` and a new `Idempotency-Key` | `PAID` |
| 5 | GET `/api/inventory/{sku}` again | Stock is lower |
| 6 | GET `/api/orders/{id}` once with `1.0`, once with `2.0` | Two different amount formats |
| 7 | Same GET with bob's token | 404 |

Open Grafana at `http://localhost:3100` → Explore → Tempo to see the trace (from Phase D on).

### 7.4 Tests

| Goal | Command |
| --- | --- |
| All tests of all services | `./gradlew check` |
| One service | `./gradlew :order-service:check` |

Docker must be running: the integration tests start their own PostgreSQL and Kafka with Testcontainers.

### 7.5 Image and Kubernetes (Phase E)

| Goal | How |
| --- | --- |
| Build one image | `./gradlew :order-service:bootBuildImage` with the image name set to registry/shop/order-service:<short Git SHA> |
| Smoke test it | Run the image, wait until `/actuator/health/readiness` is UP |
| Local cluster | Create a kind (or minikube) cluster, load or pull the images |
| Deploy | Apply the `deploy/` folder with `kubectl apply` |
| Reach the gateway | Port-forward the gateway service to localhost 8090 |
| Canary | Watch and abort with the Argo Rollouts kubectl plugin |

---

## 8. How to do it — 40 steps in 6 phases

Each step: **Do** → **Why** → **Check**.

### 8.0 Set up the project from scratch (do this before Step 3)

This is the exact order to go from today's single empty app to seven buildable modules. Dependency names below were checked against Spring Initializr for Boot 4.2.0.

**A. Fix Java first**

1. Install JDK 25. Easiest: IntelliJ → File → Project Structure → SDKs → **+** → Download JDK → version 25 (Eclipse Temurin). It lands in `~/Library/Java/JavaVirtualMachines`, where Gradle finds it by itself.
2. Change the Java toolchain version of the project from 17 to 25.
3. **Check:** `./gradlew build` ends with BUILD SUCCESSFUL.

**B. Shared versions — one place for all modules**

| Thing | Value |
| --- | --- |
| Spring Boot plugin | 4.2.0 |
| Dependency-management plugin | 1.1.7 |
| Spring Cloud BOM | 2026.0.0 |
| Java toolchain | 25 |
| Group | `com.lsb` |
| Base package | `com.lsb.shop.<service>` — for example `com.lsb.shop.order` |
| Where they live | `gradle.properties` (the three version numbers), `platform/shop-parent` (imports the Spring Boot and Spring Cloud BOMs), root `build.gradle` (what every module shares) |

**C. Create the modules in this order**

For each one: create the folder, register it in the root settings file, give it its build file, build, then go to the next. The easy way to create a service is IntelliJ → New → Module → Spring Boot (Gradle - Groovy), pick the starters from the table, then delete the wrapper and settings files the wizard adds inside the module — the root already has them.

| # | Module | Kind | What it needs |
| --- | --- | --- | --- |
| 1 | `platform/shop-parent` | Versions only | The values of table B. No source code |
| 2 | `platform/shop-platform-starter` | Library (not runnable) | Starters now: webmvc, validation, actuator. **Added later:** opentelemetry (Step 29) and security-oauth2-resource-server (Step 25) — adding them now would make every service demand a token and a trace collector before those exist |
| 3 | `payment-service` | App, port 8092 | Platform starter + data-jpa, flyway, `flyway-database-postgresql`, PostgreSQL driver |
| 4 | `inventory-service` | App, port 8093 | Same as payment + kafka |
| 5 | `notification-service` | App, port 8094 | Same as inventory |
| 6 | `order-service` | App, port 8091 | Same as inventory + Spring Cloud circuit breaker Resilience4j, configuration processor. **Added later:** security-oauth2-client (Step 27) |
| 7 | `api-gateway` | App, port 8090 | Platform starter + Spring Cloud Gateway **Server Web MVC** starter |

Test dependencies for every app: the matching `-test` starters (webmvc-test, data-jpa-test, kafka-test; the security test starter from Step 25), `spring-boot-testcontainers`, and the Testcontainers modules for JUnit, PostgreSQL and Kafka.

Naming to watch on Boot 4.2: the resource-server starter is `spring-boot-starter-security-oauth2-resource-server`. The course text uses the shorter name `spring-boot-starter-oauth2-resource-server`.

**D. In every app module**

1. One main class in the base package of that service.
2. `application.yml` (delete `application.properties`): application name = module name, the port, and a `local` profile.
3. Empty packages `api`, `application`, `domain`, `infrastructure`, `config`.
4. A folder for Flyway migrations (services with a database).

**E. Clean up the old app**

1. Move the existing main class and its test into `order-service` and rename them.
2. Delete the root `src/` folder.
3. The root project now only groups the modules; it produces no jar itself.

**F. Check the whole setup**

| Check | Expected |
| --- | --- |
| `./gradlew build` | BUILD SUCCESSFUL for all 7 modules |
| `./gradlew projects` | Lists the 7 modules |
| `docker compose up -d`, then start each service with the `local` profile | Each one starts and `/actuator/health` answers UP on its port |
| Start a service with no profile and no environment variables | It refuses to start and names the missing value |

Then commit. Steps 3–6 below explain the *why* of each part.

### Phase A — Days 1–3: Platform, services, gateway, versioning

**Step 1 — Prepare the workspace** ✅ *done*
- **Do:** Initialise Git. Install Docker, kind or minikube, `kubectl`, the Argo Rollouts plugin.
- **Why:** Everything later needs containers and a cluster.
- **Check:** Docker runs a test container; `kubectl` reaches a local cluster.

**Step 2 — Context map and ADR (M1)** ✅ *done — see [context-map.md](context-map.md) and [adr/0001-service-boundaries.md](adr/0001-service-boundaries.md)*
- **Do:** In `docs/`, draw the context map: Ordering → Payments (HTTP, waits); Ordering → Inventory and Notification (event, no waiting). Write one ADR that answers for each service: clear owner? owns its data? deploys alone? can be supported? Say honestly that the course advice is "start with a modular monolith" and that this capstone splits on purpose to practise.
- **Why:** Boundaries are the hardest thing to change later.
- **Check:** For every arrow a reader can tell HTTP or event, and who owns each table.

**Step 3 — `shop-parent`: versions in one place (M2)**
- **Do:** Follow section 8.0 parts B and C. Convert the root into a multi-project build. Put Boot, Spring Cloud and Java versions in one shared place. Then do the "Boot 4.1 → 4.2 — what can break" list: renamed forwarded-headers property (gateway), pinned Buildpacks builder, `RestClient` / `RestTestClient` instead of `RestTemplate`.
- **Why:** An upgrade becomes one line, not five.
- **Check:** No service declares its own Spring version; the whole build is green.

**Step 4 — `shop-platform-starter` (M2, M8, M9)**
- **Do:** A library with one auto-configuration, registered in the `AutoConfiguration.imports` file. Put in it: the ProblemDetail error handler with `traceId`; a shared not-found exception → 404; OpenTelemetry + Actuator dependencies; default settings (JSON logs, probes on, only `health` and `info` exposed, graceful shutdown 30s, open-in-view off). Every bean can be overridden by a service.
- **Why:** No copy-paste between services.
- **Check:** A service with only the starter returns a ProblemDetail with `traceId` on 404.

**Step 5 — `compose.yaml` (M3, M6)**
- **Do:** Four PostgreSQL databases (section 3) and one Kafka broker. Keycloak and Grafana come in Phase D.
- **Why:** Real PostgreSQL and Kafka everywhere, never H2.
- **Check:** `docker compose up -d` starts all; each database accepts a connection.

**Step 6 — Five service skeletons (M2, M3)**
- **Do:** For each service: shared versions, the platform starter, only the starters it needs, the package layout, `@NullMarked` packages, constructor injection. Move the existing main class into order-service. Config: `application.yml` with safe defaults; URLs and passwords from environment variables; a `local` profile with laptop values; typed, validated config records. Give each service its port from section 2 and its own application name.
- **Why:** One image for every environment; a missing value stops the app at startup.
- **Check:** Each service starts with `local`; without env vars it refuses and names the missing value.

**Step 7 — order-service data and API v1 + v2 (M2, M4, M6)**
- **Do:** Flyway migrations for `orders`, `order_items`, `sku_price`. Request/response DTO records with validation; never return an entity. Turn on API versioning by header `API-Version` (supported 1.0 and 2.0, default 1.0). Build create, list (paged) and get (two versions).
- **Why:** Old clients keep working when the format changes.
- **Check:** Same URL, two formats by header; version 3.0 → 400; empty SKU → 400 ProblemDetail.

**Step 8 — payment, inventory, notification basics (M4, M6)**
- **Do:** payment-service: migration for `payments`, the internal charge endpoint, and a config switch "artificial delay" for the demo. inventory-service: migration for `stock` + seed SKUs, the read-stock endpoint. notification-service: skeleton + database.
- **Why:** Each service owns its tables.
- **Check:** Each service answers its endpoint directly.

**Step 9 — order-service calls payment-service (M4)**
- **Do:** Declare the payment HTTP Service Client as an interface in a `payment` group; base URL from config.
- **Why:** HTTP Service Clients replace OpenFeign and `RestTemplate`.
- **Check:** A pay call reaches payment-service and returns PAID.

**Step 10 — api-gateway and OpenAPI (M4)**
- **Do:** Spring Cloud Gateway (Server Web MVC) with two routes: `/api/orders/**` and `/api/inventory/**`. No business logic. Publish OpenAPI for order and inventory (check the springdoc version supports Boot 4).
- **Why:** One entry point.
- **Check:** All five public endpoints work on port 8090; payment-service is not reachable through it.

### Phase B — Days 4–6: Resilience, Outbox, Kafka

**Step 11 — Timeouts (M5)**
- **Do:** Payment client: connect 1s, read 2s. Each hop shorter than its caller: gateway 5s → order 3s → payment 2s.
- **Why:** No timeout = one slow service blocks all threads of its caller.
- **Check:** With the delay switch on, pay fails after about 2s instead of hanging.

**Step 12 — Circuit breaker (M5)**
- **Do:** Resilience4j breaker named `payment`: window 20, 50% failure or slow rate, slow = 2s, open 30s, 3 trial calls. Fallback answers "pending", never "paid"; order status becomes `PAYMENT_PENDING`.
- **Why:** Fail fast, and never tell the user something false.
- **Check:** After enough slow calls the breaker opens and checkout answers "pending" at once. Until it opens, each call still waits 2s — warm it up before the demo.

**Step 13 — Idempotency-Key (M5)**
- **Do:** Pay requires the header. Store key + result in `idempotency_key`. Same key → stored result. Send the same key on to payment-service.
- **Why:** A retry or double tap must never charge twice.
- **Check:** Two calls, same key → one payment row, same answer. No header → 400.

**Step 14 — Retry (M5)**
- **Do:** Turn on Spring 7 resilient methods. Retry the payment call (3 retries, backoff + jitter) with a concurrency limit. Retry in this one layer only; never on 4xx.
- **Why:** Retry only idempotent calls — Step 13 made it safe.
- **Check:** A short payment blip succeeds on retry; still one payment.

**Step 15 — Finish pending payments (added)**
- **Do:** A small scheduled job retries pending orders with the same idempotency key, then marks them `PAID` or `PAYMENT_FAILED`. Record the decision in an ADR.
- **Why:** The fallback promises "we will retry and notify you".
- **Check:** Delay off → pending orders become paid without user action.

**Step 16 — Transactional Outbox (M6)**
- **Do:** Migration for `outbox_event`. On payment complete: update the order and insert the outbox row in one transaction. A publisher every second: lock the next batch (skip locked), send to the topic, wait for Kafka's confirmation, mark published.
- **Why:** Order and event are saved together, so the event is never lost.
- **Check:** After pay: an outbox row appears, then gets a published time; the message is on the topic.

**Step 17 — Idempotent consumers (M4, M6)**
- **Do:** inventory-service: `processed_event` table; record the event ID first, skip if it exists, then reduce stock — one transaction. Add a dead-letter topic. notification-service: same pattern, store a `notification` row.
- **Why:** Kafka delivers at least once.
- **Check:** The same event twice → stock goes down once.

**Step 18 — Rehearse Kafka down**
- **Do:** Stop Kafka, pay, start Kafka.
- **Check:** Pay succeeds; when Kafka is back, stock updates exactly once.

### Phase C — Days 7–8: Tests

**Step 19 — Unit and slice tests (M7)**
- **Do:** Business rules (a cancelled order cannot be paid and the payment client is never called; same key returns the stored result). Slice tests for controllers and repositories. Use the Boot 4 `-test` starters and `@MockitoBean`.
- **Check:** Under 5 minutes.

**Step 20 — Integration tests, real PostgreSQL and Kafka (M7)**
- **Do:** Replace the generated context-load test with Testcontainers tests. Cover: orders by customer; outbox row in the same transaction as the order; inventory listener applies an event once.
- **Why:** H2 hides PostgreSQL-only problems.
- **Check:** Tests need no local database.

**Step 21 — API version tests (M7)**
- **Do:** With `RestTestClient`: get-order in 1.0 and 2.0; 400 for an unsupported version.
- **Check:** Changing the v1 format breaks a test.

**Step 22 — Contract tests order ↔ payment (M7)**
- **Before you start:** choose the tool (see the decisions table in section 1). The course uses Spring Cloud Contract, which Spring Initializr does not offer for Boot 4.2.
- **Do:** Write the pay contract in payment-service (producer) → generated tests + stub. In order-service (consumer), test the payment client against the stub.
- **Why:** A changed field fails a test before merge.
- **Check:** Rename a field in payment's answer → payment's build fails.

**Step 23 — Security tests 401 / 403 / 404 (M7, M9)**
- **Do:** These need the rules from Step 25 — write them right after it, using mock JWTs. No token → 401; no scope → 403; alice reads bob's order → 404.
- **Check:** All three cases exist for every protected endpoint.

### Phase D — Days 9–10: Keycloak, observability, alerts

**Step 24 — Keycloak (M9)**
- **Do:** Add Keycloak to `compose.yaml` on port 8180. Realm `shop`; users `alice` and `bob`; an app client for login; scopes `orders:read`, `orders:write`, `inventory:read`; audience `shop-api`; service client `order-service` with client credentials and scope `payments:write`. Export the realm for re-import.
- **Check:** A token for alice shows the scopes and the audience.

**Step 25 — Resource server everywhere (M9)**
- **Do:** In the gateway and in every service: issuer + audience, scope per endpoint as in section 5, everything else authenticated, stateless. Common parts go in the platform starter.
- **Why:** Zero trust — a service does not trust the gateway.
- **Check:** Calling a service directly without a token → 401.

**Step 26 — BOLA protection (M9)**
- **Do:** Customer ID comes only from the token subject. Create, list, get and pay all query by owner. Not the owner → 404.
- **Check:** Alice opens bob's order → 404. Then finish Step 23.

**Step 27 — Service token (M9)**
- **Do:** order-service uses its own client-credentials token on the payment client; the secret comes from an environment variable. payment-service requires `payments:write`.
- **Check:** A user token alone cannot call payment-service.

**Step 28 — Lock down Actuator (M9)**
- **Check:** `/actuator/env` and `/actuator/heapdump` → 404 in every service.

**Step 29 — Traces, logs, metrics (M8)**
- **Do:** Add Grafana LGTM to `compose.yaml`. In each service: application name, OTLP endpoint, sampling 100% locally (10% in prod), JSON logs with `traceId`, percentile histograms for HTTP requests. Make the trace continue across the payment call and across Kafka.
- **Why:** If you cannot trace one request end to end, you cannot run microservices.
- **Check:** One pay = one trace: gateway → order → payment, then inventory.

**Step 30 — Dashboard and 2 SLO alerts (M8)**
- **Do:** A dashboard with Rate, Errors, Duration per service. Alerts on checkout: p95 > 500 ms for 10 min; 5xx > 1% for 5 min. A short runbook for each.
- **Check:** You find the slow span in under 5 minutes.

**Step 31 — Rehearse slow payment**
- **Do:** Delay switch on, send pay requests.
- **Check:** "pending" answers, the latency alert fires, other endpoints stay fast.

### Phase E — Days 11–12: Pipeline, Kubernetes, canary

**Step 32 — Build the image once (M10, M3)**
- **Do:** Buildpacks image per service. Tag = short Git SHA, never `latest`. Pinned builder. Non-root.
- **Check:** The same image runs locally and in the cluster; only env vars differ.

**Step 33 — CI pipeline per service (M10, M3, M9)**
- **Do:** One GitHub Actions workflow per service, triggered by changes in that service or `platform/`. Order: tests → build image → smoke test the real image (wait for readiness UP) → secret scan (gitleaks) → image scan (Trivy, fail on critical/high) → push. Decide what the `smoke` profile connects to so readiness can be UP in CI.
- **Why:** Unit tests cannot see image problems (renamed property, new builder).
- **Check:** An image that cannot start never reaches the registry.

**Step 34 — Kubernetes manifests (M3, M8, M10)**
- **Do:** Per service: ConfigMap, Secret (created outside Git), Deployment, Service. In the Deployment: readiness + liveness probes, memory request = limit, CPU request only, JVM max RAM 75%, pre-stop sleep 10s, grace period 45s. Run PostgreSQL, Kafka, Keycloak and LGTM in the cluster too.
- **Check:** All pods Ready; create → pay → stock works through the gateway in the cluster.

**Step 35 — Zero-error restart (M10)**
- **Do:** Keep a small load running and restart the order-service pods.
- **Check:** No failed requests.

**Step 36 — Canary (M10)**
- **Do:** Install Argo Rollouts. Make order-service a Rollout: 10% → pause → 50% → pause → 100%. Without a traffic router the percentage follows pod count, so run enough replicas or add an ingress Rollouts can control. Prepare a deliberately buggy image.
- **Check:** Buggy tag → about 10% of calls fail → abort → all traffic back on the old version.

**Step 37 — GitOps (stretch)**
- **Do:** Let Argo CD apply `deploy/` so every change goes through Git.

### Phase F — Days 13–14: Demo and lessons

**Step 38 — Rehearse the demo** (section 9).
**Step 39 — Run the self-review checklist** (section 9) with evidence for each answer.
**Step 40 — Close the loop:** add each problem you hit to the *Lessons Learned Log* in Notion; tick Module 11 in "My progress"; pick one topic from "What to learn next" (Spring Modulith event externalization follows naturally from the hand-written outbox).

---

## 9. Demo script, self-review, requirement map

### Demo script (15 min, course)

| # | Demo step | Built in |
| --- | --- | --- |
| 1 | Login as alice → create order → pay → stock goes down | Steps 7, 13, 16, 17, 24 |
| 2 | Open the trace of that payment in Grafana | Step 29 |
| 3 | Alice opens bob's order → 404 | Step 26 |
| 4 | Slow payment → "pending" at once, alert fires | Steps 12, 30, 31 |
| 5 | Stop Kafka → pay works → start Kafka → stock updates once | Steps 16–18 |
| 6 | v1.0 and v2.0 clients call the same URL | Step 7 |
| 7 | Buggy version → canary 10% → rollback | Step 36 |

Prepare before: tokens for alice and bob, one order owned by bob, seed stock, a warmed-up circuit breaker, the buggy image already pushed.

### Self-review checklist (course)

| Area | Question |
| --- | --- |
| Design | Clear boundaries? No shared DB? |
| APIs | Old version still works? Errors are ProblemDetail? |
| Resilience | Slow payment → checkout still answers in < 2s? |
| Data | No lost or duplicated effects? |
| Testing | Integration + contract + 401/403/404 green? |
| Observability | Find the slow span in under 5 minutes? |
| Security | BOLA → 404? Actuator closed? Scan green? |
| Delivery | Restart pods → zero errors? Canary rollback works? |

### Requirement → step map (course, Module 11 section 1)

| Requirement | Steps |
| --- | --- |
| Context map + ADR (M1) | 2 |
| All services use `shop-parent` + platform starter (M2) | 3, 4, 6 |
| Same image every env · no secrets in Git (M3) | 1, 6, 32, 33, 34 |
| API v1 + v2 · gateway · OpenAPI (M4) | 7, 10 |
| Timeouts · circuit breaker · Idempotency-Key (M5) | 11–14 |
| DB per service · Flyway · Outbox (M6) | 5, 7, 8, 16, 17 |
| Integration + contract + security tests (M7) | 19–23 |
| Traces · dashboards · 2 SLO alerts (M8) | 29, 30 |
| JWT · BOLA → 404 · Actuator closed (M9) | 24–28 |
| Pipeline · smoke test · canary (M10) | 32–36 |
