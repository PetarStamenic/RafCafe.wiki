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