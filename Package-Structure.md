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

### Reference
- [멀티모듈 설계 이야기 with Spring, Gradle (by 권용근)](https://techblog.woowahan.com/2637/)
- [Gradle 멀티 프로젝트 관리 (by jojoldu)](https://jojoldu.tistory.com/123)
- [Spring Boot - Intellij Gradle Multi module (by happydaddy)](https://daddyprogrammer.org/post/13156/spring-boot-change-multi-module/)