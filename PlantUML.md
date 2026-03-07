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
