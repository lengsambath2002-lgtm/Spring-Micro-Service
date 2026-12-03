# Module 11 — Final Project (ShopApp): step-by-step flow for this project

Source: *Spring Boot Microservices Playbook — Guidelines & Lessons Learned* (Notion, v6).
This file is a to-do flow only. It has no code on purpose. Each step says **Do** (what to do), **Why** (the course reason) and **Check** (how you know it is done). The module label (M1…M10) shows where the code example lives in the course.

---

## 0. Where this project is today, and what must change

| Today in this repo | Course standard | What to do |
| --- | --- | --- |
| One empty Spring Boot app (`com.example.springmicroservice`), only `spring-boot-starter` | 5 services + platform | Turn the repo into a multi-project build (Step 2) |
| **Gradle** (Groovy) | Course examples use **Maven** (`shop-parent` POM, `./mvnw`) | Keep Gradle and map the ideas (table below). Switching to Maven is also fine, but decide once, now |
| Spring Boot **4.2.0** | Baseline 4.1.x, "4.2 ready" | Stay on 4.2.0, but do the "Boot 4.1 → 4.2 — what can break" checklist from the *Upgrade Paths* section (Step 3) |
| Java toolchain **17** | Java 25 (minimum 17) | Move to 25 if the JDK is installed. 17 still works |
| `application.properties`, app name `spring micro service` (with spaces) | `application.yml`, one clear name per service | Each service gets its own `application.yml` and name (`order-service`, …) |
| Not a Git repository | Image tag = Git SHA, secret scan, CI | Initialise Git first (Step 1) |
| No Spring Cloud | Spring Cloud 2025.1.x BOM | Add the BOM. **Verify first which Spring Cloud release train supports Boot 4.2.** If none does yet, go down to Boot 4.1.2 like the course |

**Maven → Gradle mapping (same idea, different tool)**

| Course (Maven) | This project (Gradle) |
| --- | --- |
| `shop-parent` POM holds all versions | One shared place for versions: a platform (BOM) project or a convention plugin that every service applies |
| `shop-platform-starter` module | A library subproject with the same name |
| `./mvnw -pl order-service verify` | The `check` task of the `order-service` subproject |
| `spring-boot:build-image` | The `bootBuildImage` task |
| Contract stubs installed to the local Maven repo | Spring Cloud Contract Gradle plugin, stubs published to the local Maven repo |

**Target shape of the repo**

```txt
spring-micro-service/
 ├─ platform/
 │   ├─ shop-parent/             versions only (Boot, Spring Cloud, Java)
 │   └─ shop-platform-starter/   shared errors, logging, tracing, security defaults
 ├─ api-gateway/
 ├─ order-service/               orders DB        → publishes OrderCompleted, calls payment
 ├─ payment-service/             payments DB
 ├─ inventory-service/           inventory DB     ← listens to OrderCompleted
 ├─ notification-service/        notifications DB ← listens to OrderCompleted
 ├─ compose.yaml                 local PostgreSQL ×4, Kafka, Keycloak, Grafana LGTM
 ├─ deploy/                      Kubernetes manifests + Argo Rollout
 ├─ docs/                        context map, ADRs, runbooks, this file
 └─ .github/workflows/           one pipeline per service
```

---

## Phase A — Days 1–3: Platform, services, gateway, versioning

### Step 1 — Prepare the workspace
- **Do:** Initialise Git and make the first commit. Check the `.gitignore` covers build output and local env files. Install Docker, a local Kubernetes (kind or minikube), `kubectl`, and the Argo Rollouts plugin. Confirm `docker compose` works.
- **Why:** Golden rule 9 (no secrets in Git) and M10 (image tag = Git SHA) both need Git from day one.
- **Check:** `git log` shows one commit; Docker runs a test container.

### Step 2 — Write the context map and the ADR (M1)
- **Do:** In `docs/`, draw the context map: Ordering → Payments (HTTP, waits), Ordering → Inventory and Notification (event `OrderCompleted`, no waiting). Write one ADR that answers, for each service, the 4 questions of "Before creating a new service": clear owner, owns its data, deploys alone, team can support it. Say honestly that the course advice is "start with a modular monolith", and that this capstone splits on purpose to practise the patterns.
- **Why:** Boundaries are the hardest thing to change later. This is requirement 1 of Module 11.
- **Check:** A reader can tell, for every arrow, whether it is HTTP or an event, and who owns each table.

