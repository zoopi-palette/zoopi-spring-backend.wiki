## Project Structure
### Multi-Module Structure
```
└──🔹zoopi
      ├──🔹module-model
      │     └── 📂src
      │     │     └── 📂main
      │     │     │     └── 📂java/com/zoopi
      │     │     │     │     ├── 📂swagger
      │     │     │     │     │     └── 🔸SwaggerConfig.java
      │     │     │     │     ├── 📂admin
      │     │     │     │     ├── 📂client
      │     │     │     │     │     ├── 📂member
      │     │     │     │     │     │     ├── 📂api
      │     │     │     │     │     │     │     └── 🔸MemberAuthApi.java
      │     │     │     │     │     │     ├── 📂model
      │     │     │     │     │     │     │     └── 🔸MemberAuthRequest.java
      │     │     │     │     │     │     │     └── 🔸MemberAuthResponse.java
      │     │     │     │     ├── 🔸ErrorCode.enum
      │     │     │     │     ├── 🔸ErrorResponse.java
      │     │     │     │     ├── 🔸ResultCode.enum
      │     │     │     │     └── 🔸ResultResponse.java

      ├──🔹module-application
      │     └── 📂src
      │     │     └── 📂main
      │     │     │     └── 📂java/com/zoopi
      │     │     │     │     ├── 📂advice
      │     │     │     │     │     └── 🔸GlobalExceptionHandler.java
      │     │     │     │     ├── 📂admin
      │     │     │     │     ├── 📂batch
      │     │     │     │     ├── 📂client
      │     │     │     │     │     ├── 📂member
      │     │     │     │     │     │     ├── 📂controller
      │     │     │     │     │     │     │     └── 🔸MemberAuthController.java
      │     │     │     │     │     │     ├── 📂service
      │     │     │     │     │     │     │     ├── 🔸MemberService.java
      │     │     │     │     │     │     │     ├── 🔸SnsAccountService.java
      │     │     │     │     │     │     │     ├── 📂dto
      │     │     │     │     │     │     │     └── 📂exception
      │     │     │     │     ├── 📂exception
      │     │     │     │     │     ├── 🔸BusinessException.java
      │     │     │     │     │     ├── 🔸EntityNotFoundException.java
      │     │     │     │     │     ├── 🔸...
      │     │     │     │     │     └── 🔸InvalidArgumentException.java
      │     │     │     │     ├── 📂security
      │     │     │     │     │     ├── 📂oauth2
      │     │     │     │     │     ├── 📂handler
      │     │     │     │     │     ├── 📂jwt
      │     │     │     │     │     ├── 📂matcher
      │     │     │     │     │     ├── 📂exception
      │     │     │     │     │     ├── 🔸WebSecurityConfig.java
      │     │     │     │     │     ├── 🔸PasswordEncoderConfig.java
      │     │     │     │     └── 🔸ZoopiApplictaion.java

      ├──🔹module-domain
      │     ├──🔹module-domain-redis
      │     ├──🔹module-domain-rds
      │     │     └── 📂src
      │     │     │     └── 📂main
      │     │     │     │     └── 📂java/com/zoopi
      │     │     │     │     │     ├── 📂domain
      │     │     │     │     │     │     ├── 📂member
      │     │     │     │     │     │     │     ├── 📂entity
      │     │     │     │     │     │     │     ├── 📂vo 
      │     │     │     │     │     │     │     ├── 📂dto 
      │     │     │     │     │     │     │     └── 📂repository

      ├──🔹module-infra
      │     ├──🔹module-infra-aws
      │     ├──🔹module-infra-sms
      │     │     └── 📂src
      │     │     │     └── 📂main
      │     │     │     │     └── 📂java/com/zoopi
      │     │     │     │     │     ├── 📂sms
      │     │     │     │     │     │     ├── 🔸NaverSensClient.java
      │     │     │     │     │     │     └── 🔸SmsClient.java

      ├──🔹module-common
      │     └── 📂src
      │     │     └── 📂main
      │     │     │     └── 📂java/com/zoopi
      │     │     │     │     ├── 📂util
      │     │     │     │     │     ├── 🔸Constants.java
      │     │     │     │     │     ├── 🔸...
      │     │     │     │     │     └── 🔸AuthenticationCodeUtils.java
```

### Module Dependency
![image](https://user-images.githubusercontent.com/68049320/184516322-5037d2e3-6bbb-4e2f-bd85-417d7de86e59.png)


### Reference
- [멀티모듈 설계 이야기 with Spring, Gradle (by 권용근)](https://techblog.woowahan.com/2637/)
- [Gradle 멀티 프로젝트 관리 (by jojoldu)](https://jojoldu.tistory.com/123)
- [Spring Boot - Intellij Gradle Multi module (by happydaddy)](https://daddyprogrammer.org/post/13156/spring-boot-change-multi-module/)