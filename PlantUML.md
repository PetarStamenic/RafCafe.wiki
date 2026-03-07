# Class 2 - PlantUML + GitHub Tickets (Coffee Shop Project)

## 1) PlantUML quick setup

Typical workflow:
1. Write `@startuml ... @enduml` in Markdown.
2. Render it with:
   - PlantUML plugin in your IDE, or
   - a CI step, or
   - a PlantUML server (optional)

In GitHub Wiki, you usually keep PlantUML code blocks and render locally, or you export diagrams as images and embed them. If your setup supports it, you can keep PlantUML code only.

Use code fences like this:

```plantuml
@startuml
Alice -> Bob: hello
@enduml
```

---

## 2) Example diagrams for this project

### 2.1 System context diagram (high level)

Goal: show users and external systems around the Coffee Shop platform.

```plantuml
@startuml
title Coffee Shop - System Context

actor Customer
actor Manager
actor Admin

rectangle "Coffee Shop Platform" as Platform {
  [Frontend App] as FE
  [API Gateway (optional)] as GW
  [Auth & Profile Service] as AUTH
  [Menu & Orders Service] as ORD
  [Notification Service] as NOTIF
}

cloud "Email Provider (SMTP)" as SMTP
queue "Message Broker" as MQ
database "PostgreSQL" as DB1
database "PostgreSQL" as DB2
database "PostgreSQL" as DB3

Customer --> FE : browse menu, place orders
Manager --> FE : manage menu, manage orders
Admin --> FE : user management, bans

FE --> GW : HTTPS (REST)
GW --> AUTH : REST
GW --> ORD : REST
GW --> NOTIF : REST (optional)

AUTH --> DB1 : store users, profiles, roles
ORD --> DB2 : store menu, orders
NOTIF --> DB3 : store templates, archive

AUTH --> MQ : publish "UserRegistered"
ORD --> MQ : publish "OrderCreated", "OrderStatusChanged"
MQ --> NOTIF : consume events

NOTIF --> SMTP : send emails

@enduml
```

Notes:
- If you do not implement API Gateway, connect Frontend directly to AUTH and ORD.
- Databases can be one per service (recommended), or a shared DB schema (simpler, less microservice-pure).

---

### 2.2 Component diagram (microservices and responsibilities)

Goal: show internal responsibilities per service.

```plantuml
@startuml
title Coffee Shop - Component View

package "Auth & Profile Service" as AUTH {
  [AuthController]
  [ProfileController]
  [JwtService]
  [UserService]
  [LoyaltySyncClient]
  [UserRepository]
}

package "Menu & Orders Service" as ORD {
  [MenuController]
  [OrderController]
  [PricingService]
  [DiscountService]
  [OrderService]
  [MenuRepository]
  [OrderRepository]
  [OrderEventsPublisher]
}

package "Notification Service" as NOTIF {
  [NotificationConsumer]
  [TemplateService]
  [EmailSender]
  [NotificationRepository]
}

queue "Message Broker" as MQ

AUTH --> [JwtService]
[AuthController] --> [UserService]
[ProfileController] --> [UserService]
[UserService] --> [UserRepository]
[UserService] --> [LoyaltySyncClient] : sync loyalty points

[OrderController] --> [OrderService]
[OrderService] --> [PricingService]
[OrderService] --> [DiscountService]
[OrderService] --> [OrderRepository]
[MenuController] --> [MenuRepository]
[OrderService] --> [OrderEventsPublisher]
[OrderEventsPublisher] --> MQ : publish order events

MQ --> [NotificationConsumer] : consume events
[NotificationConsumer] --> [TemplateService]
[TemplateService] --> [EmailSender]
[TemplateService] --> [NotificationRepository]

@enduml
```

---

### 2.3 Sequence diagram (registration and activation email)

Goal: show how an async event triggers email delivery.

```plantuml
@startuml
title Registration + Activation Email

actor Customer
participant "Frontend App" as FE
participant "Auth Service" as AUTH
queue "Message Broker" as MQ
participant "Notification Service" as NOTIF
participant "SMTP Provider" as SMTP

Customer -> FE : Submit registration form
FE -> AUTH : POST /auth/register
AUTH -> AUTH : Create user (inactive)
AUTH -> MQ : Publish UserRegistered event
AUTH --> FE : 201 Created

MQ -> NOTIF : UserRegistered event
NOTIF -> NOTIF : Render email template
NOTIF -> SMTP : Send activation email
SMTP --> NOTIF : Accepted / OK

@enduml
```

---

### 2.4 Sequence diagram (order creation with custom ingredients and pricing)

Goal: show dynamic price calculation and event emission.