### Step 3 — Build the version platform (`shop-parent`) (M2)
- **Do:** Convert the root into a multi-project build. Put Boot version, Spring Cloud BOM version and Java version in one place. Remove the root `src/` after its main class is moved into `order-service` (Step 6). Then walk through the 4.1 → 4.2 checklist: the forwarded-headers property was renamed (matters for the gateway), pin the Buildpacks builder, use `RestClient` / `RestTestClient` (not `RestTemplate`).
- **Why:** "One BOM for all versions" — an upgrade is one line, not five.
- **Check:** No service declares a Spring version of its own. A build of all subprojects is green.

### Step 4 — Build `shop-platform-starter` (M2, M8, M9)
- **Do:** Create the starter library with one auto-configuration, registered in the `AutoConfiguration.imports` file. Put inside it:
  1. The shared error handler: every error is a `ProblemDetail` with a `traceId`; a shared `NotFoundException` maps to 404.
  2. Observability dependencies (OpenTelemetry starter + Actuator) so every service gets them.
  3. Shared default settings: JSON (ECS) logs, health probes on, Actuator exposes only `health` and `info`, graceful shutdown with a 30s phase timeout, `open-in-view` off.
  4. Each bean is "conditional on missing bean" so a service can override it.
- **Why:** Shared behaviour lives in one place — no copy-paste between services.
- **Check:** A service that only adds the starter returns a ProblemDetail with `traceId` on a 404, with zero error-handling code of its own.

### Step 5 — Local infrastructure with Docker Compose (M3, M6)
- **Do:** Write `compose.yaml` with one PostgreSQL database per service (orders, payments, inventory, notifications) and one Kafka broker. Keycloak and Grafana LGTM are added in Phase D. Use throw-away local passwords only.
- **Why:** Database per service; tests and local runs use real PostgreSQL and Kafka, never H2.
- **Check:** `docker compose up` starts everything; each database accepts a connection.

### Step 6 — Create the five service skeletons (M2, M3)
- **Do:** For each service: apply the shared versions, add the platform starter, add only the modular starters it needs (webmvc, data-jpa, flyway, kafka, …). Use the package layout `api / application / domain / infrastructure / config`. Mark packages `@NullMarked`. Use constructor injection only. Move the existing main class into `order-service` and rename it.
  Then the config rules:
  1. `application.yml` holds safe defaults; URLs, users and passwords come from environment variables.
  2. A `local` profile holds the laptop values (localhost databases, localhost payment URL).
  3. Group settings into typed, validated config records (for example the payment base URL and timeout).
- **Why:** Same image in every environment — only config changes. A missing value must stop the app at startup with a clear message.
- **Check:** With the `local` profile each service starts. Without any environment variables it refuses to start and names the missing value.

### Step 7 — order-service: data and API v1 + v2 (M2, M4, M6)
- **Do:**
  1. Flyway migrations for `orders` and `order_items` (the Module 11 data model). JPA set to `validate`.
  2. Request and response DTO records with validation. Never return an entity.
  3. Turn on Spring Framework 7 API versioning by header `API-Version`, supported `1.0` and `2.0`, default `1.0`.
  4. Build the endpoints of the Module 11 table: create order (2.0), list orders with paging (2.0), get one order (1.0 **and** 2.0 — v1 returns the amount as a number, v2 as value + currency), pay (2.0, built in Phase B).
- **Why:** Old clients must keep working when the format changes (golden rule 6). Every list is paginated.
- **Check:** The same URL answers both formats depending on the header; `API-Version: 3.0` gives 400; an empty SKU gives 400 as ProblemDetail.

### Step 8 — payment-service and inventory-service basics (M4, M6)
- **Do:**
  1. payment-service: own database + migration, one internal endpoint to charge an order. It is **not** routed through the gateway. Add a config-driven "artificial delay" switch used only for the demo (Step 31).
  2. inventory-service: own database + migration with a stock table and a few seed SKUs; endpoint to read stock by SKU (1.0).
  3. notification-service: only the skeleton and its database for now.
- **Why:** Each service owns its tables; nobody reads another service's tables.
- **Check:** Each service answers its endpoint directly with seed data.

### Step 9 — order-service calls payment-service (M4)
- **Do:** Declare the payment HTTP Service Client as an interface in a `payment` client group. The base URL comes from config, not from code.
- **Why:** HTTP Service Clients replace OpenFeign and `RestTemplate` in new code.
- **Check:** A manual pay call reaches payment-service and returns PAID.

