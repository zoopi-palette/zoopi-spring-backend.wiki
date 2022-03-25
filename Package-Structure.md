## Package Structure
### Multi-Module Project
```
└── root
    ├── module-api
    │   └── src
    │   │   └── main
    │   │   │   └── java/com/zoopi
    │   │   │   │     ├── advice
    │   │   │   │     │     └── GlobalExceptionHandler.java
    │   │   │   │     ├── config
    │   │   │   │     │     └── SwaggerConfig.java
    │   │   │   │     ├── controller
    ├── module-common
    │   └── src
    │   │   └── main
    │   │   │   └── java/com/zoopi
    │   │   │   │     ├── aop
    │   │   │   │     ├── config
    │   │   │   │     │     └── security
    │   │   │   │     ├── domain
    │   │   │   │     │     ├── member
    │   │   │   │     │     │     ├── entity
    │   │   │   │     │     │     ├── dto
    │   │   │   │     │     │     ├── vo
    │   │   │   │     │     │     └── repository
    │   │   │   │     ├── exception
    │   │   │   │     ├── response
    │   │   │   │     │     ├── ResultCode.java
    │   │   │   │     │     ├── ResultResponse.java
    │   │   │   │     │     ├── ErrorCode.java
    │   │   │   │     │     └── ErrorResponse.java
    ├── module-service
    │   └── src
    │   │   └── main
    │   │   │   └── java/com/zoopi
    │   │   │   │     ├── member
    │   │   │   │     │     │     ├── dto
    │   │   │   │     │     │     │     ├── request
    │   │   │   │     │     │     │     └── response
    │   │   │   │     │     │     └── MemberService.java
    └──module-batch (필요 시)
```