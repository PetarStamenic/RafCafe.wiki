# # Notifications Service

```plantuml
@startuml NotificationsService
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
package "Upstream Services (Publishers)" {
  component [Order Service]  as OrderSvc
  component [Menu Service]   as MenuSvc
  component [Auth / User\nService] as AuthSvc
}
queue "Message Broker\n(RabbitMQ / Kafka)" as Broker
OrderSvc --> Broker : OrderPlaced\nOrderCancelled\nOrderStatusChanged
MenuSvc  --> Broker : ItemOutOfStock\nItemAvailable
AuthSvc  --> Broker : UserRegistered\nPasswordReset
package "Notifications Service" {
  component [Consumer\n(Broker Listener)] as Consumer
  component [NotificationRouter] as Router
  component [TemplateEngine] as TplEng
  component [TemplateRepository] as TplRepo
  component [NotificationService] as NotifSvc
  component [EmailChannel\n(SMTP)] as EmailCh
  component [ArchivalScheduler\n(Cron Job)] as Archiver
  component [RetryHandler] as Retry
  database "Notifications DB\n(PostgreSQL)" as NotifDB
  database "Template Store\n(DB / filesystem)" as TplStore
  database "Archive Store\n(cold storage / S3)" as Archive
  interface "Internal REST API\n(admin / status)" as AdminAPI
  Broker   --> Consumer  : subscribe to all topics
  Consumer --> Router    : raw event payload
  Router   --> TplRepo   : resolve template by event type
  TplRepo  --> TplStore  : fetch template
  TplRepo --> Router     : compiled template
  Router   --> TplEng    : render(template, context)
  TplEng  --> Router     : rendered content
  Router   --> NotifSvc  : send notification
  NotifSvc --> EmailCh   : dispatch email
  NotifSvc --> NotifDB   : persist (status=SENT/FAILED)
  NotifSvc --> Retry     : on failure → retry queue
  Retry    --> EmailCh   : retry with backoff
  Archiver --> NotifDB   : query expired records
  Archiver --> Archive   : move to archive
  Archiver --> NotifDB   : delete archived records
  AdminAPI --> NotifSvc  : resend / status check
  AdminAPI --> TplRepo   : CRUD templates
}
component [SMTP Server\n(SendGrid / Mailgun\n/ self-hosted)] as SMTP
EmailCh --> SMTP : send via SMTP
note right of Consumer
  Single entry point —
  no direct HTTP calls
  accepted from other services
end note
note right of Archiver
  Retention period
  is configurable per
  notification type
end note
note right of Retry
  Exponential backoff
  Max attempts configurable
  Dead-letter queue on exhaust
end note
@enduml
` ``

---

## Notification — Processing Sequence

` ``plantuml
@startuml NotificationProcessingFlow
title Notification — Processing Sequence
skinparam backgroundColor #FAFAFA
skinparam defaultFontSize 13
skinparam sequenceArrowThickness 1.5
skinparam roundCorner 8
skinparam shadowing false
participant "Order Service" as OS
participant "Broker" as BRK
participant "Consumer" as CON
participant "NotificationRouter" as NR
participant "TemplateRepository" as TR
participant "TemplateEngine" as TE
participant "NotificationService" as NS
participant "EmailChannel\n(SMTP)" as EC
participant "Notifications DB" as DB
participant "RetryHandler" as RH
OS  -> BRK : publish OrderPlaced\n{userId, orderId, items, total}
BRK -> CON : deliver message
CON -> NR  : route(event="OrderPlaced", payload)
NR  -> TR  : getTemplate("order.placed", locale="sr")
TR --> NR  : template object\n{subject, body (Handlebars)}
NR  -> TE  : render(template, {userName, orderId, total})
TE --> NR  : rendered {subject, htmlBody, textBody}
NR  -> NS  : sendNotification(userId, rendered)
NS  -> DB  : INSERT notification\n(status=PENDING)
NS  -> EC  : sendEmail(to, subject, htmlBody)
EC  -> EC  : connect SMTP
EC --> NS  : 250 OK
NS  -> DB  : UPDATE status=SENT,\nsentAt=now()
alt SMTP failure
  EC --> NS  : connection error / timeout
  NS  -> DB  : UPDATE status=FAILED, attempts++
  NS  -> RH  : scheduleRetry(notifId, attempt=1)
  RH  -> RH  : wait backoff (2^attempt seconds)
  RH  -> EC  : retry sendEmail
  RH  -> DB  : UPDATE attempts++
  note right of RH
    After max attempts →
    move to dead-letter queue,
    alert on-call
  end note
end
@enduml
` ``