### Step 10 — api-gateway and OpenAPI (M4)
- **Do:** Add the Spring Cloud Gateway (Server Web MVC) starter. Two routes only: `/api/orders/**` → order-service, `/api/inventory/**` → inventory-service. No business logic in the gateway. Publish OpenAPI docs for order and inventory (check that the springdoc version supports Boot 4).
- **Why:** One entry point for tokens, routing and rate limits.
- **Check:** All five Module 11 endpoints work through the gateway port; payment-service is not reachable through it.

**End of Phase A:** create order → read it in v1 and v2 → read stock, all through the gateway. Commit.

---

## Phase B — Days 4–6: Outbox, Kafka, resilience

### Step 11 — Timeouts on every hop (M5)
- **Do:** Set connect and read timeouts on the payment client (1s / 2s). Make each hop shorter than its caller: gateway 5s → order 3s → payment 2s.
- **Why:** Without a timeout, one slow service takes all threads of its caller (cascading failure).
- **Check:** With the payment delay switch on, the pay call fails after about 2s instead of hanging.

### Step 12 — Circuit breaker with an honest fallback (M5)
- **Do:** Add Resilience4j through the Spring Cloud circuit breaker starter. Configure a breaker named `payment` (window 20, 50% failure or slow-call rate, slow = 2s, open for 30s, 3 trial calls). The fallback returns "pending", never "paid", and the order moves to a pending-payment status.
- **Why:** Fail fast instead of waiting on a dead service — and never tell the user something false.
- **Check:** After enough slow calls the breaker opens and checkout answers "pending" instantly. Note for the demo: until the breaker opens each call still waits for the 2s timeout, so warm it up first.

### Step 13 — Idempotency-Key on pay (M5)
- **Do:** The pay endpoint requires the `Idempotency-Key` header. Add a table that stores key + result (keep about 24h). The same key again returns the stored result and does not pay again. Pass the same key on to payment-service so it is also safe there.
- **Why:** A retry or a double tap must never charge twice.
- **Check:** Two pay calls with the same key → one payment row, same answer twice. A missing header → 400.

### Step 14 — Retry, only where it is safe (M5)
- **Do:** Enable Spring 7 resilient methods. Add retry (3 retries, backoff + jitter) and a concurrency limit on the payment call — allowed now because Step 13 made it idempotent. Retry in this one layer only, and never on 4xx.
- **Why:** Golden rule 4.
- **Check:** A short payment blip succeeds on retry, and there is still only one payment.

### Step 15 — Finish pending payments
- **Do:** Decide and build how a "pending" order ends: a small scheduled job retries the payment with the same idempotency key, then marks the order paid or failed. Record the decision in an ADR.
- **Why:** The fallback promises "we will retry and notify you" — something must keep that promise.
- **Check:** Turn the delay off → pending orders become paid without user action.

### Step 16 — Transactional Outbox in order-service (M6)
- **Do:**
  1. New migration for `outbox_event` with an index on unpublished rows.
  2. When payment completes: update the order **and** insert the outbox row in the same transaction.
  3. A publisher runs every second: locks the next batch (skip locked), sends to topic `shop.orders.order-completed.v1`, waits for Kafka's confirmation, then marks the row published.
  4. The event carries an event ID, the order ID, the lines (SKU + quantity) and the time.
- **Why:** The order and the event are saved together, so the event is never lost even if Kafka is down.
- **Check:** After a pay, an outbox row appears, then gets a published time, and the message is on the topic.

### Step 17 — Idempotent consumers (M4, M6)
- **Do:** In inventory-service: a `processed_event` table; the listener first records the event ID, skips if it already exists, then reduces stock — all in one transaction. Add a dead-letter topic for messages that keep failing. In notification-service: same pattern; "sending" can be a stored row or a log line.
- **Why:** Kafka delivers at least once, so the same event can arrive twice.
- **Check:** Send the same event twice by hand → stock goes down once.

### Step 18 — Rehearse the Kafka-down case
- **Do:** Stop Kafka, pay an order, start Kafka again.
- **Check:** Pay still succeeds; when Kafka is back the outbox empties and stock updates exactly once (demo step 5).

**End of Phase B:** create → pay → stock goes down, and it survives a slow payment and a Kafka stop. Commit.

---

## Phase C — Days 7–8: Tests

### Step 19 — Unit and slice tests (M7)
- **Do:** Unit-test the business rules (for example: a cancelled order cannot be paid and the payment client is never called; same idempotency key returns the stored result). Slice tests for controllers and repositories. Use the Boot 4 `-test` starters and `@MockitoBean`.
- **Check:** Runs in under 5 minutes.

