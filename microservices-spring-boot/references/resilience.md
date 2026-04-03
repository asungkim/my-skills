# Resilience Patterns

## Circuit Breaker with Resilience4j

### Dependency

```groovy
implementation 'io.github.resilience4j:resilience4j-spring-boot3:2.1.0'
```

### Configuration

```yaml
# application.yml
resilience4j:
  circuitbreaker:
    instances:
      paymentService:
        slidingWindowSize: 10
        failureRateThreshold: 50
        waitDurationInOpenState: 30s
        permittedNumberOfCallsInHalfOpenState: 3
        slidingWindowType: COUNT_BASED
      inventoryService:
        slidingWindowSize: 5
        failureRateThreshold: 60
        waitDurationInOpenState: 20s
```

### Usage

```java
@Component
public class PaymentClient {

    private final RestTemplate restTemplate;
    private final CircuitBreaker circuitBreaker;

    public PaymentClient(RestTemplate restTemplate,
                         CircuitBreakerRegistry registry) {
        this.restTemplate = restTemplate;
        this.circuitBreaker = registry.circuitBreaker("paymentService");
    }

    public PaymentResponse processPayment(PaymentRequest request) {
        return CircuitBreaker.decorateSupplier(circuitBreaker, () ->
                restTemplate.postForObject(
                        "http://localhost:8081/api/v1/payments",
                        request,
                        PaymentResponse.class
                )
        ).get();
    }

    public PaymentResponse processPaymentWithFallback(PaymentRequest request) {
        try {
            return processPayment(request);
        } catch (CallNotPermittedException e) {
            return PaymentResponse.fallback();
        }
    }
}
```

### Circuit Breaker States

```
CLOSED (Normal operation)
  │ failure count >= threshold
  ▼
OPEN (Reject all calls → return fallback immediately)
  │ wait duration elapsed
  ▼
HALF_OPEN (Allow limited test calls)
  │ success count >= threshold → back to CLOSED
  │ any failure → back to OPEN
```

### Annotation-Based Usage

```java
@Service
public class PaymentService {

    @CircuitBreaker(name = "paymentService", fallbackMethod = "fallback")
    public PaymentResponse process(PaymentRequest request) {
        return restTemplate.postForObject(url, request, PaymentResponse.class);
    }

    private PaymentResponse fallback(PaymentRequest request, Exception e) {
        log.warn("Payment service fallback triggered", e);
        return PaymentResponse.fallback();
    }
}
```

---

## Retry with Resilience4j

### Configuration

```yaml
resilience4j:
  retry:
    instances:
      inventoryService:
        maxAttempts: 3
        waitDuration: 2s
        exponentialBackoffMultiplier: 2
        retryExceptions:
          - org.springframework.web.client.ResourceAccessException
        ignoreExceptions:
          - com.example.common.exception.BusinessException
```

### Usage

```java
@Component
public class InventoryClient {

    private final RestTemplate restTemplate;
    private final Retry retry;

    public InventoryClient(RestTemplate restTemplate,
                           RetryRegistry registry) {
        this.restTemplate = restTemplate;
        this.retry = registry.retry("inventoryService");
    }

    public InventoryResponse checkStock(String productId) {
        return Retry.decorateSupplier(retry, () ->
                restTemplate.getForObject(
                        "http://localhost:8082/api/v1/inventory/" + productId,
                        InventoryResponse.class
                )
        ).get();
    }
}
```

### Annotation-Based Usage

```java
@Service
public class InventoryService {

    @Retry(name = "inventoryService", fallbackMethod = "fallback")
    public InventoryResponse checkStock(String productId) {
        return restTemplate.getForObject(url + "/" + productId,
                InventoryResponse.class);
    }

    private InventoryResponse fallback(String productId, Exception e) {
        log.warn("Inventory check fallback for {}", productId, e);
        return InventoryResponse.unknown(productId);
    }
}
```

---

## Timeout Configuration

### RestTemplate

```java
@Configuration
public class RestTemplateConfig {

    @Bean
    public RestTemplate restTemplate(RestTemplateBuilder builder) {
        return builder
                .setConnectTimeout(Duration.ofSeconds(3))
                .setReadTimeout(Duration.ofSeconds(5))
                .build();
    }
}
```

### WebClient

```java
@Bean
public WebClient webClient() {
    HttpClient httpClient = HttpClient.create()
            .responseTimeout(Duration.ofSeconds(5))
            .option(ChannelOption.CONNECT_TIMEOUT_MILLIS, 3000);

    return WebClient.builder()
            .clientConnector(new ReactorClientHttpConnector(httpClient))
            .build();
}
```

### Resilience4j TimeLimiter

```yaml
resilience4j:
  timelimiter:
    instances:
      paymentService:
        timeoutDuration: 5s
        cancelRunningFuture: true
```

---

## Bulkhead (Resource Isolation)

Prevent one slow service from consuming all threads.

### Configuration

```yaml
resilience4j:
  bulkhead:
    instances:
      paymentService:
        maxConcurrentCalls: 10
        maxWaitDuration: 500ms
  thread-pool-bulkhead:
    instances:
      inventoryService:
        maxThreadPoolSize: 5
        coreThreadPoolSize: 3
        queueCapacity: 10
```

### Usage

```java
@Service
public class PaymentService {

    @Bulkhead(name = "paymentService", fallbackMethod = "fallback")
    public PaymentResponse process(PaymentRequest request) {
        return restTemplate.postForObject(url, request, PaymentResponse.class);
    }

    private PaymentResponse fallback(PaymentRequest request,
                                     BulkheadFullException e) {
        return PaymentResponse.serviceOverloaded();
    }
}
```

---

## Combining Patterns

Order matters: Retry → CircuitBreaker → Bulkhead → TimeLimiter

```java
@Service
public class PaymentService {

    @CircuitBreaker(name = "paymentService", fallbackMethod = "cbFallback")
    @Retry(name = "paymentService")
    @Bulkhead(name = "paymentService")
    public PaymentResponse process(PaymentRequest request) {
        return restTemplate.postForObject(url, request, PaymentResponse.class);
    }

    private PaymentResponse cbFallback(PaymentRequest request, Exception e) {
        return PaymentResponse.fallback();
    }
}
```

```yaml
# Combined config
resilience4j:
  circuitbreaker:
    instances:
      paymentService:
        slidingWindowSize: 10
        failureRateThreshold: 50
        waitDurationInOpenState: 30s
  retry:
    instances:
      paymentService:
        maxAttempts: 3
        waitDuration: 1s
  bulkhead:
    instances:
      paymentService:
        maxConcurrentCalls: 10
```