---

## Archival & Deletion — Scheduled Flow

` ``plantuml
@startuml ArchivalFlow
title Notification Archival & Deletion — Scheduled Flow
skinparam backgroundColor #FAFAFA
skinparam defaultFontSize 13
skinparam sequenceArrowThickness 1.5
skinparam roundCorner 8
skinparam shadowing false
participant "Archival Scheduler\n(Cron)" as CRON
participant "Notifications DB" as DB
participant "Archive Store\n(S3 / cold)" as ARC
participant "Config Service\n/ Env" as CFG
CRON -> CFG : getRetentionRules()\n{default: 90d, order: 180d, auth: 30d}
CFG --> CRON : retentionMap per type
loop for each notification type
  CRON -> DB  : SELECT * WHERE type=T\n AND sentAt < now() - retention(T)\n AND archived=false\n LIMIT 1000
  alt records found
    DB   --> CRON : batch of records
    CRON -> ARC  : upload batch as\nndjson (date-partitioned)
    ARC --> CRON  : upload confirmed
    CRON -> DB   : UPDATE archived=true,\narchivedAt=now()
    CRON -> DB   : DELETE WHERE archived=true\nAND archivedAt < now() - deletionGrace
    note right of CRON
      deletionGrace gives ops
      a window to recover
      before permanent delete
    end note
  else no records
    CRON -> CRON : skip type, continue
  end
end
@enduml
` ``

---

## State Machine — Notification

` ``plantuml
@startuml NotificationStates
title Notification — State Machine
skinparam backgroundColor #FAFAFA
skinparam defaultFontSize 13
skinparam shadowing false
skinparam state {
  BackgroundColor #EEF2FF
  BorderColor #6366F1
  FontColor #1E1B4B
}
[*]         --> PENDING     : Event consumed from broker
PENDING     --> SENDING     : Dispatched to channel
PENDING     --> FAILED      : Template / routing error
SENDING     --> SENT        : SMTP 250 OK
SENDING     --> FAILED      : SMTP error (attempt 1)
FAILED      --> SENDING     : RetryHandler schedules retry\n(exponential backoff)
FAILED      --> DEAD_LETTER : Max retries exhausted
SENT        --> ARCHIVED    : Retention period expired\n→ ArchivalScheduler moves to cold store
ARCHIVED    --> [*]         : Deletion grace period expired\n→ permanently deleted
DEAD_LETTER --> [*]         : Ops review / manual resolution
note right of DEAD_LETTER
  Alert sent to on-call team
  Payload preserved for
  manual reprocessing
end note
note right of ARCHIVED
  Still queryable from
  archive store (S3 / cold DB)
  Not in hot DB
end note
@enduml
` ``

---

## Template Management — Component Detail

` ``plantuml
@startuml TemplateManagement
title Template Management — Component Detail
skinparam backgroundColor #FAFAFA
skinparam defaultFontSize 13
skinparam roundCorner 8
skinparam shadowing false
skinparam component {
  BackgroundColor #FFF7ED
  BorderColor #EA580C
  FontColor #431407
}
skinparam database {
  BackgroundColor #F0F9FF
  BorderColor #0284C7
}
package "Template System" {
  component [TemplateRepository] as TR
  component [TemplateEngine\n(Handlebars / Jinja2)] as TE
  component [LocaleResolver] as LR
  database "Template Store" as TS
  note right of TS
    Templates stored per:
    • event type
    • locale (sr, en, …)
    • channel (email)
    Each has: subject,
    htmlBody, textBody
  end note
}
package "Admin REST API" {
  component [TemplateController] as TC
}
TC --> TR : GET /templates\nPOST /templates\nPUT /templates/{id}\nDELETE /templates/{id}
TR --> TS  : CRUD
TR --> LR  : resolve best locale match
LR --> TR  : matched locale
TR --> TE  : template + context vars
TE --> TR  : rendered output
note bottom of TE
  Supported variables (example):
  {{userName}}, {{orderId}},
  {{total}}, {{cancelUrl}},
  {{loyaltyPoints}}
end note
@enduml
` ``
```