### Step 20 — Integration tests with real PostgreSQL and Kafka (M7)
- **Do:** Replace the generated context-load test with Testcontainers tests using service connections. Cover: repository by customer, outbox row written in the same transaction as the order update, the inventory listener applying an event once.
- **Why:** H2 hides PostgreSQL-only problems.
- **Check:** Tests start their own containers; no local database is needed.

### Step 21 — API version tests (M7)
- **Do:** With `RestTestClient`, test get-order in 1.0 and 2.0 and the 400 for an unsupported version.
- **Check:** Changing the v1 response shape breaks a test.

### Step 22 — Contract tests order ↔ payment (M7)
- **Do:** Write the pay contract in payment-service (producer); its generated tests must pass and it produces a stub. In order-service (consumer), test the payment client against that stub.
- **Why:** If either side changes a field, a test fails before merge — this is what makes independent deploys safe.
- **Check:** Rename a field in payment's response → payment's own build fails.

### Step 23 — Security tests 401 / 403 / 404 (M7, M9)
- **Do:** These need the security rules of Step 25, so write them right after that step (or add the resource-server setup now and use mock JWTs). Cases: no token → 401; token without the scope → 403; alice reading bob's order → 404.
- **Check:** All three cases are in every service that has protected endpoints.

---

## Phase D — Days 9–10: Keycloak, observability, alerts

### Step 24 — Keycloak (M9)
- **Do:** Add Keycloak to `compose.yaml`. Create realm `shop`; users `alice` and `bob`; an app client for login; scopes `orders:read`, `orders:write`, `inventory:read`; audience `shop-api`; a service client `order-service` with client-credentials and scope `payments:write`. Export the realm so it can be re-imported. Dev-only secrets; real ones never go to Git.
- **Check:** You can get a token for alice and see the scopes and audience inside it.

### Step 25 — Resource server in the gateway and in every service (M9)
- **Do:** Configure issuer and audience. Security rules per the Module 11 endpoint table (scope per endpoint), everything else authenticated (deny by default), stateless sessions. Put the common parts in the platform starter.
- **Why:** Zero trust — the service validates the token again; it does not trust the gateway.
- **Check:** Calling a service directly (not through the gateway) without a token still gives 401.

### Step 26 — BOLA protection (M9)
- **Do:** Take the customer ID from the token subject only — never from the URL or body. Create, list, get and pay all query by owner. Not the owner → 404.
- **Check:** Alice opens bob's order → 404 (demo step 3). Then finish Step 23.

### Step 27 — Service-to-service token (M9)
- **Do:** order-service gets its own client-credentials token for the payment client; the client secret comes from an environment variable. payment-service requires scope `payments:write`.
- **Check:** A user token alone cannot call payment-service.

### Step 28 — Lock down Actuator
- **Do:** Confirm every service exposes only `health` and `info`.
- **Check:** `/actuator/env` and `/actuator/heapdump` return 404.

### Step 29 — Traces, logs, metrics (M8)
- **Do:** Add Grafana LGTM to `compose.yaml`. In each service: set the application name, OTLP endpoint, sampling 100% locally (10% for prod), JSON logs with `traceId`, percentile histograms for HTTP server requests. Make sure the trace continues across the payment HTTP call and across Kafka into inventory.
- **Why:** If you cannot trace one request end to end, you cannot run microservices.
- **Check:** One pay shows a single trace: gateway → order → payment, then inventory. The `traceId` in an error response finds the logs.

### Step 30 — Dashboard and 2 SLO alerts (M8)
- **Do:** One dashboard with Rate, Errors, Duration per service. Two alerts on checkout: p95 latency > 500 ms for 10 min, and 5xx > 1% for 5 min. Write a short runbook for each: alert → dashboard → trace → logs.
- **Check:** You can find the slow span in under 5 minutes.

### Step 31 — Rehearse the slow-payment case
- **Do:** Turn on the payment delay switch and send pay requests.
- **Check:** Checkout answers "pending", the latency alert fires, other endpoints stay fast (demo step 4). For the demo you may shorten the alert window so it fires in time.

---

## Phase E — Days 11–12: Pipeline, Kubernetes, canary

### Step 32 — Build the image once (M10, M3)
- **Do:** Build each service image with Buildpacks. Tag = short Git SHA, never `latest`. Pin the builder version. Non-root.
- **Check:** The same image runs locally with the `local` profile and in the cluster with prod-style env vars.

