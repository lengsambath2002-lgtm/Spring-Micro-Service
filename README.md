# ShopApp — Spring Boot microservices capstone (Module 11)

A learning project that follows the course *Spring Boot Microservices Playbook*. The goal is the Module 11 final project: an online shop made of four services and a gateway.

This README is the **flow to do by hand**. It has no code. Each step says which part of the course it applies, what the idea is, what to do, and how to check it.

| Document | Use it for |
| --- | --- |
| This README | The order of work, step by step |
| [docs/module-11-final-project-flow.md](docs/module-11-final-project-flow.md) | The full reference: services, databases, schema, endpoints, events, all 40 steps with the reason for each |
| [docs/context-map.md](docs/context-map.md) | Who owns what, and which links are HTTP or events |
| [docs/adr/0001-service-boundaries.md](docs/adr/0001-service-boundaries.md) | Why the app is split into these services |

---

## 1. Where the project is now

| Item | State |
| --- | --- |
| Code | One empty Spring Boot app (`com.lsb.springmicroservice`). It builds and its one test passes |
| Versions | Spring Boot 4.2.0 · Gradle 9.9.3 · Java 25 |
| Tools on this Mac | JDK 25 (Temurin), Docker + Compose, `kubectl`, kind, Argo Rollouts plugin — all installed |
| Done | Step 1 (tools, Git) and Step 2 (context map, ADR) |
| Next | Part A below |

## 2. What you are building

| Module | Kind | Port | Database (port) |
| --- | --- | --- | --- |
| `platform/shop-parent` | Versions only | — | — |
| `platform/shop-platform-starter` | Shared library | — | — |
| `api-gateway` | App | 8090 | — |
| `order-service` | App | 8091 | `orders` (5441) |
| `payment-service` | App | 8092 | `payments` (5442) |
| `inventory-service` | App | 8093 | `inventory` (5443) |
| `notification-service` | App | 8094 | `notifications` (5444) |

Kafka runs on 9092.

These ports are not the usual 8080 / 5432. Another project on this Mac already uses 8080, 8081, 5433 and 3000, so ShopApp stays out of its way.

## 3. Rules for the whole project

1. One database per service. No service reads another service's tables.
2. Versions are written in one place only. No module names its own Spring version.
3. No URL, user or password is hard-coded. They come from the environment; laptop values live in a `local` profile.
4. Secrets never go into Git.
5. After every step: build, check, commit.

---

## Part A — Turn the single app into 7 modules

**Course:** Module 2 — Project Standards, sections 1–3.

**Idea:** every service must look and work the same — same versions, same structure, same errors. Then anyone can work on any service, and an upgrade is cheap. The course does this with a parent POM (`shop-parent`) and a shared starter (`shop-platform-starter`). This project uses Gradle, so the same two ideas are built with Gradle tools.

Do the steps in order. Do not start the next one until the check passes.

### A1. Put the versions in one place

**Do**
1. Create a `gradle.properties` file in the project root with three values: Spring Boot version `4.2.0`, Spring Cloud version `2026.0.0`, Java version `25`.
2. In `settings.gradle`, add a plugin-management section that gives the Spring Boot plugin its version from that property. After this, a module can apply the Spring Boot plugin without writing a version.

**Check:** `./gradlew build` is still green.

### A2. Register the 7 modules

**Do**
1. In `settings.gradle`, include the 7 module paths from the table in section 2 (the two platform modules sit under `platform`).
2. Create the 7 folders.

**Check:** `./gradlew projects` lists all 7.

### A3. Make the root project a plain container

**Do**
1. Rewrite the root `build.gradle` so the root no longer builds an app. Remove its plugins and dependencies.
2. In their place, configure what every module shares: group `com.lsb`, a version, the Maven Central repository.
3. For every module that uses Java, also share: the Java toolchain (from the property), the JUnit platform for tests, and the rule "take dependency versions from `shop-parent`".

**Check:** the root has no `plugins` that build a jar. (The build will not pass again until A6 — that is expected.)

### A4. Create `platform/shop-parent`

**Do**
1. Give it a build file that uses Gradle's **Java platform** plugin (a module that holds versions only).
2. Make it import two version lists (BOMs): Spring Boot's dependencies and Spring Cloud's dependencies, each with the version from `gradle.properties`.
3. No source code in this module.

**Why:** this is the Gradle form of the course's `shop-parent` POM. To upgrade Spring, you change one number.

### A5. Create `platform/shop-platform-starter`

**Do**
1. Give it a build file that uses the **Java library** plugin (a library, not a runnable app).
2. Give it these starters, exposed to the modules that use it: web MVC, validation, Actuator.
3. No source code yet. The shared error handler comes in Step 4.

**Do not add yet:** the OpenTelemetry starter and the security starter. With them, every service would ask for a trace collector and a token before those exist. They come in Steps 25 and 29.

