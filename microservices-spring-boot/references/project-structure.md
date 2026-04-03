# Project Structure (Gradle Multi-Module)

## Directory Layout

```
my-system/
├── settings.gradle
├── build.gradle                        ← Shared dependencies
├── common/                             ← Shared DTOs, exceptions, utils
│   ├── build.gradle
│   └── src/main/java/com/example/common/
│       ├── dto/
│       │   ├── ApiResponse.java
│       │   └── ErrorResponse.java
│       └── exception/
│           └── BusinessException.java
├── order-api/
│   ├── build.gradle
│   └── src/main/java/com/example/order/
│       ├── OrderApplication.java
│       ├── controller/
│       │   └── OrderController.java
│       ├── service/
│       │   └── OrderService.java
│       ├── repository/
│       │   └── OrderRepository.java
│       ├── domain/
│       │   └── Order.java
│       ├── dto/
│       │   ├── OrderRequest.java
│       │   └── OrderResponse.java
│       └── client/                     ← Clients for calling other services
│           ├── PaymentClient.java
│           └── InventoryClient.java
├── payment-api/
│   ├── build.gradle
│   └── src/main/java/com/example/payment/
│       ├── PaymentApplication.java
│       ├── controller/
│       ├── service/
│       ├── repository/
│       └── domain/
└── inventory-api/
    └── ...
```

Each service has its own `main` class, `application.yml`, and runs on a separate port.
The `client/` package contains classes that call other services via REST.

## settings.gradle

```groovy
rootProject.name = 'my-system'

include 'common'
include 'order-api'
include 'payment-api'
include 'inventory-api'
```

## Root build.gradle

```groovy
plugins {
    id 'java'
    id 'org.springframework.boot' version '3.2.0'
    id 'io.spring.dependency-management' version '1.1.4'
}

subprojects {
    apply plugin: 'java'
    apply plugin: 'org.springframework.boot'
    apply plugin: 'io.spring.dependency-management'

    group = 'com.example'
    version = '0.0.1-SNAPSHOT'

    java {
        sourceCompatibility = '17'
    }

    repositories {
        mavenCentral()
    }

    dependencies {
        implementation 'org.springframework.boot:spring-boot-starter-web'
        implementation 'org.springframework.boot:spring-boot-starter-data-jpa'
        implementation 'org.springframework.boot:spring-boot-starter-actuator'
        compileOnly 'org.projectlombok:lombok'
        annotationProcessor 'org.projectlombok:lombok'
        testImplementation 'org.springframework.boot:spring-boot-starter-test'
    }
}
```

## Each Service build.gradle

```groovy
dependencies {
    implementation project(':common')
    runtimeOnly 'com.h2database:h2'   // or your DB driver
}
```

## application.yml Per Service

```yaml
# order-api/src/main/resources/application.yml
server:
  port: 8080

spring:
  application:
    name: order-api
  datasource:
    url: jdbc:h2:mem:order
    driver-class-name: org.h2.Driver
    username: sa
    password:
  jpa:
    hibernate:
      ddl-auto: create-drop
    show-sql: true

service:
  payment:
    url: http://localhost:8081
  inventory:
    url: http://localhost:8082
```

## Common Module (No Boot, Library Only)

The `common` module should NOT be a Spring Boot application. Disable the boot jar:

```groovy
// common/build.gradle
bootJar {
    enabled = false
}

jar {
    enabled = true
}
```
