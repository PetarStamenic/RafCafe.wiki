# Issue 1 - User/Auth Service UML

## PlantUML source

```plantuml
@startuml
title Issue 1 - User/Auth Service (Auth & Profile)

actor Customer
actor Manager
actor Admin

package "User/Auth Service" {
  component "AuthController" as AuthController
  component "ProfileController" as ProfileController
  component "UserService" as UserService
  component "JwtService" as JwtService
  database "UserRepository" as UserRepository
}

Customer --> AuthController : register / login
Customer --> ProfileController : view / edit profile
Manager --> AuthController : register / login
Manager --> ProfileController : view / edit profile
Admin --> ProfileController : ban user

AuthController --> UserService : register(), login()
AuthController --> JwtService : generate JWT
ProfileController --> UserService : getProfile(), updateProfile(), deleteUser(), banUser()
UserService --> UserRepository : save(), find(), update(), delete()

note right of UserService
Responsibilities:
- user management
- profile management
- loyalty points
- role handling
end note

note bottom of AuthController
Roles:
Admin
Manager
Customer
end note

@enduml
```
## User Registration Process Sequence Diagram

```plantuml
@startuml
title User Registration Process

actor User
participant "Frontend App" as FE
participant "AuthController" as AC
participant "UserService" as US
database "UserRepository" as UR
queue "Message Broker" as MQ
participant "Notification Service" as NS
participant "SMTP Provider" as SMTP

User -> FE : Fill registration form
FE -> AC : POST /auth/register\n(name, email, password, role)

AC -> US : registerUser(data)
US -> US : Validate input and role
US -> US : Hash password
US -> UR : Save user as inactive
UR --> US : User saved

US -> MQ : Publish UserRegistered event
US --> AC : Registration successful
AC --> FE : 201 Created
FE --> User : Show success message

MQ -> NS : UserRegistered event
NS -> NS : Prepare activation email
NS -> SMTP : Send activation email
SMTP --> NS : Email accepted

@enduml
```
## User State Diagram 

```plantuml
@startuml
title User State Diagram

[*] --> Unregistered

Unregistered --> RegisteredInactive : register
RegisteredInactive --> Active : activate account
RegisteredInactive --> Deleted : delete account

Active --> Active : login / edit profile / update loyalty points
Active --> Banned : admin bans user
Active --> Deleted : delete account

Banned --> Deleted : delete account

note right of Active
User can:
- log in
- edit profile
- use the system
end note

note right of RegisteredInactive
User is registered
but has not activated
the account yet
end note

@enduml
```