### A6. Create the four services

Create them in this order: `payment-service`, `inventory-service`, `notification-service`, `order-service`. For each one:

**Do**
1. **Build file:** apply the Java plugin and the Spring Boot plugin (no version). Add the dependencies from the table below.
2. **Main class:** one class in package `com.lsb.shop.<name>` — `payment`, `inventory`, `notification`, `order`. For `order-service`, move the existing main class there and rename it.
3. **`application.yml`:** the application name (same as the module), the port, the database URL / user / password as environment placeholders, JPA set to "validate" with open-in-view off. Then a `local` profile section with the laptop database values from section 2 (user and password = the database name).
4. **Migrations folder:** an empty Flyway migrations folder under the resources.
5. **Startup test:** one test that starts the whole application against a real PostgreSQL 17 container (Testcontainers with a service connection). For `order-service`, move the existing test there and change it.

| Dependency | payment | inventory | notification | order |
| --- | --- | --- | --- | --- |
| The platform starter (as a project dependency) | ✔ | ✔ | ✔ | ✔ |
| Spring Data JPA starter | ✔ | ✔ | ✔ | ✔ |
| Flyway starter + Flyway's PostgreSQL module | ✔ | ✔ | ✔ | ✔ |
| PostgreSQL driver (runtime only) | ✔ | ✔ | ✔ | ✔ |
| Kafka starter | | ✔ | ✔ | ✔ |
| Spring Cloud circuit breaker (Resilience4j) starter | | | | ✔ |
| Configuration processor (annotation processor) | | | | ✔ |
| Test: web MVC test starter, Data JPA test starter | ✔ | ✔ | ✔ | ✔ |
| Test: Spring Boot Testcontainers, Testcontainers JUnit + PostgreSQL | ✔ | ✔ | ✔ | ✔ |
| Test: Kafka test starter, Testcontainers Kafka | | ✔ | ✔ | ✔ |

Notes for Spring Boot 4:
- The web starter is named `spring-boot-starter-webmvc` (not `-web`).
- Flyway needs `spring-boot-starter-flyway`; the Flyway core library alone no longer switches it on.
- In Testcontainers 2 the PostgreSQL container class is in the package `org.testcontainers.postgresql`.

**Check after each service:** build only that module — for example `./gradlew :payment-service:build`. Docker must be running. The startup test must pass.

### A7. Create `api-gateway`

**Do**
1. Build file: Java plugin, Spring Boot plugin, the platform starter, and the Spring Cloud Gateway **Server Web MVC** starter. Test: the web MVC test starter.
2. Main class in package `com.lsb.shop.gateway`.
3. `application.yml`: name `api-gateway`, port 8090. No routes yet — they come in Step 10.
4. A plain startup test (no database needed).

**Check:** `./gradlew :api-gateway:build` is green.

### A8. Remove the old app

**Do**
1. Make sure the old main class and test are now in `order-service`.
2. Delete the root `src` folder, including the old `application.properties`.

**Check:** `./gradlew build` is green for all 7 modules, with 5 startup tests passing. The first full build takes a few minutes.

**Commit.**

---

## Part B — Local infrastructure (Step 5)

**Course:** Module 6, section 1 (database per service) and Module 3, section 4 (the `local` profile).

**Idea:** each service gets its own database, so no service can depend on another one's tables. Laptop-only values live in the `local` profile; without it the app must refuse to start.

### B1. Write `compose.yaml` in the project root

**Do**
1. Four PostgreSQL 17 containers, one per service. For each: database name, user and password all equal to the database name (`orders`, `payments`, `inventory`, `notifications`); the host port from section 2 mapped to the container's 5432; its own named volume; a health check.
2. One Kafka container (the Apache Kafka image, single node, no ZooKeeper) on port 9092, with a health check.
3. Bind every published port to `127.0.0.1` so nothing is reachable from the network.
4. Pin image versions. Do not use `latest`.

**Check**

| Command | Expected |
| --- | --- |
| `docker compose up -d` | 5 containers start |
| `docker compose ps` | All 5 are "healthy" |

### B2. Start every service by hand

**Do:** with the containers running, start each service with the `local` profile — one terminal each, or IntelliJ run configurations.

| Service | Command | Health URL |
| --- | --- | --- |
| payment-service | `SPRING_PROFILES_ACTIVE=local ./gradlew :payment-service:bootRun` | `http://localhost:8092/actuator/health` |
| inventory-service | `SPRING_PROFILES_ACTIVE=local ./gradlew :inventory-service:bootRun` | `http://localhost:8093/actuator/health` |
| notification-service | `SPRING_PROFILES_ACTIVE=local ./gradlew :notification-service:bootRun` | `http://localhost:8094/actuator/health` |
| order-service | `SPRING_PROFILES_ACTIVE=local ./gradlew :order-service:bootRun` | `http://localhost:8091/actuator/health` |
| api-gateway | `SPRING_PROFILES_ACTIVE=local ./gradlew :api-gateway:bootRun` | `http://localhost:8090/actuator/health` |

