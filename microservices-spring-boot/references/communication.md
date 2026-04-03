# Communication Patterns

## Pattern 1: Synchronous REST with RestTemplate

### Configuration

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

### Service Client

```java
@Component
public class PaymentClient {

    private final RestTemplate restTemplate;

    @Value("${service.payment.url}")
    private String paymentServiceUrl;

    public PaymentClient(RestTemplate restTemplate) {
        this.restTemplate = restTemplate;
    }

    public PaymentResponse processPayment(PaymentRequest request) {
        try {
            return restTemplate.postForObject(
                    paymentServiceUrl + "/api/v1/payments",
                    request,
                    PaymentResponse.class
            );
        } catch (RestClientException e) {
            throw new ServiceCallException("Payment service unavailable", e);
        }
    }

    public PaymentResponse getPayment(String paymentId) {
        try {
            return restTemplate.getForObject(
                    paymentServiceUrl + "/api/v1/payments/" + paymentId,
                    PaymentResponse.class
            );
        } catch (RestClientException e) {
            throw new ServiceCallException("Payment service unavailable", e);
        }
    }
}
```

### Service URL Management

```yaml
# application.yml
service:
  payment:
    url: http://localhost:8081
  inventory:
    url: http://localhost:8082
```

---

## Pattern 2: Synchronous REST with WebClient (Reactive)

### Configuration

```java
@Configuration
public class WebClientConfig {

    @Bean
    public WebClient paymentWebClient(
            @Value("${service.payment.url}") String paymentUrl) {
        return WebClient.builder()
                .baseUrl(paymentUrl)
                .defaultHeader(HttpHeaders.CONTENT_TYPE,
                        MediaType.APPLICATION_JSON_VALUE)
                .build();
    }
}
```

### Service Client

```java
@Component
public class PaymentClient {

    private final WebClient paymentWebClient;

    public Mono<PaymentResponse> processPayment(PaymentRequest request) {
        return paymentWebClient.post()
                .uri("/api/v1/payments")
                .bodyValue(request)
                .retrieve()
                .bodyToMono(PaymentResponse.class)
                .timeout(Duration.ofSeconds(5))
                .onErrorReturn(PaymentResponse.fallback());
    }

    // Blocking usage in non-reactive service
    public PaymentResponse processPaymentSync(PaymentRequest request) {
        return processPayment(request).block();
    }
}
```

---

## Pattern 3: Declarative REST with OpenFeign

### Dependency

```groovy
// build.gradle
implementation 'org.springframework.cloud:spring-cloud-starter-openfeign'
```

### Enable and Define

```java
@EnableFeignClients
@SpringBootApplication
public class OrderApplication { }

@FeignClient(
    name = "payment-service",
    url = "${service.payment.url}",
    fallback = PaymentClientFallback.class
)
public interface PaymentClient {

    @PostMapping("/api/v1/payments")
    PaymentResponse processPayment(@RequestBody PaymentRequest request);

    @GetMapping("/api/v1/payments/{paymentId}")
    PaymentResponse getPayment(@PathVariable String paymentId);
}

@Component
public class PaymentClientFallback implements PaymentClient {

    @Override
    public PaymentResponse processPayment(PaymentRequest request) {
        return PaymentResponse.fallback();
    }

    @Override
    public PaymentResponse getPayment(String paymentId) {
        return PaymentResponse.fallback();
    }
}
```

---

## Pattern 4: Asynchronous Event-Driven with Kafka

### Dependency

```groovy
implementation 'org.springframework.kafka:spring-kafka'
```

### Producer

```java
@Service
public class OrderService {

    private final KafkaTemplate<String, OrderEvent> kafkaTemplate;

    public Order createOrder(OrderRequest request) {
        Order order = orderRepository.save(Order.create(request));

        kafkaTemplate.send("order-events",
                order.getId(),
                new OrderCreatedEvent(
                        order.getId(),
                        order.getItems(),
                        order.getTotal()
                )
        );

        return order;
    }
}
```

### Consumer

```java
@Service
public class PaymentEventListener {

    @KafkaListener(topics = "order-events", groupId = "payment-service")
    public void handleOrderCreated(OrderCreatedEvent event) {
        paymentService.processPayment(
                event.getOrderId(),
                event.getTotal()
        );
    }
}
```

### Event Class

```java
@Data
@AllArgsConstructor
@NoArgsConstructor
public class OrderCreatedEvent {
    private String orderId;
    private List<OrderItem> items;
    private Long total;
}
```

---

## Pattern 5: Lightweight Events with Spring ApplicationEvent

Useful for testing event-driven patterns without external message broker.

```java
// Publisher
@Component
public class OrderEventPublisher {

    private final ApplicationEventPublisher publisher;

    public void publishOrderCreated(Order order) {
        publisher.publishEvent(new OrderCreatedEvent(this, order));
    }
}

// Listener
@Component
public class InventoryEventListener {

    @EventListener
    public void handleOrderCreated(OrderCreatedEvent event) {
        inventoryService.reserve(event.getOrder().getItems());
    }
}
```

---

## Pattern 6: API Gateway (Aggregation)

Aggregate data from multiple services in parallel, handle partial failures.

```java
@RestController
@RequestMapping("/api/gateway")
public class GatewayController {

    private final OrderClient orderClient;
    private final PaymentClient paymentClient;
    private final InventoryClient inventoryClient;

    @GetMapping("/orders/{orderId}/detail")
    public ResponseEntity<OrderDetailResponse> getOrderDetail(
            @PathVariable String orderId) {

        CompletableFuture<OrderResponse> orderFuture =
                CompletableFuture.supplyAsync(() ->
                        orderClient.getOrder(orderId));
        CompletableFuture<PaymentResponse> paymentFuture =
                CompletableFuture.supplyAsync(() ->
                        paymentClient.getByOrderId(orderId));
        CompletableFuture<InventoryResponse> inventoryFuture =
                CompletableFuture.supplyAsync(() ->
                        inventoryClient.getByOrderId(orderId));

        CompletableFuture.allOf(
                orderFuture, paymentFuture, inventoryFuture
        ).join();

        OrderDetailResponse detail = new OrderDetailResponse();
        detail.setOrder(getOrNull(orderFuture));
        detail.setPayment(getOrNull(paymentFuture));
        detail.setInventory(getOrNull(inventoryFuture));

        return ResponseEntity.ok(detail);
    }

    private <T> T getOrNull(CompletableFuture<T> future) {
        try {
            return future.get();
        } catch (Exception e) {
            return null;
        }
    }
}
```

---

## When to Use Which

| Pattern | Use When |
|---------|----------|
| RestTemplate | Simple sync calls, traditional Spring MVC |
| WebClient | Reactive stack, non-blocking I/O needed |
| OpenFeign | Many service clients, want declarative style |
| Kafka | Cross-aggregate operations, event sourcing, high throughput |
| ApplicationEvent | Single JVM testing, lightweight pub/sub |
| API Gateway | Client needs aggregated data from multiple services |
