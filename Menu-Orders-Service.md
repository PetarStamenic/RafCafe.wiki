# Menu Orders Service
` ``plantuml
@startuml MenuAndOrderServices
skinparam backgroundColor #FAFAFA
skinparam defaultFontName Arial
skinparam defaultFontSize 13
skinparam roundCorner 10
skinparam shadowing false
skinparam component {
  BackgroundColor #EEF2FF
  BorderColor #6366F1
  FontColor #1E1B4B
}
skinparam package {
  BackgroundColor #F0FDF4
  BorderColor #16A34A
  FontColor #14532D
}
skinparam interface {
  BackgroundColor #FFF7ED
  BorderColor #EA580C
}
skinparam database {
  BackgroundColor #F0F9FF
  BorderColor #0284C7
}
skinparam queue {
  BackgroundColor #FFF1F2
  BorderColor #E11D48
}
skinparam actor {
  BackgroundColor #F5F3FF
  BorderColor #7C3AED
}
actor Customer  #EDE9FE
actor Manager   #FEE2E2
package "External Services" {
  component [Auth / User Service] as AuthService
  component [Notification Service] as NotifService
  queue "Message Broker\n(async)" as Broker
}
package "Menu Service" {
  interface "Menu REST API" as MenuAPI
  component [MenuController] as MenuCtrl
  component [MenuService] as MenuSvc
  component [StockChecker] as StockChk
  component [MenuItemValidator] as MenuVal
  database "Menu DB\n(PostgreSQL)" as MenuDB
  MenuAPI --> MenuCtrl
  MenuCtrl --> MenuSvc
  MenuSvc --> StockChk    : check availability
  MenuSvc --> MenuVal     : validate item data
  MenuSvc --> MenuDB      : CRUD
  note right of StockChk
    Hides out-of-stock items
    Shows status on low stock
  end note
}
package "Order Service" {
  interface "Order REST API" as OrderAPI
  component [OrderController] as OrderCtrl
  component [OrderService]    as OrderSvc
  component [PricingEngine]   as PriceEng
  component [DiscountEngine]  as DiscEng
  component [OrderValidator]  as OrderVal
  component [NotifPublisher]  as NotiPub
  database "Order DB\n(PostgreSQL)" as OrderDB
  OrderAPI --> OrderCtrl
  OrderCtrl --> OrderSvc
  OrderSvc --> OrderVal   : validate request
  OrderSvc --> PriceEng   : calculate price
  OrderSvc --> DiscEng    : apply discounts
  OrderSvc --> OrderDB    : persist
  OrderSvc --> NotiPub    : emit events
  NotiPub --> Broker      : publish (async)
  note right of PriceEng
    Base price
    + ingredient cost
    + quantity multiplier
  end note
  note right of DiscEng
    Loyalty points lookup
    → discount %
  end note
}
Broker --> NotifService : consume events
Customer --> MenuAPI    : browse menu
Customer --> OrderAPI   : place / cancel order
Manager --> MenuAPI     : add / edit / remove item
Manager --> OrderAPI    : view / edit / cancel order
OrderSvc --> MenuSvc    : validate item & stock
OrderSvc --> AuthService: fetch loyalty points
@enduml
` ``

---

## Place Order — Sequence Flow

` ``plantuml
@startuml PlaceOrderFlow
title Place Order — Sequence Flow
skinparam backgroundColor #FAFAFA
skinparam defaultFontSize 13
skinparam sequenceArrowThickness 1.5
skinparam roundCorner 8
skinparam shadowing false
actor Customer
participant "Order API" as API
participant "OrderService" as OS
participant "MenuService" as MS
participant "PricingEngine" as PE
participant "DiscountEngine" as DE
participant "Order DB" as DB
participant "Broker (async)" as BRK
participant "Notification\nService" as NS
Customer -> API       : POST /orders\n{items, ingredients, userId}
API       -> OS       : createOrder(request)
OS        -> MS       : validateItems(itemIds)
MS       --> OS       : items valid + current prices
OS        -> PE       : calculatePrice(items, qty, ingredients)
PE       --> OS       : baseTotal
OS        -> DE       : applyDiscount(userId, baseTotal)
DE        -> DE       : fetch loyalty points from Auth Service
DE       --> OS       : discountedTotal
OS        -> DB       : INSERT order (status=PENDING)
DB       --> OS       : orderId
OS       --> API      : 201 Created {orderId, total}
API      --> Customer : order confirmed
OS        ->> BRK     : publish OrderPlaced event
BRK       ->> NS      : consume → send confirmation\n(email/push)
@enduml
` ``