**Check**
1. Every health URL answers `UP`.
2. Start one database service **without** the `local` profile: it must refuse to start. (The error is a long stack trace for now; Step 6 makes it a clear message.)

**Stop:** Ctrl+C in each terminal, then `docker compose down`. Add `-v` to also delete the data.

**Commit.**

Memory note: Docker has about 3.8 GB on this Mac. The databases and Kafka use about 450 MB together. Later, do not run Keycloak, Grafana and a Kubernetes cluster all at once with all five services.

---

## Part C — Implement the project, step by step, with the course explained

Every step has the same four parts:

- **Course** — the module and section where the idea and the code example are.
- **Idea** — what the course teaches here, in plain words.
- **Do** — what to build in this project.
- **Check** — how you know it works.

Where the course and this project differ (Gradle instead of Maven, Spring Boot 4.2, other ports), the step says so.

### How the course maps to the steps

| Course module | Main idea | Steps |
| --- | --- | --- |
| 0 — Introduction | The big picture of one "Pay" tap; the 10 golden rules | All |
| 1 — Service Design | Split by business job; one service = one owner = one database | 2 |
| 2 — Project Standards | Same versions, same structure, same errors in every service | 3, 4, 6 |
| 3 — Configuration & Secrets | Build once, run everywhere; only config changes | 5, 6 |
| 4 — APIs & Communication | HTTP when you need the answer now, events to tell others | 7–10, 16, 17 |
| 5 — Resilience | One failing service must not take down the rest | 11–15 |
| 6 — Data Management | Each service owns its data and changes it safely | 7, 8, 16–18 |
| 7 — Testing | Real infrastructure in tests; contracts between services | 19–23 |
| 8 — Observability | Logs = why, metrics = is something wrong, traces = where | 29–31 |
| 9 — Security | Zero trust: every service checks for itself | 24–28 |
| 10 — Build, Deploy & Operate | Small changes, often, safely | 32–37 |
| 11 — Final Project | Put it all together and demo it | 38–40 |

---

### Phase A — Platform, services, gateway, versioning (days 1–3)

#### ✅ Step 1 — Tools and Git *(done)*

#### ✅ Step 2 — Context map and ADR *(done)*
- **Course:** Module 1, sections 1–4.
- **Idea:** A *bounded context* is a part of the business where each word has one meaning. "Order" means the full order in Ordering, but only an amount in Payments. Split services by business job, never by technical layer. Before creating a service, ask four questions: clear owner? owns its data? deploys alone? can be supported?
- **Result:** [docs/context-map.md](docs/context-map.md) and [docs/adr/0001-service-boundaries.md](docs/adr/0001-service-boundaries.md).

