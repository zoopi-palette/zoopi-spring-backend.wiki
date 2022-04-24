## Package Structure
### Multi-Module Project
```c
└──🔹zoopi
      ├──🔹module-api
      │     └── 📂src
      │     │     └── 📂main
      │     │     │     └── 📂java/com/zoopi
      │     │     │     │     ├── 📂advice
      │     │     │     │     │     └── 🔸GlobalExceptionHandler.java
      │     │     │     │     ├── 📂config
      │     │     │     │     │     └── 🔸SwaggerConfig.java
      │     │     │     │     ├── 📂controller
      │     │     │     │     │     ├── 📂member
      │     │     │     │     │     │     ├── 🔸MemberController.java
      │     │     │     │     │     │     ├── 🔸AuthController.java
      │     │     │     │     │     │     ├── 📂request // http request dto -> request를 분해하여 service method argument로 사용
      │     │     │     │     │     │     └── 📂response // service에서 dto가 아닌, value를 반환받은 경우, 감싸서 반환할 response
      │     │     │     │     │     ├── 📂...
      │     │     │     │     │     ├── 🔸ResultCode.enum
      │     │     │     │     │     └── 🔸ResultResponse.java
      ├──🔹module-domain
      │     └── 📂src
      │     │     └── 📂main
      │     │     │     └── 📂java/com/zoopi
      │     │     │     │     ├── 📂domain
      │     │     │     │     │     ├── 📂member
      │     │     │     │     │     │     ├── 📂entity
      │     │     │     │     │     │     ├── 📂vo // value object
      │     │     │     │     │     │     ├── 📂dto // for dto lookup or response dto
      │     │     │     │     │     │     ├── 📂service
      │     │     │     │     │     │     ├── 📂repository
      │     │     │     │     │     │     └── 📂exception // for domain specific exception
      │     │     │     │     ├── 📂config
      │     │     │     │     │     ├── 🔸WebSocketConfig.java
      │     │     │     │     │     ├── 🔸...
      │     │     │     │     │     └── 🔸SecurityConfig.java
      │     │     │     │     ├── 📂infra
      │     │     │     │     │     │     ├── 📂sms
      │     │     │     │     │     │     ├── 📂...
      │     │     │     │     │     │     └── 📂aws
      │     │     │     │     ├── 📂exception
      │     │     │     │     │     ├── 📂response
      │     │     │     │     │     │     ├── 🔸ErrorCode.enum
      │     │     │     │     │     │     └── 🔸ErrorResponse.java
      │     │     │     │     │     ├── 🔸BusinessException.java
      │     │     │     │     │     ├── 🔸EntityNotFoundException.java
      │     │     │     │     │     ├── 🔸...
      │     │     │     │     │     └── 🔸InvalidArgumentException.java
      ├──🔹module-common // only pure java
      │     └── 📂src
      │     │     └── 📂main
      │     │     │     └── 📂java/com/zoopi
      │     │     │     │     ├── 📂util
      │     │     │     │     │     ├── 🔸StringUtils.java
      │     │     │     │     │     ├── 🔸...
      │     │     │     │     │     └── 🔸TimeUtils.java
      └──🔹module-batch
```

### Reference
- [멀티모듈 설계 이야기 with Spring, Gradle (by 권용근)](https://techblog.woowahan.com/2637/)
- [Gradle 멀티 프로젝트 관리 (by jojoldu)](https://jojoldu.tistory.com/123)
- [Spring Boot - Intellij Gradle Multi module (by happydaddy)](https://daddyprogrammer.org/post/13156/spring-boot-change-multi-module/)