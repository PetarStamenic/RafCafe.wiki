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