#### Step 3 — `shop-parent`: versions in one place
- **Course:** Module 2, section 1. Also *Upgrade Paths → Boot 4.1 → 4.2*.
- **Idea:** If every service picks its own Spring version, a security fix takes weeks (the course's Log4Shell story: 30 services, 6 versions). With one shared version list, you change one line and rebuild.
- **Do:** Part A, steps A1–A4. This project uses Gradle, so `shop-parent` is a Java-platform module instead of a parent POM.
- **Also do (Boot 4.2 checklist):** never use `RestTemplate` — use `RestClient` and `RestTestClient`; remember the forwarded-headers property was renamed (needed for the gateway); pin the image builder version in Step 32.
- **Check:** no module writes a Spring version; `./gradlew build` is green.
- **Mistake to avoid:** pinning a Spring version inside one service.

#### Step 4 — Platform starter: shared behaviour
- **Course:** Module 2, sections 2 and 6. Module 4, section 4.
- **Idea:** Every service must answer errors in the same format, so the frontend needs one error handler and support can search logs with one ID. The format is `ProblemDetail` (a web standard) plus a `traceId`. Shared code lives in one starter and is loaded automatically — no copy-paste.
- **Do:**
  1. In `shop-platform-starter`, create one auto-configuration class and register it in the auto-configuration imports file under `META-INF/spring`.
  2. Add a shared "not found" exception and a shared error handler that turns it into a 404 `ProblemDetail` with a `traceId` property.
  3. Also handle validation errors → 400 in the same format.
  4. Mark each bean "only if the service has not defined its own", so a service can override it.
  5. Put shared default settings here: only `health` and `info` exposed from Actuator, health probes on, graceful shutdown with a 30-second limit.
- **Check:** in any service, add a temporary endpoint that throws the not-found exception. The answer is a 404 with `type`, `title`, `status`, `detail`, `instance`. (`traceId` gets a value after Step 29.) Remove the endpoint.
- **Mistake to avoid:** a different error shape per service.

#### Step 5 — Local infrastructure
- **Course:** Module 6, section 1. Module 7 real-world story.
- **Idea:** One database per service. A shared database lets one team's table change break another team's service — "shared databases quietly rebuild the monolith". And always develop against the real PostgreSQL, not H2: the course's story is tests green on H2, production broken on PostgreSQL.
- **Do:** Part B.
- **Check:** 5 healthy containers; every service answers UP.

#### Step 6 — Service skeletons and typed config
- **Course:** Module 2, sections 3–6. Module 3, sections 1–4.
- **Idea:** *Build once, run everywhere.* The same build runs on a laptop, in staging and in production; only configuration is different. So nothing environment-specific may be inside the code. Settings are grouped in typed, validated records: if a value is missing, the app refuses to start and says which one. "Works on dev, fails on prod" is almost always a config problem.
- **Do:**
  1. Part A, steps A6–A8.
  2. In each service create the packages `api`, `application`, `domain`, `infrastructure`, `config`.
  3. Mark each service's base package as null-safe (JSpecify `@NullMarked`).
  4. In `order-service`, create a typed, validated config record for the payment settings: base URL (must not be blank) and timeout (must be set). Turn on config-properties scanning. In `application.yml` the base URL is an environment placeholder and the timeout is `2s`; the `local` profile sets the URL to `http://localhost:8092`.
- **Check:** start `order-service` with no profile → it stops at startup and names the missing value clearly.
- **Mistakes to avoid:** `@Value` scattered everywhere; field injection (use constructors only); a different build per environment.

#### Step 7 — order-service: tables and API v1 + v2
- **Course:** Module 2, section 4. Module 4, sections 2–4. Module 6, section 2. Module 11, sections 3–4.
- **Idea — API versioning:** mobile apps cannot all update at once. If the backend changes a field's type without a version, old apps crash (the course's story: `amount` changed from a number to an object, 60% of users broken for 2 days). Spring Framework 7 picks the method by an `API-Version` header, so old and new clients use the same URL.
- **Idea — migrations:** the database schema is changed only by numbered Flyway files. Never edit a file that has already run; add a new one. JPA only *validates* the schema.
- **Do:**
  1. Migration 1: tables `orders` and `order_items` (columns in the guide, section 4.1). Migration 2: a small `sku_price` table with a few seed prices.
  2. Entities in `domain`, repositories in `infrastructure`.
  3. Request and response records in `api`, with validation: SKU not blank, quantity above zero. Never return an entity.
  4. Config: API version from header `API-Version`, supported `1.0` and `2.0`, default `1.0`.
  5. Endpoints: create order (version 2.0); list orders with `page` and `size` (2.0); get one order in **two** versions — 1.0 returns the amount as a number, 2.0 returns it as an object with value and currency.
  6. For now use a fixed customer ID. Step 26 replaces it with the token's user.
- **Check:** the same URL gives two formats depending on the header; version `3.0` → 400; empty SKU → 400 `ProblemDetail`; the list is always paged.
- **Mistakes to avoid:** returning a list with no limit; exposing entity fields the client should not see.

#### Step 8 — payment, inventory, notification basics
- **Course:** Module 6, section 1. Module 11, section 2.
- **Idea:** Each service owns its tables. Payment knows only an order number and an amount — it has no link to the orders table, only a number it was told.
- **Do:**
  1. `payment-service`: migration for `payments`; one endpoint that charges an order (order ID, amount, currency in; payment ID and status `PAID` out). Add a config value "artificial delay" that makes it answer slowly — default zero. It is for the demo in Step 31.
  2. `inventory-service`: migration for `stock` with a few seed SKUs; an endpoint that returns the stock of one SKU (version 1.0).
  3. `notification-service`: migration for `notification`. No endpoints.
- **Check:** call each service directly on its own port (8092, 8093) and get an answer.

#### Step 9 — order-service calls payment-service
- **Course:** Module 4, section 6.
- **Idea:** New code declares the remote API as a Java interface (an *HTTP Service Client*). Spring writes the HTTP calling code. This replaces OpenFeign and `RestTemplate`. The base URL comes from configuration, so the same build works everywhere.
- **Do:** in `order-service`, declare the payment client interface with one "pay" method and register it in a client group named `payment`. Its base URL is the value from Step 6. Add a first version of the pay endpoint that calls it and marks the order `PAID`.
- **Check:** pay an order → a row appears in the `payments` database and the order is `PAID`.

#### Step 10 — Gateway routes and OpenAPI
- **Course:** Module 4, sections 2 and 5.
- **Idea:** The gateway is the single door: it checks tokens, routes requests and limits rates. It holds **no business logic**. Internal services such as payment are not routed at all.
- **Do:**
  1. In `api-gateway`, add two routes: paths under `/api/orders/` go to order-service, paths under `/api/inventory/` go to inventory-service. Target addresses come from environment placeholders, with `local` values `localhost:8091` and `localhost:8093`.
  2. Note: the property prefix is the *server webmvc* one — the course points out that Spring Cloud changed it.
  3. Publish OpenAPI documentation for order-service and inventory-service. First confirm the springdoc version supports Spring Boot 4.