### Step 33 — CI pipeline per service (M10, M3, M9)
- **Do:** Push the repo to GitHub and choose a registry. One workflow per service, triggered by changes in that service or in `platform/`. Order: tests → build image → **smoke test the real image** (start it and wait for readiness = UP) → secret scan (gitleaks) → image scan (Trivy, fail on critical/high) → push. Decide what the `smoke` profile connects to so readiness can be UP in CI (for example a database started beside it in the job).
- **Why:** Unit tests cannot see image problems such as a renamed property or a new builder — exactly the Boot 4.2 risk.
- **Check:** An image that cannot start never reaches the registry.

### Step 34 — Kubernetes manifests (M3, M8, M10)
- **Do:** For each service: ConfigMap (non-secret env values), Secret (created outside Git), Deployment and Service. In the Deployment: readiness and liveness probes on the Actuator probe URLs (liveness must not check the database), memory request = limit, CPU request only, JVM max RAM 75%, pre-stop sleep 10s, termination grace period 45s. Run PostgreSQL, Kafka, Keycloak and LGTM in the cluster too.
- **Check:** All pods Ready; the create → pay → stock flow works through the gateway inside the cluster.

### Step 35 — Zero-error restart (M10)
- **Do:** Keep a small load running and restart the order-service pods.
- **Check:** No failed requests (graceful shutdown + pre-stop + readiness).

### Step 36 — Canary with Argo Rollouts (M10)
- **Do:** Install Argo Rollouts. Change order-service from a Deployment to a Rollout: 10% → pause → 50% → pause → 100%. Without a traffic router the percentage is approximated by pod count, so either run enough replicas or add an ingress that Rollouts can control. Prepare a deliberately buggy image (for example one endpoint returns 500).
- **Check:** Deploy the buggy tag → about 10% of calls fail → abort → all traffic is back on the old version (demo step 7).

### Step 37 — GitOps (stretch)
- **Do:** If time allows, let Argo CD apply the `deploy/` folder so every change goes through Git.

---

## Phase F — Days 13–14: Demo and lessons

### Step 38 — Rehearse the 15-minute demo script
| # | Demo step | Built in |
| --- | --- | --- |
| 1 | Login as alice → create order → pay → stock goes down | Steps 7, 13, 16, 17, 24 |
| 2 | Open the trace of that payment in Grafana | Step 29 |
| 3 | Alice opens bob's order → 404 | Step 26 |
| 4 | Slow payment → "pending" at once, alert fires | Steps 12, 30, 31 |
| 5 | Stop Kafka → pay works → start Kafka → stock updates once | Steps 16–18 |
| 6 | v1.0 and v2.0 clients call the same URL | Step 7 |
| 7 | Buggy version → canary 10% → rollback | Step 36 |

Prepare before the demo: tokens for alice and bob, one order owned by bob, seed stock, a warmed-up circuit breaker, the buggy image already pushed.

### Step 39 — Run the self-review checklist
Answer each question of Module 11 section 6 with evidence (a test name, a screenshot, or a command result):
Design (no shared DB) · APIs (old version works, errors are ProblemDetail) · Resilience (slow payment still answers fast) · Data (no lost or duplicated effects) · Testing (integration + contract + 401/403/404 green) · Observability (slow span found in < 5 min) · Security (BOLA → 404, Actuator closed, scan green) · Delivery (restart with zero errors, canary rollback works).

### Step 40 — Close the loop
- **Do:** Add every problem you hit to the *Lessons Learned Log* in Notion (one row each). Tick Module 11 in "My progress". Pick one topic from "What to learn next" (Spring Modulith event externalization is the natural follow-up to the hand-written outbox).

---

## Requirement → step map (Module 11, section 1)

| Requirement | Steps |
| --- | --- |
| Context map + ADR (M1) | 2 |
| All services use `shop-parent` + platform starter (M2) | 3, 4, 6 |
| Same image every env · no secrets in Git (M3) | 1, 6, 32, 33, 34 |
| API v1 + v2 · gateway · OpenAPI (M4) | 7, 10 |
| Timeouts · circuit breaker · Idempotency-Key (M5) | 11, 12, 13, 14 |
| DB per service · Flyway · Outbox (M6) | 5, 7, 8, 16, 17 |
| Integration + contract + security tests (M7) | 19–23 |
| Traces · dashboards · 2 SLO alerts (M8) | 29, 30 |
| JWT · BOLA → 404 · Actuator closed (M9) | 24–28 |
| Pipeline · smoke test · canary (M10) | 32–36 |

## Decisions to make before Step 3

1. Keep Gradle (recommended, less rework) or convert to Maven to match the course text exactly.
2. Boot 4.2.0 or 4.1.2 — depends on which Spring Cloud release train supports 4.2.
3. Java 25 or stay on 17.
4. Which Git host and image registry the pipeline will use.
