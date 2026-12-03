# ShopApp — Spring Boot microservices capstone (Module 11)

A learning project that follows the course *Spring Boot Microservices Playbook*. The goal is the Module 11 final project: an online shop made of four services and a gateway.

This README is the **flow to do by hand**. It has no code. Each step says what to do and how to check it.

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

## Part C — The rest of the project

Each line is one step in [the full guide](docs/module-11-final-project-flow.md), section 8, with what to do, why, and how to check it.

### Phase A — Platform, services, gateway, versioning (days 1–3)
- [x] Step 1 — Tools and Git
- [x] Step 2 — Context map and ADR
- [ ] Step 3 — `shop-parent` (Part A above, A1–A4)
- [ ] Step 4 — Platform starter: shared error format with `traceId`, default settings
- [ ] Step 5 — `compose.yaml` (Part B above)
- [ ] Step 6 — Service skeletons (Part A above, A6–A8) and typed, validated config
- [ ] Step 7 — order-service: tables, create / list / get, API versions 1.0 and 2.0
- [ ] Step 8 — payment, inventory, notification basics
- [ ] Step 9 — order-service calls payment-service
- [ ] Step 10 — Gateway routes and OpenAPI

### Phase B — Resilience, Outbox, Kafka (days 4–6)
- [ ] Step 11 — Timeouts on every hop
- [ ] Step 12 — Circuit breaker with a "pending" fallback
- [ ] Step 13 — Idempotency-Key on pay
- [ ] Step 14 — Retry, only where safe
- [ ] Step 15 — Finish pending payments
- [ ] Step 16 — Transactional Outbox
- [ ] Step 17 — Idempotent consumers
- [ ] Step 18 — Rehearse "Kafka is down"

### Phase C — Tests (days 7–8)
- [ ] Step 19 — Unit and slice tests
- [ ] Step 20 — Integration tests with real PostgreSQL and Kafka
- [ ] Step 21 — API version tests
- [ ] Step 22 — Contract tests order ↔ payment (**choose the tool first** — see the decisions table in the guide)
- [ ] Step 23 — Security tests 401 / 403 / 404 (after Step 25)

### Phase D — Keycloak, observability, alerts (days 9–10)
- [ ] Step 24 — Keycloak: realm, users alice and bob, scopes
- [ ] Step 25 — Token check in the gateway and in every service
- [ ] Step 26 — Owner check: someone else's order → 404
- [ ] Step 27 — Service token from order-service to payment-service
- [ ] Step 28 — Actuator shows only health and info
- [ ] Step 29 — Traces, logs, metrics
- [ ] Step 30 — Dashboard and 2 alerts
- [ ] Step 31 — Rehearse "payment is slow"

### Phase E — Pipeline, Kubernetes, canary (days 11–12)
- [ ] Step 32 — Build each image once, tagged with the Git commit
- [ ] Step 33 — CI pipeline with a smoke test of the real image
- [ ] Step 34 — Kubernetes manifests
- [ ] Step 35 — Restart pods with zero errors
- [ ] Step 36 — Canary deploy and rollback
- [ ] Step 37 — GitOps with Argo CD (optional)

### Phase F — Demo and lessons (days 13–14)
- [ ] Step 38 — Rehearse the 7-step demo
- [ ] Step 39 — Self-review checklist
- [ ] Step 40 — Add lessons to the Lessons Learned log

---

## If you get stuck

The branch `reference/auto-setup` contains a generated version of Part A and Part B that was built and tested on this Mac. It is there to compare with, not to copy.

| Goal | Command |
| --- | --- |
| See which files it has | `git ls-tree -r --name-only reference/auto-setup` |
| Read one file from it | `git show reference/auto-setup:order-service/build.gradle` |
| Compare your work with it | `git diff reference/auto-setup -- settings.gradle` |