- **Check:** all five public endpoints work through port 8090; a payment path through the gateway gives 404.
- **Mistake to avoid:** putting rules or data mapping in the gateway.

**End of Phase A:** create an order → read it in v1 and v2 → read stock, all through the gateway. Commit.

---

### Phase B — Resilience, Outbox, Kafka (days 4–6)

#### Step 11 — Timeouts on every hop
- **Course:** Module 5, sections 1 and 3. Golden rule 3.
- **Idea:** If payment takes 30 seconds and there is no timeout, every thread of order-service ends up waiting. Then even "view cart" stops. This is a *cascading failure*. A timeout turns a full outage into one slow feature. Each hop's timeout must be shorter than its caller's.
- **Do:** payment client: connect timeout 1s, read timeout 2s. Gateway → order: 5s. Order's own request handling: 3s. So 5s → 3s → 2s.
- **Check:** set the payment delay to 10s → the pay call fails after about 2s; other endpoints stay fast.
- **Mistake to avoid:** any remote call without a timeout.

#### Step 12 — Circuit breaker with an honest fallback
- **Course:** Module 5, section 5.
- **Idea:** Like the breaker in a house. **Closed** = normal. If half the calls fail or are slow, it **opens**: calls are stopped at once and a fallback answers. After 30 seconds it is **half-open** and lets a few test calls through. The fallback must be honest: say "pending", never "paid".
- **Do:**
  1. Configure a breaker named `payment`: window of 20 calls, opens at 50% failures or 50% slow calls, slow means over 2s, stays open 30s, 3 test calls when half-open.
  2. Wrap the payment call in it. The fallback returns a "pending" result and sets the order to `PAYMENT_PENDING`.
- **Check:** with the delay on, after enough slow calls the answer is "pending" and comes back at once.
- **Know this:** until the breaker opens, each call still waits the full 2s. Warm it up before the demo.

#### Step 13 — Idempotency-Key on pay
- **Course:** Module 5, section 6.
- **Idea:** *Idempotent* = doing it twice has the same result as once. The app creates one key per tap on Pay and sends the same key again when it retries. The server stores key + result; the same key returns the stored result instead of charging again.
- **Do:**
  1. New migration: table `idempotency_key` (key, customer, stored response, time).
  2. The pay endpoint requires the `Idempotency-Key` header. Missing → 400.
  3. Same key again → return the stored result without calling payment.
  4. Send the key on to payment-service and store it there with a unique rule, so payment is safe too.
- **Check:** pay twice with the same key → one row in `payments`, the same answer twice.

#### Step 14 — Retry, only where it is safe
- **Course:** Module 5, section 4. Golden rule 4.
- **Idea:** Retry helps with short network blips. But retrying something that is not idempotent can charge twice. *Jitter* adds a random wait so all servers do not retry at the same moment. Retry in one layer only — retries on top of retries multiply the load.
- **Do:** switch on Spring 7 resilient methods. On the payment call: up to 3 retries, waits of 200 → 400 → 800 ms with jitter, and at most 10 calls at the same time. Do not retry 4xx answers.
- **Check:** a short payment failure succeeds on retry, and there is still exactly one payment (thanks to Step 13).
- **Mistakes to avoid:** retrying 4xx; retrying before Step 13 exists.

