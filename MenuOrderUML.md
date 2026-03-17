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

' ─── Actors ───────────────────────────────────────────────
actor Customer  #EDE9FE
actor Manager   #FEE2E2

' ─── External Services ────────────────────────────────────
package "External Services" {
  component [Auth / User Service] as AuthService
  component [Notification Service] as NotifService
  queue "Message Broker\n(async)" as Broker
}

' ═══ MENU SERVICE ═════════════════════════════════════════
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

' ═══ ORDER SERVICE ════════════════════════════════════════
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

' ─── Broker → Notification Service ───────────────────────
Broker --> NotifService : consume events

' ─── Customer flows ───────────────────────────────────────
Customer --> MenuAPI    : browse menu
Customer --> OrderAPI   : place / cancel order

' ─── Manager flows ────────────────────────────────────────
Manager --> MenuAPI     : add / edit / remove item
Manager --> OrderAPI    : view / edit / cancel order

' ─── Cross-service calls ──────────────────────────────────
OrderSvc --> MenuSvc    : validate item & stock
OrderSvc --> AuthService: fetch loyalty points

@enduml