---

## Cancel Order — Sequence Flow

` ``plantuml
@startuml CancelOrderFlow
title Cancel Order — Sequence Flow
skinparam backgroundColor #FAFAFA
skinparam defaultFontSize 13
skinparam sequenceArrowThickness 1.5
skinparam roundCorner 8
skinparam shadowing false
actor "Customer /\nManager" as Actor
participant "Order API" as API
participant "OrderService" as OS
participant "Order DB" as DB
participant "Broker (async)" as BRK
participant "Notification\nService" as NS
Actor -> API : DELETE /orders/{orderId}
API   -> OS  : cancelOrder(orderId, requesterId)
OS    -> DB  : SELECT order WHERE id=orderId
DB   --> OS  : order record
alt status == COMPLETED
  OS --> API : 409 Conflict\n"Cannot cancel completed order"
else status != COMPLETED
  OS    -> DB  : UPDATE status=CANCELLED
  DB   --> OS  : ok
  OS   --> API : 200 OK
  API  --> Actor: cancellation confirmed
  OS    ->> BRK : publish OrderCancelled event
  BRK   ->> NS  : consume → notify customer
end
@enduml
` ``

---

## State Machine — Menu Item

` ``plantuml
@startuml MenuItemStates
title Menu Item — State Machine
skinparam backgroundColor #FAFAFA
skinparam defaultFontSize 13
skinparam shadowing false
skinparam state {
  BackgroundColor #EEF2FF
  BorderColor #6366F1
  FontColor #1E1B4B
}
[*]           --> DRAFT        : Manager creates item
DRAFT         --> AVAILABLE    : Manager publishes
DRAFT         --> [*]          : Manager deletes
AVAILABLE     --> OUT_OF_STOCK : Stock reaches zero
AVAILABLE     --> HIDDEN       : Manager hides
AVAILABLE     --> DISCONTINUED : Manager removes
OUT_OF_STOCK  --> AVAILABLE    : Stock replenished
OUT_OF_STOCK  --> DISCONTINUED : Manager removes
HIDDEN        --> AVAILABLE    : Manager un-hides
HIDDEN        --> DISCONTINUED : Manager removes
DISCONTINUED  --> [*]
note right of OUT_OF_STOCK
  Item is visible in menu
  but shown as unavailable
end note
note right of HIDDEN
  Item not shown to customers;
  still editable by managers
end note
@enduml
` ``

---

## State Machine — Order

` ``plantuml
@startuml OrderStates
title Order — State Machine
skinparam backgroundColor #FAFAFA
skinparam defaultFontSize 13
skinparam shadowing false
skinparam state {
  BackgroundColor #F0FDF4
  BorderColor #16A34A
  FontColor #14532D
}
[*]         --> PENDING   : Order placed
PENDING     --> CONFIRMED : Payment OK /\nManager confirms
PENDING     --> CANCELLED : Customer / Manager cancels
CONFIRMED   --> PREPARING : Kitchen starts
CONFIRMED   --> CANCELLED : Manager cancels
PREPARING   --> READY     : Kitchen done
PREPARING   --> CANCELLED : Manager cancels
READY       --> COMPLETED : Picked up / Delivered
READY       --> CANCELLED : Manager cancels
COMPLETED   --> [*]
CANCELLED   --> [*]
note right of CANCELLED
  Loyalty points
  are refunded on cancel
end note
@enduml
` ``