#### Step 15 — Finish pending payments
- **Course:** Module 5, section 5 (the fallback's promise). This step is not spelled out in the course.
- **Idea:** The fallback said "we will retry and notify you". Something must keep that promise.
- **Do:** a small scheduled job in order-service picks up `PAYMENT_PENDING` orders and tries the payment again with the **same** idempotency key, then sets `PAID` or `PAYMENT_FAILED`. Write a short ADR for this decision.
- **Check:** turn the delay off → pending orders become paid on their own.

#### Step 16 — Transactional Outbox
- **Course:** Module 6, section 4. Module 4, section 7.
- **Idea:** The problem: the order is saved in the database, then Kafka is down — the event is lost and stock is never reduced. The fix: write the order change **and** an "outbox" row in the same transaction. Both are saved or neither is. A separate publisher reads unsent rows and sends them to Kafka later. If Kafka is down, the event simply waits in the database.
- **Do:**
  1. New migration: table `outbox_event` with an index on unsent rows.
  2. When payment completes: in **one** transaction, set the order to `PAID` and insert an outbox row of type `OrderCompleted`.
  3. The event carries: event ID, order ID, lines (SKU + quantity), time.
  4. A publisher runs every second: locks the next batch with "skip locked" (so two instances never take the same row), sends each to topic `shop.orders.order-completed.v1` with the order ID as key, waits for Kafka's confirmation, then marks the row published.
  5. Add the Kafka address to config as an environment placeholder; `local` value `localhost:9092`.
- **Check:** after a pay, an outbox row appears, soon gets a published time, and the message is on the topic.
- **Mistake to avoid:** sending to Kafka directly inside the transaction.
- **Topic naming rule from the course:** domain.aggregate.event.version.

#### Step 17 — Idempotent consumers
- **Course:** Module 6, section 5. Module 4, section 7.
- **Idea:** Kafka promises delivery *at least once*, so the same event can arrive twice. The consumer first records the event ID; if it was already there, it skips. Recording and the work happen in one transaction.
- **Do:**
  1. `inventory-service`: migration for `processed_event`. A listener on the topic (group `inventory-service`) inserts the event ID; if nothing was inserted, stop; otherwise reduce stock for each line.
  2. Add a dead-letter topic for messages that keep failing.
  3. `notification-service`: the same pattern (group `notification-service`); store one `notification` row.
- **Check:** publish the same event twice by hand → stock goes down once, one notification.
- **Rule for event changes:** only add fields, never remove. A breaking change is a new topic ending in `.v2`.

#### Step 18 — Rehearse "Kafka is down"
- **Course:** Module 0, section 4 (the table "what can go wrong").
- **Do:** stop the Kafka container, pay an order, start Kafka again.
- **Check:** pay still succeeds; when Kafka is back, the outbox empties and stock changes exactly once.

**End of Phase B:** create → pay → stock goes down, even with a slow payment or a stopped Kafka. Commit.

---

### Phase C — Tests (days 7–8)

The course's test pyramid: many fast unit tests at the bottom, then integration tests with real infrastructure, then contract tests between services, and very few end-to-end tests at the top.

#### Step 19 — Unit and slice tests
- **Course:** Module 7, sections 2–3.
- **Idea:** Unit tests check business rules with no Spring and no database. Slice tests start one layer only (web or JPA).
- **Do:** test the rules: a cancelled order cannot be paid **and** the payment client is never called; the same idempotency key returns the stored result; the fallback gives "pending". Use the Spring Boot 4 `-test` starters; note `@MockBean` is now `@MockitoBean`.
- **Check:** these run in well under 5 minutes.

#### Step 20 — Integration tests with real PostgreSQL and Kafka
- **Course:** Module 7, section 4. Golden rule 8.
- **Idea:** Testcontainers starts the real database in Docker for the test and removes it afterwards. A *service connection* wires the app to it, so no URL or password is written in tests.
- **Do:** tests for: orders found by customer; the outbox row is written in the same transaction as the order change (and neither is saved when it fails); the inventory listener applies one event once even when it is delivered twice.
- **Check:** the tests need nothing running except Docker.
- **Mistake to avoid:** H2 instead of PostgreSQL; mocking everything.

#### Step 21 — API version tests
- **Course:** Module 7, section 2 (API level).
- **Do:** with `RestTestClient`, test get-order with version 1.0 and with 2.0, and a 400 for an unsupported version.
- **Check:** changing the v1 answer shape makes a test fail.

#### Step 22 — Contract tests order ↔ payment
- **Course:** Module 7, section 5.
- **Idea:** A *contract* is a written agreement between two services: this request gets this answer. The producer (payment) must pass tests generated from it. The consumer (order) tests against a stub made from the same contract. If one side changes a field, a test fails **before** merge. This is what makes it safe to deploy services separately.
- **Before you start:** choose the tool. The course uses Spring Cloud Contract, which Spring Initializr does not offer for Spring Boot 4.2. Options: look for a Boot 4.2 release of its replacement ("Stubborn Contract"), use Pact, or move down to Boot 4.1.3.
- **Do:** write the pay contract; make payment-service pass it; test order-service's payment client against the stub.
- **Check:** rename a field in payment's answer → payment's build fails.

#### Step 23 — Security tests 401 / 403 / 404
- **Course:** Module 7, section 6.
- **Do after Step 26.** With mock tokens, for every protected endpoint: no token → 401; token without the scope → 403; alice reading bob's order → 404.
- **Check:** all three cases exist and pass.

**How tests run in CI (course, Module 7 section 7):** unit + slice on every change in under 5 minutes; integration + contract on every change in under 10 minutes; end-to-end and load tests nightly.

---

### Phase D — Keycloak, observability, alerts (days 9–10)

#### Step 24 — Keycloak
- **Course:** Module 9, sections 1–2.
- **Idea:** Tokens are issued by one identity provider. The app gets a user token; order-service gets its own *service* token to call payment.
- **Do:** add Keycloak to `compose.yaml` on port 8180. Create: realm `shop`; users `alice` and `bob`; a client for the app; scopes `orders:read`, `orders:write`, `inventory:read`; audience `shop-api`; a service client `order-service` with the client-credentials grant and scope `payments:write`. Export the realm so it can be imported again.
- **Check:** get a token for alice and see the scopes and the audience inside it.

#### Step 25 — Check the token in the gateway and in every service
- **Course:** Module 9, section 3.
- **Idea:** *Zero trust*: the network is not a security boundary. The gateway checks the token, and order-service checks it **again**. Each endpoint needs a scope. Anything without a rule still needs a login — deny by default.
- **Do:**
  1. Add the resource-server starter to the platform starter. On Boot 4.2 its name is `spring-boot-starter-security-oauth2-resource-server`.
  2. In each service and the gateway: issuer address and audience in config.
  3. Security rules as in the endpoint table of the guide (section 5.1); everything else authenticated; no sessions.
- **Check:** call order-service directly on 8091 with no token → 401.

#### Step 26 — Owner check (BOLA protection)
- **Course:** Module 9, sections 3 and 6.
- **Idea:** BOLA is risk number 1 in the OWASP API list: a user changes `/orders/1001` to `/orders/1002` and sees another person's order. The token was valid — the app just never checked the owner. The fix: take the customer ID from the token, never from the URL or body, and search "by ID **and** owner". Not the owner → 404, so the user cannot even learn that the order exists.
- **Do:** replace the fixed customer ID from Step 7 with the token's subject in create, list, get and pay.
- **Check:** alice opens bob's order → 404. Then do Step 23.
- **Mistake to avoid:** reading a user ID from the request body.

#### Step 27 — Service token from order-service to payment-service
- **Course:** Module 9, section 4.
- **Do:** add the OAuth2 client starter to order-service. Register a client named `payment` with the client-credentials grant; the client secret comes from an environment variable. Mark the payment client interface to use that registration. payment-service requires scope `payments:write`.
- **Check:** a user token alone cannot call payment-service.

#### Step 28 — Actuator shows only health and info
- **Course:** Module 9, section 5.
- **Check:** `/actuator/env` and `/actuator/heapdump` give 404 in every service.

#### Step 29 — Traces, logs, metrics
- **Course:** Module 8, sections 1–5.
- **Idea:** Three pillars. **Logs** answer "why?", **metrics** answer "is something wrong?", **traces** answer "where?". One request gets one trace ID that follows it through every service, and the ID is in every log line. The course's story: without tracing, 3 engineers and 4 hours; with tracing, one click and 5 minutes.
- **Do:**
  1. Add the OpenTelemetry starter to the platform starter.
  2. Add the Grafana LGTM container to `compose.yaml`. Publish its UI on **3100** (3000 is taken on this Mac) and the OTLP ports 4317 / 4318.
  3. Shared settings: JSON logs in ECS format; trace sampling 100% locally (10% in production); the OTLP address; percentile histograms for HTTP server requests.
  4. Make sure the trace continues over the payment call and through Kafka into inventory.
- **Check:** pay once, open Grafana → Explore → Tempo: one trace shows gateway → order → payment, then inventory. An error answer's `traceId` finds the logs.
- **Probe rule:** liveness = "is the process alive?" and must **not** check the database (a short database problem would restart every pod). Readiness = "ready for traffic?" and does check it.

#### Step 30 — Dashboard and 2 SLO alerts
- **Course:** Module 8, sections 2 and 6.
- **Idea:** An SLO is a quality target. Alert on what users feel (slow or failing checkout), not on CPU alone. The debugging flow is: alert → dashboard (which service?) → trace (which step?) → logs (why?).
- **Do:** one dashboard per service with Rate, Errors, Duration. Two alerts on checkout: 95th-percentile latency above 500 ms for 10 minutes; 5xx errors above 1% for 5 minutes. A short runbook for each.
- **Check:** you can find a slow step in under 5 minutes.
- **Mistake to avoid:** using an order ID as a metric tag.

#### Step 31 — Rehearse "payment is slow"
- **Do:** turn the payment delay on and send pay requests.
- **Check:** checkout answers "pending", the latency alert fires, other endpoints stay fast.

---

### Phase E — Pipeline, Kubernetes, canary (days 11–12)

#### Step 32 — Build each image once
- **Course:** Module 10, section 2. Module 3, section 1.
- **Idea:** One image, identical in every environment. Its tag is the Git commit ID, so you always know exactly which code is running and can roll back to an exact version. Never `latest`.
- **Do:** build each service image with Buildpacks (the Gradle task is `bootBuildImage`). Tag with the short commit ID. Pin the builder version. The image must not run as root.
- **Check:** the same image runs on the laptop and in the cluster; only environment values differ.

#### Step 33 — CI pipeline with a smoke test
- **Course:** Module 10, sections 1 and 3. Module 3, section 6. Module 9, section 5.
- **Idea:** The pipeline is commit → test → build image → smoke test → scan → push. The *smoke test* starts the real image and waits for readiness to be UP. Unit tests cannot see image problems, such as a renamed property after a Spring upgrade.
- **Do:** one GitHub Actions workflow per service, triggered by changes in that service or in `platform/`. Steps: tests; build image; start the image and wait for readiness; secret scan (gitleaks); image scan (Trivy, fail on critical or high); push to the registry. Decide what the `smoke` profile connects to so readiness can be UP.
- **Check:** an image that cannot start never reaches the registry.

#### Step 34 — Kubernetes manifests
- **Course:** Module 10, section 4. Module 3, section 5.
- **Idea:** Non-secret settings go in a ConfigMap; secrets come from a secret store and are never in Git. Java gets 75% of the container memory for its heap. Memory request equals limit; CPU has only a request.
- **Do:** create a kind cluster. For each service: ConfigMap, Secret (created by command, not committed), Deployment, Service. In the Deployment: readiness and liveness probes, the memory and CPU rules above, a pre-stop wait of 10 seconds, a termination grace period of 45 seconds. Run PostgreSQL, Kafka, Keycloak and Grafana in the cluster too.
- **Check:** all pods are Ready; create → pay → stock works through the gateway in the cluster.

#### Step 35 — Restart with zero errors
- **Course:** Module 10, section 5.
- **Idea:** *Graceful shutdown*: stop taking new requests, finish the ones in progress, then exit. The pre-stop wait gives the load balancer time to stop sending traffic first.
- **Do:** keep a small load running and restart the order-service pods.
- **Check:** no failed request.

#### Step 36 — Canary deploy and rollback
- **Course:** Module 10, section 6.
- **Idea:** Send 10% of traffic to the new version and watch errors and latency. Good → 50% → 100%. Errors rise → go back. A bug then touches few users. The course's story: monthly releases of 200 commits versus daily small ones that roll back in 10 minutes.
- **Do:** install the Argo Rollouts controller in the cluster. Change order-service from a Deployment to a Rollout with steps 10% → wait → 50% → wait → 100%. Without a traffic router the percentage follows the number of pods, so run enough replicas or add an ingress that Rollouts can control. Prepare an image with a deliberate bug.
- **Check:** deploy the buggy image → about 10% of calls fail → abort → all traffic is on the old version again.

#### Step 37 — GitOps (optional)
- **Course:** Module 10, section 6.
- **Idea:** Every change to the cluster goes through Git. Nobody edits production by hand.
- **Do:** let Argo CD apply the `deploy/` folder.

---

### Phase F — Demo and lessons (days 13–14)

#### Step 38 — Rehearse the 15-minute demo
- **Course:** Module 11, section 5.

| # | Show | It proves |
| --- | --- | --- |
| 1 | Log in as alice → create order → pay → stock goes down | The whole flow |
| 2 | Open the trace of that payment in Grafana | Observability |
| 3 | Alice opens bob's order → 404 | Owner check |
| 4 | Slow payment → "pending" at once, the alert fires | Timeouts, breaker, alerts |
| 5 | Stop Kafka → pay works → start Kafka → stock changes once | Outbox, idempotent consumer |
| 6 | A v1.0 client and a v2.0 client call the same URL | API versioning |
| 7 | Buggy version → canary at 10% → rollback | Safe delivery |

Prepare first: tokens for alice and bob, one order owned by bob, seed stock, a warmed-up breaker, the buggy image already pushed.

#### Step 39 — Self-review
- **Course:** Module 11, section 6.

| Area | Question |
| --- | --- |
| Design | Clear boundaries? No shared database? |
| APIs | Old version still works? Errors are `ProblemDetail`? |
| Resilience | Slow payment → checkout still answers in under 2s? |
| Data | No lost or duplicated effects? |
| Testing | Integration + contract + 401/403/404 green? |
| Observability | Slow step found in under 5 minutes? |
| Security | Other user's order → 404? Actuator closed? Scan green? |
| Delivery | Restart pods → zero errors? Canary rollback works? |

Answer each with evidence: a test name, a screenshot or a command result.

#### Step 40 — Close the loop
- **Course:** Module 11, sections 7–8, and the *Lessons Learned* log.
- **Do:** add every problem you hit to the Lessons Learned log in Notion. Tick Module 11 in "My progress". Pick one topic from "What to learn next" — Spring Modulith event externalization is the natural next step after writing the outbox by hand.

**Key takeaway of the course:** good microservices are not many services. They are services that do not break each other when something fails.

---

## If you get stuck

The branch `reference/auto-setup` contains a generated version of Part A and Part B that was built and tested on this Mac. It is there to compare with, not to copy.

| Goal | Command |
| --- | --- |
| See which files it has | `git ls-tree -r --name-only reference/auto-setup` |
| Read one file from it | `git show reference/auto-setup:order-service/build.gradle` |
| Compare your work with it | `git diff reference/auto-setup -- settings.gradle` |
