# Saga Pattern (Distributed Transactions)

In MSA, `@Transactional` cannot span multiple services. Use Saga to coordinate multi-service operations with compensating actions.

## Saga Step Interface

```java
public interface SagaStep<T> {

    String getName();

    T execute(T context) throws Exception;

    void compensate(T context);
}
```

## Saga Orchestrator

```java
@Slf4j
public class SagaOrchestrator<T> {

    private final List<SagaStep<T>> steps = new ArrayList<>();

    public void addStep(SagaStep<T> step) {
        steps.add(step);
    }

    public T execute(T context) {
        List<SagaStep<T>> completedSteps = new ArrayList<>();

        for (SagaStep<T> step : steps) {
            try {
                log.info("Executing saga step: {}", step.getName());
                context = step.execute(context);
                completedSteps.add(step);
            } catch (Exception e) {
                log.error("Saga step failed: {}", step.getName(), e);
                compensate(completedSteps, context);
                throw new SagaException(
                        "Saga failed at step: " + step.getName(), e);
            }
        }
        return context;
    }

    private void compensate(List<SagaStep<T>> completedSteps, T context) {
        ListIterator<SagaStep<T>> iterator =
                completedSteps.listIterator(completedSteps.size());

        while (iterator.hasPrevious()) {
            SagaStep<T> step = iterator.previous();
            try {
                log.info("Compensating saga step: {}", step.getName());
                step.compensate(context);
            } catch (Exception e) {
                log.error("Compensation failed for step: {} "
                        + "- manual intervention required",
                        step.getName(), e);
            }
        }
    }
}
```

## Context Object

```java
@Data
@Builder
public class OrderContext {
    private String orderId;
    private String customerId;
    private List<OrderItem> items;
    private Long total;

    // Set by saga steps as they execute
    private String reservationId;
    private String transactionId;
}
```

## Step Implementations

### Step 1: Reserve Inventory

```java
@Component
public class ReserveInventoryStep implements SagaStep<OrderContext> {

    private final InventoryClient inventoryClient;

    @Override
    public String getName() { return "Reserve Inventory"; }

    @Override
    public OrderContext execute(OrderContext ctx) throws Exception {
        ReservationResponse response = inventoryClient.reserve(
                ctx.getOrderId(), ctx.getItems()
        );
        if (!response.isSuccess()) {
            throw new SagaStepException("Inventory reservation failed");
        }
        ctx.setReservationId(response.getReservationId());
        return ctx;
    }

    @Override
    public void compensate(OrderContext ctx) {
        inventoryClient.release(ctx.getReservationId());
    }
}
```

### Step 2: Process Payment

```java
@Component
public class ProcessPaymentStep implements SagaStep<OrderContext> {

    private final PaymentClient paymentClient;

    @Override
    public String getName() { return "Process Payment"; }

    @Override
    public OrderContext execute(OrderContext ctx) throws Exception {
        PaymentResponse response = paymentClient.charge(
                ctx.getOrderId(), ctx.getTotal()
        );
        if (!response.isSuccess()) {
            throw new SagaStepException("Payment processing failed");
        }
        ctx.setTransactionId(response.getTransactionId());
        return ctx;
    }

    @Override
    public void compensate(OrderContext ctx) {
        paymentClient.refund(ctx.getTransactionId());
    }
}
```

### Step 3: Confirm Order

```java
@Component
public class ConfirmOrderStep implements SagaStep<OrderContext> {

    private final OrderRepository orderRepository;

    @Override
    public String getName() { return "Confirm Order"; }

    @Override
    public OrderContext execute(OrderContext ctx) throws Exception {
        Order order = orderRepository.findById(ctx.getOrderId())
                .orElseThrow();
        order.updateStatus(OrderStatus.CONFIRMED);
        orderRepository.save(order);
        return ctx;
    }

    @Override
    public void compensate(OrderContext ctx) {
        Order order = orderRepository.findById(ctx.getOrderId())
                .orElseThrow();
        order.updateStatus(OrderStatus.CANCELLED);
        orderRepository.save(order);
    }
}
```

## Using the Saga

```java
@Service
public class OrderFulfillmentService {

    private final ReserveInventoryStep reserveInventoryStep;
    private final ProcessPaymentStep processPaymentStep;
    private final ConfirmOrderStep confirmOrderStep;

    public OrderContext fulfillOrder(OrderContext context) {
        SagaOrchestrator<OrderContext> saga = new SagaOrchestrator<>();
        saga.addStep(reserveInventoryStep);
        saga.addStep(processPaymentStep);
        saga.addStep(confirmOrderStep);
        return saga.execute(context);
    }
}
```

## Execution Flow

```
[Reserve Inventory] → success
[Process Payment]   → success
[Confirm Order]     → FAILS!

Compensation begins (reverse order):
  ← [Process Payment].compensate() → refund
  ← [Reserve Inventory].compensate() → release stock
```

## Orchestration vs Choreography

| Aspect | Orchestration | Choreography |
|--------|--------------|--------------|
| Coordination | Central orchestrator | Each service listens to events |
| Coupling | Services coupled to orchestrator | Services coupled to events |
| Visibility | Clear flow in one place | Flow spread across services |
| Complexity | Simpler for small flows | Better for large, evolving systems |
| Use When | < 5 steps, clear sequence | Many services, loose coupling needed |
