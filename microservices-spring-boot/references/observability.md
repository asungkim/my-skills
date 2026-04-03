# Observability

## Correlation ID

Track a single request across all services for debugging.

### Filter

```java
@Component
@Order(Ordered.HIGHEST_PRECEDENCE)
public class CorrelationIdFilter extends OncePerRequestFilter {

    public static final String CORRELATION_ID_HEADER = "X-Correlation-Id";

    @Override
    protected void doFilterInternal(HttpServletRequest request,
                                    HttpServletResponse response,
                                    FilterChain filterChain)
            throws ServletException, IOException {

        String correlationId = request.getHeader(CORRELATION_ID_HEADER);
        if (correlationId == null || correlationId.isBlank()) {
            correlationId = UUID.randomUUID().toString();
        }

        MDC.put("correlationId", correlationId);
        response.setHeader(CORRELATION_ID_HEADER, correlationId);

        try {
            filterChain.doFilter(request, response);
        } finally {
            MDC.remove("correlationId");
        }
    }
}
```

### Propagate in RestTemplate

```java
@Configuration
public class RestTemplateConfig {

    @Bean
    public RestTemplate restTemplate(RestTemplateBuilder builder) {
        RestTemplate restTemplate = builder
                .setConnectTimeout(Duration.ofSeconds(3))
                .setReadTimeout(Duration.ofSeconds(5))
                .build();

        restTemplate.getInterceptors().add((request, body, execution) -> {
            String correlationId = MDC.get("correlationId");
            if (correlationId != null) {
                request.getHeaders().set("X-Correlation-Id", correlationId);
            }
            return execution.execute(request, body);
        });

        return restTemplate;
    }
}
```

### Logback Pattern

```xml
<!-- logback-spring.xml -->
<configuration>
    <appender name="CONSOLE"
              class="ch.qos.logback.core.ConsoleAppender">
        <encoder>
            <pattern>
                %d{HH:mm:ss.SSS} [%thread] [%X{correlationId}] %-5level %logger{36} - %msg%n
            </pattern>
        </encoder>
    </appender>
    <root level="INFO">
        <appender-ref ref="CONSOLE"/>
    </root>
</configuration>
```

### Example Log Output

```
14:23:01.123 [http-nio-8080-exec-1] [abc-123-def] INFO  OrderService - Order created: ORD001
14:23:01.234 [http-nio-8081-exec-3] [abc-123-def] INFO  PaymentService - Payment processed: PAY001
14:23:01.345 [http-nio-8082-exec-2] [abc-123-def] INFO  InventoryService - Stock reserved: RES001
```

All three log lines share `[abc-123-def]` — one request traced across three services.

---

## Health Checks

### Spring Boot Actuator

```yaml
# application.yml
management:
  endpoints:
    web:
      exposure:
        include: health, info, metrics
  endpoint:
    health:
      show-details: always
```

### Custom Health Indicator

```java
@Component
public class ExternalServiceHealthIndicator implements HealthIndicator {

    private final RestTemplate restTemplate;

    @Value("${service.payment.url}")
    private String paymentServiceUrl;

    @Override
    public Health health() {
        try {
            restTemplate.getForObject(
                    paymentServiceUrl + "/actuator/health",
                    String.class
            );
            return Health.up()
                    .withDetail("paymentService", "available")
                    .build();
        } catch (Exception e) {
            return Health.down()
                    .withDetail("paymentService", "unavailable")
                    .withException(e)
                    .build();
        }
    }
}
```

### Health Check Endpoints

```
GET /actuator/health          → overall status
GET /actuator/health/liveness → is the process alive?
GET /actuator/health/readiness → can it serve traffic?
```

```yaml
# Enable liveness and readiness probes
management:
  endpoint:
    health:
      probes:
        enabled: true
      group:
        liveness:
          include: livenessState
        readiness:
          include: readinessState, db
```

---

## Metrics with Micrometer

### Dependency (included with actuator)

```yaml
management:
  metrics:
    tags:
      application: ${spring.application.name}
  endpoints:
    web:
      exposure:
        include: health, info, metrics, prometheus
```

### Custom Metrics

```java
@Service
public class OrderService {

    private final Counter orderCounter;
    private final Timer orderTimer;

    public OrderService(MeterRegistry registry) {
        this.orderCounter = registry.counter("orders.created");
        this.orderTimer = registry.timer("orders.processing.time");
    }

    public Order createOrder(OrderRequest request) {
        return orderTimer.record(() -> {
            Order order = orderRepository.save(Order.create(request));
            orderCounter.increment();
            return order;
        });
    }
}
```
