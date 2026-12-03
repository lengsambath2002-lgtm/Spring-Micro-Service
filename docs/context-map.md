# ShopApp — Context map

Step 2 of the Module 11 guide (course Module 1 — Service Design & Boundaries).
A **bounded context** is one area of the business where every word has one clear meaning. Each context below becomes one service with its own database.

## 1. The map

```mermaid
flowchart LR
    APP["📱 Mobile / Web"] -->|"HTTP · user JWT"| GW["api-gateway<br/>(no business logic)"]
    GW -->|"HTTP · /api/orders/**"| O["🛒 Ordering<br/>order-service"]
    GW -->|"HTTP · /api/inventory/**"| I["📦 Inventory<br/>inventory-service"]
    O -->|"HTTP · waits · timeout 2s<br/>charge"| P["💳 Payments<br/>payment-service"]
    O -->|"event · no waiting<br/>OrderCompleted"| K[("Kafka<br/>shop.orders.order-completed.v1")]
    K --> I
    K --> N["🔔 Notification<br/>notification-service"]
    O --- ODB[("orders DB")]
    P --- PDB[("payments DB")]
    I --- IDB[("inventory DB")]
    N --- NDB[("notifications DB")]
```

How to read it:
- A **solid arrow with "HTTP"** = ask and wait for the answer. The caller needs a timeout.
- An **arrow with "event"** = send and do not wait. The receiver may get the event later, or twice.
- A **cylinder** = a database. Each one has exactly one owner.

## 2. The contexts

| Context | Service | What it is responsible for | What it must never do |
| --- | --- | --- | --- |
| 🛒 Ordering | order-service | Create an order, list a customer's orders, start the payment, decide the order status, announce `OrderCompleted` | Change stock. Store card or payment details |
| 💳 Payments | payment-service | Charge an order once and remember the result | Know what was ordered. Change an order |
| 📦 Inventory | inventory-service | Know how many of each SKU are available. Reduce stock when an order completes | Know the price or who the customer is |
| 🔔 Notification | notification-service | Tell the customer that the order is complete | Decide anything about the order |
| (edge) | api-gateway | One door: check the token, route the request | Hold business rules or data |

## 3. Same word, different meaning

This is why the contexts are separate: the same word does not mean the same thing everywhere.

| Word | In Ordering | In Payments | In Inventory | In Notification |
| --- | --- | --- | --- | --- |
| **Order** | The full thing: customer, lines, total, status | Only an order number and an amount to charge | Only a list of SKU + quantity to take from stock | Only "order number X of customer Y is complete" |
| **Product / SKU** | SKU + the price at the time of purchase | — (not known) | SKU + how many are available | — |
| **Customer** | The owner of the order (the token subject) | — (not known) | — (not known) | The person to notify |
| **Status** | `CREATED`, `PAYMENT_PENDING`, `PAID`, `PAYMENT_FAILED`, `CANCELLED` | `PAID`, `FAILED` | — | — |

## 4. Who owns which data

One owner per table. Nobody else reads or writes it. Other services ask through an API or learn through an event.

| Data (table) | Owner | How others get it |
| --- | --- | --- |
| `orders`, `order_items`, `sku_price`, `outbox_event`, `idempotency_key` | order-service | Public API through the gateway. `OrderCompleted` event |
| `payments` | payment-service | Answer of the charge call only |
| `stock`, `processed_event` | inventory-service | Public API `GET /api/inventory/{sku}` |
| `notification`, `processed_event` | notification-service | Nobody needs it |

There are **no foreign keys between databases**. `payments.order_id` is only a number that payment-service was told.

## 5. Every relationship, and why it is HTTP or an event

| From → To | Type | Why this type | What happens if the receiver is down |
| --- | --- | --- | --- |
| App → api-gateway | HTTP | The user is waiting | The user sees an error |
| api-gateway → order-service | HTTP | The user is waiting for the order answer | 5xx from the gateway |
| api-gateway → inventory-service | HTTP | The user is waiting to see stock | 5xx from the gateway; orders still work |
| order-service → payment-service | HTTP (waits) | We need the answer **now**: paid or not | Timeout 2s → circuit breaker → the order becomes `PAYMENT_PENDING` and is retried later. Ordering stays up |
| order-service → Kafka → inventory-service | Event `OrderCompleted` | Ordering only says "this happened". It does not need an answer | The event waits in the outbox / in Kafka. Stock is updated when inventory is back |
| order-service → Kafka → notification-service | Event `OrderCompleted` | Same. A late notification is acceptable | The notification is sent later |

Rules that follow from this map:
1. Only **one** call chain waits: gateway → order → payment. Timeouts get shorter at each hop: 5s → 3s → 2s.
2. `OrderCompleted` is published **through the outbox**, in the same transaction as the order update, so it is never lost.
3. Both consumers are **idempotent**: the same event twice has the effect of one.
4. Inventory and Notification never call Ordering back.

## 6. Out of scope for this capstone

| Not built | Why |
| --- | --- |
| Catalog context (product names, images, price changes) | The course map shows it, but Module 11 does not require it. Ordering keeps a small seed `sku_price` table instead |
| Refund / cancel across services (saga) | Listed in "What to learn next". Here a completed order is final |
| Out-of-stock handling | Stock is simply reduced. A real system would reject or compensate |