```plantuml
@startuml
title Create Order (customization + pricing)

actor Customer
participant "Frontend App" as FE
participant "Auth Service" as AUTH
participant "Menu & Orders Service" as ORD
queue "Message Broker" as MQ
participant "Notification Service" as NOTIF

Customer -> FE : Build drink (add/remove ingredients)
FE -> AUTH : POST /auth/login
AUTH --> FE : JWT token

FE -> ORD : POST /orders (JWT, items + customizations)
ORD -> ORD : Validate menu items and ingredients
ORD -> ORD : Calculate base price + ingredient delta
ORD -> ORD : Apply loyalty discount (if eligible)
ORD -> ORD : Persist order
ORD -> MQ : Publish OrderCreated event
ORD --> FE : 201 Created (orderId, totalPrice)

MQ -> NOTIF : OrderCreated event
NOTIF -> NOTIF : Render "Order received" email
@enduml
```

---

### 2.5 Class diagram (core domain model example)

Goal: show entities and relationships in Menu & Orders.

```plantuml
@startuml
title Menu & Orders - Core Domain Model

class MenuItem {
  +UUID id
  +String name
  +String description
  +boolean seasonal
  +String seasonTag
  +BigDecimal basePrice
  +MenuItemType type
}

class Ingredient {
  +UUID id
  +String name
  +BigDecimal priceDelta
  +boolean available
}

class Order {
  +UUID id
  +UUID customerId
  +OrderStatus status
  +BigDecimal totalPrice
  +Instant createdAt
}

class OrderItem {
  +UUID id
  +UUID menuItemId
  +int quantity
  +BigDecimal linePrice
}

class OrderItemIngredient {
  +UUID id
  +UUID ingredientId
  +IngredientAction action
  +BigDecimal deltaApplied
}

enum MenuItemType {
  COFFEE
  TEA
  DESSERT
}

enum OrderStatus {
  CREATED
  PAID
  IN_PROGRESS
  READY
  CANCELED
}

enum IngredientAction {
  ADD
  REMOVE
}

Order "1" o-- "1..*" OrderItem
OrderItem "1" o-- "0..*" OrderItemIngredient
MenuItem "1" <-- "1..*" OrderItem : refers to
Ingredient "1" <-- "0..*" OrderItemIngredient : refers to

@enduml
```

---

### 2.6 Deployment diagram (Docker Compose view)

Goal: show runtime nodes and containers.

```plantuml
@startuml
title Deployment (local Docker Compose)

node "Developer Machine" {
  node "Docker Engine" {
    node "frontend:3000" as FE
    node "auth-service:8081" as AUTH
    node "orders-service:8082" as ORD
    node "notification-service:8083" as NOTIF
    node "postgres-auth:5432" as DBAUTH
    node "postgres-orders:5432" as DBORD
    node "postgres-notif:5432" as DBNOTIF
    node "message-broker:5672" as MQ
  }
}

FE --> AUTH : REST
FE --> ORD : REST
AUTH --> DBAUTH
ORD --> DBORD
NOTIF --> DBNOTIF

AUTH --> MQ : publish
ORD --> MQ : publish
MQ --> NOTIF : consume

@enduml
```

---

## 3) GitHub tickets examples

Below are examples you can copy as GitHub Issues. Use labels like: `type:feature`, `type:bug`, `type:chore`, `area:auth`, `area:orders`, `area:notifications`, `area:frontend`, `priority:high`.

### Ticket 1 - Epic: Baseline project structure and CI

**Title:** EPIC: Initialize repositories, CI pipeline, and code quality checks

**Description:**
Create the initial multi-module setup and enforce baseline quality rules from day 1.

**Scope:**
- Create repositories or mono-repo structure (team decision)
- Add base Spring Boot services: auth, orders, notifications
- Add frontend skeleton
- Add GitHub Actions workflow for build + tests
- Add formatting and static checks (example: Spotless or fmt plugin)

**Acceptance Criteria:**
- CI runs on every PR and on main branch
- Backend services build successfully and run locally
- Frontend builds successfully
- PR template exists and is used by the team

**Definition of Done:**
- Documentation in README: how to run locally
- Minimum one passing unit test in each service
- CI status badge added to README

---

### Ticket 2 - Feature: JWT authentication and RBAC

**Title:** Implement JWT login and role-based access control in Auth service

**Description:**
Implement authentication flow and protect endpoints based on roles: ADMIN, MANAGER, CUSTOMER.

**Acceptance Criteria:**
- `POST /auth/register` registers customer and manager
- `POST /auth/login` returns JWT token
- Protected endpoints require JWT
- Roles enforce permissions:
  - CUSTOMER can manage only own profile
  - MANAGER can access menu management endpoints (later)
  - ADMIN can ban users (later)

**DoD:**
- Unit tests for `JwtService` and controller security (happy path + unauthorized)
- OpenAPI shows security scheme and protected endpoints
- Docker image builds in CI

---

### Ticket 3 - Feature: Menu CRUD for managers

**Title:** Create MenuItem CRUD endpoints with manager-only access

**Description:**
Implement menu management in Menu & Orders service.

**Acceptance Criteria:**
- `GET /menu` returns list, supports filtering by `type` and `seasonal`
- `GET /menu/{id}` returns a single menu item
- Manager-only:
  - `POST /menu`
  - `PUT /menu/{id}`
  - `DELETE /menu/{id}`
- Validation errors return clear 400 responses

**DoD:**
- Service layer tests cover create/update/delete
- 80 percent coverage for service layer (team measured)
- OpenAPI includes request/response schemas and examples

---

### Ticket 4 - Feature: Create order with customization and price calculation

**Title:** Create Order endpoint with ingredient customization and dynamic pricing

**Description:**
Customers can create orders and customize ingredients (add/remove). Service computes total price.

**Acceptance Criteria:**
- `POST /orders` accepts list of order items
- Each order item can specify ingredient actions:
  - ADD ingredient (priceDelta applies)
  - REMOVE ingredient (no negative price, but allowed if ingredient is removable)
- Total price = sum(linePrice), linePrice includes quantity
- Order starts in status `CREATED`
- Publishes `OrderCreated` event to message broker

**DoD:**
- Unit tests for pricing and discount logic
- Integration test for `POST /orders` (mock broker or test container)
- OpenAPI includes examples of customization payloads

---

### Ticket 5 - Feature: Loyalty points synchronization

**Title:** Sync loyalty points between Auth service and Orders service

**Description:**
Orders service applies loyalty discount based on user points, and updates points after successful order state changes.

**Acceptance Criteria:**
- Orders service can fetch loyalty points for a customer
- Discount calculation is deterministic and tested
- After order is completed (status READY or PAID, team decision), points are updated
- Failures in sync are retried or safely handled (document the approach)

**DoD:**
- Contract documented (payloads, endpoints, or events)
- Unit tests for discount rules
- Observability: logs include customerId and orderId

---

### Ticket 6 - Feature: Notification templates and event consumer

**Title:** Implement Notification service consumer and email templates

**Description:**
Notification service consumes events from broker and sends emails, also stores notification archive.

**Acceptance Criteria:**
- Consumes `UserRegistered` and `OrderCreated` events
- Renders template with variables (user email, orderId, price)
- Sends email via configured SMTP
- Stores notification record in DB (timestamp, type, status)

**DoD:**
- Unit tests for template rendering
- Integration test for event consumption (embedded broker or test container)
- OpenAPI (optional) for querying notification history (if you expose it)

---

### Ticket 7 - Bug: Incorrect pricing with duplicate ingredient actions

**Title:** BUG: Prevent duplicate ingredient actions from inflating price

**Description:**
If the same ingredient is added twice in payload, price may be double-counted.

**Steps to Reproduce:**
1. Create order with one item
2. Include ingredient X twice as `ADD`
3. Observe totalPrice is larger than expected

**Expected:**
Ingredient actions are validated and duplicates are rejected or merged deterministically.

**Acceptance Criteria:**
- Request validation rejects duplicates with a 400 and a clear message
- Unit test added to cover this scenario

---

### Ticket 8 - Chore: Add docker-compose and documentation

**Title:** Add docker-compose environment for all services and databases

**Description:**
Provide a local environment to run full system: backend services, DBs, broker, frontend.

**Acceptance Criteria:**
- `docker compose up` brings everything up
- Services are reachable on documented ports
- Environment variables are documented and minimal

**DoD:**
- README section: local run instructions
- `.env.example` included
- Health checks included where reasonable

---

## 4) Suggested issue template (optional)

You can add a GitHub Issue template in `.github/ISSUE_TEMPLATE/feature.md` and `bug.md`.
Example structure:

- Context
- User story
- Acceptance criteria
- Out of scope
- Definition of done
- Links (UML, OpenAPI, PRs)

---

## 5) Homework suggestion for students (optional)

- Write one PlantUML diagram per sprint:
  - Sprint 1: Context + Class diagram
  - Sprint 2: Sequence diagrams for the main flows
  - Sprint 3: Component diagram + update after refactors
  - Sprint 4-5: Deployment diagram for Docker and Ansible target
- Each feature ticket must reference the diagram that it impacts.
