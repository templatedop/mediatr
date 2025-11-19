# Go-MediatR Quick Reference Card

> Fast reference for common patterns and code snippets

---

## Installation

```bash
go get github.com/mehdihadeli/go-mediatr
```

---

## Basic Patterns

### Command Pattern (Write Operation)

```go
// 1. Define Command & Response
type CreateOrderCommand struct {
    UserID uuid.UUID `validate:"required"`
    Items  []Item    `validate:"required,min=1"`
}

type CreateOrderResponse struct {
    OrderID uuid.UUID
}

// 2. Create Handler
type CreateOrderHandler struct {
    repo OrderRepository
}

func (h *CreateOrderHandler) Handle(ctx context.Context, cmd *CreateOrderCommand) (*CreateOrderResponse, error) {
    order := NewOrder(cmd.UserID, cmd.Items)
    if err := h.repo.Save(ctx, order); err != nil {
        return nil, err
    }
    return &CreateOrderResponse{OrderID: order.ID}, nil
}

// 3. Register Handler
handler := NewCreateOrderHandler(repo)
mediatr.RegisterRequestHandler[*CreateOrderCommand, *CreateOrderResponse](handler)

// 4. Send Command
response, err := mediatr.Send[*CreateOrderCommand, *CreateOrderResponse](ctx, command)
```

---

### Query Pattern (Read Operation)

```go
// 1. Define Query & Response
type GetOrderQuery struct {
    OrderID uuid.UUID `validate:"required"`
}

type GetOrderResponse struct {
    Order *Order
}

// 2. Create Handler
type GetOrderHandler struct {
    repo OrderRepository
}

func (h *GetOrderHandler) Handle(ctx context.Context, q *GetOrderQuery) (*GetOrderResponse, error) {
    order, err := h.repo.FindByID(ctx, q.OrderID)
    if err != nil {
        return nil, err
    }
    return &GetOrderResponse{Order: order}, nil
}

// 3. Register Handler
handler := NewGetOrderHandler(repo)
mediatr.RegisterRequestHandler[*GetOrderQuery, *GetOrderResponse](handler)

// 4. Send Query
response, err := mediatr.Send[*GetOrderQuery, *GetOrderResponse](ctx, query)
```

---

### Event Pattern (Notification)

```go
// 1. Define Event
type OrderCreatedEvent struct {
    OrderID     uuid.UUID
    UserID      uuid.UUID
    TotalAmount float64
}

// 2. Create Handlers (multiple for same event)
type EmailHandler struct{}

func (h *EmailHandler) Handle(ctx context.Context, e *OrderCreatedEvent) error {
    // Send email
    return nil
}

type InventoryHandler struct{}

func (h *InventoryHandler) Handle(ctx context.Context, e *OrderCreatedEvent) error {
    // Update inventory
    return nil
}

// 3. Register Handlers
mediatr.RegisterNotificationHandlers[*OrderCreatedEvent](
    &EmailHandler{},
    &InventoryHandler{},
)

// 4. Publish Event
err := mediatr.Publish[*OrderCreatedEvent](ctx, event)
```

---

## Pipeline Behaviors

### Validation Behavior

```go
type ValidationBehavior struct {
    validator *validator.Validate
}

func (b *ValidationBehavior) Handle(ctx context.Context, request interface{}, next mediatr.RequestHandlerFunc) (interface{}, error) {
    if err := b.validator.Struct(request); err != nil {
        return nil, fmt.Errorf("validation failed: %w", err)
    }
    return next()
}

// Register
mediatr.RegisterRequestPipelineBehaviors(NewValidationBehavior())
```

---

### Logging Behavior

```go
type LoggingBehavior struct {
    logger *zap.Logger
}

func (b *LoggingBehavior) Handle(ctx context.Context, request interface{}, next mediatr.RequestHandlerFunc) (interface{}, error) {
    start := time.Now()
    b.logger.Info("Request started", zap.String("type", fmt.Sprintf("%T", request)))

    response, err := next()

    b.logger.Info("Request completed",
        zap.Duration("duration", time.Since(start)),
        zap.Error(err))

    return response, err
}
```

---

### Transaction Behavior

```go
type TransactionBehavior struct {
    db *sql.DB
}

func (b *TransactionBehavior) Handle(ctx context.Context, request interface{}, next mediatr.RequestHandlerFunc) (interface{}, error) {
    tx, err := b.db.BeginTx(ctx, nil)
    if err != nil {
        return nil, err
    }

    ctx = context.WithValue(ctx, "tx", tx)

    response, err := next()
    if err != nil {
        tx.Rollback()
        return nil, err
    }

    return response, tx.Commit()
}
```

---

### Retry Behavior

```go
type RetryBehavior struct {
    maxRetries int
}

func (b *RetryBehavior) Handle(ctx context.Context, request interface{}, next mediatr.RequestHandlerFunc) (interface{}, error) {
    var response interface{}
    var err error

    for i := 0; i < b.maxRetries; i++ {
        response, err = next()
        if err == nil {
            return response, nil
        }

        if !isRetryable(err) {
            return nil, err
        }

        time.Sleep(time.Duration(math.Pow(2, float64(i))) * time.Second)
    }

    return nil, fmt.Errorf("max retries exceeded: %w", err)
}
```

---

### Caching Behavior

```go
type CachingBehavior struct {
    cache *redis.Client
}

func (b *CachingBehavior) Handle(ctx context.Context, request interface{}, next mediatr.RequestHandlerFunc) (interface{}, error) {
    // Only cache queries
    if !isQuery(request) {
        return next()
    }

    key := generateCacheKey(request)
    if cached := b.cache.Get(ctx, key).Val(); cached != "" {
        var response interface{}
        json.Unmarshal([]byte(cached), &response)
        return response, nil
    }

    response, err := next()
    if err == nil {
        data, _ := json.Marshal(response)
        b.cache.Set(ctx, key, data, 5*time.Minute)
    }

    return response, err
}
```

---

### Authorization Behavior

```go
type AuthorizationBehavior struct {
    authService AuthService
}

func (b *AuthorizationBehavior) Handle(ctx context.Context, request interface{}, next mediatr.RequestHandlerFunc) (interface{}, error) {
    user := getUserFromContext(ctx)

    if !b.authService.IsAuthorized(user, request) {
        return nil, errors.New("unauthorized")
    }

    return next()
}
```

---

### Circuit Breaker Behavior

```go
type CircuitBreakerBehavior struct {
    breaker *gobreaker.CircuitBreaker
}

func (b *CircuitBreakerBehavior) Handle(ctx context.Context, request interface{}, next mediatr.RequestHandlerFunc) (interface{}, error) {
    result, err := b.breaker.Execute(func() (interface{}, error) {
        return next()
    })
    return result, err
}
```

---

## Registration Examples

### Register Single Handler

```go
handler := NewCreateOrderHandler(repo, logger)
err := mediatr.RegisterRequestHandler[*CreateOrderCommand, *CreateOrderResponse](handler)
```

---

### Register Multiple Event Handlers

```go
err := mediatr.RegisterNotificationHandlers[*OrderCreatedEvent](
    NewEmailHandler(),
    NewInventoryHandler(),
    NewAnalyticsHandler(),
)
```

---

### Register Pipeline Behaviors (Order Matters!)

```go
mediatr.RegisterRequestPipelineBehaviors(
    NewLoggingBehavior(logger),        // 1st: Log everything
    NewValidationBehavior(),           // 2nd: Validate input
    NewAuthorizationBehavior(),        // 3rd: Check permissions
    NewCachingBehavior(cache),         // 4th: Check cache
    NewTransactionBehavior(db),        // 5th: Begin transaction
    NewRetryBehavior(3),               // 6th: Retry on failure
    NewCircuitBreakerBehavior(),       // 7th: Circuit breaker
)
```

---

## Common Patterns

### Command with Event Publishing

```go
func (h *CreateOrderHandler) Handle(ctx context.Context, cmd *CreateOrderCommand) (*CreateOrderResponse, error) {
    // Create order
    order := NewOrder(cmd.UserID, cmd.Items)
    if err := h.repo.Save(ctx, order); err != nil {
        return nil, err
    }

    // Publish event
    event := &OrderCreatedEvent{
        OrderID:     order.ID,
        UserID:      order.UserID,
        TotalAmount: order.TotalAmount,
    }
    mediatr.Publish[*OrderCreatedEvent](ctx, event)

    return &CreateOrderResponse{OrderID: order.ID}, nil
}
```

---

### Query with Caching

```go
func (h *GetOrderHandler) Handle(ctx context.Context, q *GetOrderQuery) (*GetOrderResponse, error) {
    // Note: Caching is handled by CachingBehavior
    // Just implement the query logic
    order, err := h.repo.FindByID(ctx, q.OrderID)
    if err != nil {
        return nil, err
    }
    return &GetOrderResponse{Order: order}, nil
}
```

---

### Saga Pattern (Multi-Step Transaction)

```go
type PlaceOrderSaga struct {
    mediatr    *mediatr.Mediator
    orderRepo  OrderRepository
}

func (s *PlaceOrderSaga) Execute(ctx context.Context, cmd *PlaceOrderCommand) error {
    // Step 1: Create order
    createResp, err := mediatr.Send[*CreateOrderCommand, *CreateOrderResponse](ctx, &CreateOrderCommand{...})
    if err != nil {
        return err
    }

    // Step 2: Reserve inventory
    _, err = mediatr.Send[*ReserveInventoryCommand, *ReserveInventoryResponse](ctx, &ReserveInventoryCommand{
        OrderID: createResp.OrderID,
    })
    if err != nil {
        // Compensate: Cancel order
        mediatr.Send[*CancelOrderCommand, *CancelOrderResponse](ctx, &CancelOrderCommand{
            OrderID: createResp.OrderID,
        })
        return err
    }

    // Step 3: Process payment
    _, err = mediatr.Send[*ProcessPaymentCommand, *ProcessPaymentResponse](ctx, &ProcessPaymentCommand{
        OrderID: createResp.OrderID,
    })
    if err != nil {
        // Compensate: Release inventory and cancel order
        mediatr.Send[*ReleaseInventoryCommand, *ReleaseInventoryResponse](ctx, &ReleaseInventoryCommand{...})
        mediatr.Send[*CancelOrderCommand, *CancelOrderResponse](ctx, &CancelOrderCommand{...})
        return err
    }

    return nil
}
```

---

### Outbox Pattern

```go
type CreateOrderHandler struct {
    orderRepo  OrderRepository
    outboxRepo OutboxRepository
}

func (h *CreateOrderHandler) Handle(ctx context.Context, cmd *CreateOrderCommand) (*CreateOrderResponse, error) {
    tx := getTransactionFromContext(ctx)

    // Save order
    order := NewOrder(cmd.UserID, cmd.Items)
    if err := h.orderRepo.SaveWithTx(ctx, tx, order); err != nil {
        return nil, err
    }

    // Save event to outbox (same transaction)
    event := &OrderCreatedEvent{OrderID: order.ID, ...}
    outboxEntry := &OutboxEntry{
        EventType: "OrderCreated",
        Payload:   marshalEvent(event),
    }
    if err := h.outboxRepo.SaveWithTx(ctx, tx, outboxEntry); err != nil {
        return nil, err
    }

    // Transaction commits via TransactionBehavior
    return &CreateOrderResponse{OrderID: order.ID}, nil
}

// Background worker publishes events from outbox
type OutboxPublisher struct {
    outboxRepo OutboxRepository
}

func (p *OutboxPublisher) ProcessOutbox(ctx context.Context) {
    entries, _ := p.outboxRepo.GetUnpublished(ctx)

    for _, entry := range entries {
        event := unmarshalEvent(entry.Payload)
        if err := mediatr.Publish(ctx, event); err == nil {
            p.outboxRepo.MarkPublished(ctx, entry.ID)
        }
    }
}
```

---

## HTTP API Integration

### Gin Example

```go
func CreateOrderEndpoint(c *gin.Context) {
    var req CreateOrderRequest
    if err := c.ShouldBindJSON(&req); err != nil {
        c.JSON(400, gin.H{"error": err.Error()})
        return
    }

    cmd := &CreateOrderCommand{
        UserID: req.UserID,
        Items:  req.Items,
    }

    response, err := mediatr.Send[*CreateOrderCommand, *CreateOrderResponse](c.Request.Context(), cmd)
    if err != nil {
        c.JSON(500, gin.H{"error": err.Error()})
        return
    }

    c.JSON(201, response)
}

// Register route
router.POST("/orders", CreateOrderEndpoint)
```

---

### Echo Example

```go
func CreateOrderEndpoint(c echo.Context) error {
    var req CreateOrderRequest
    if err := c.Bind(&req); err != nil {
        return c.JSON(400, map[string]string{"error": err.Error()})
    }

    cmd := &CreateOrderCommand{...}

    response, err := mediatr.Send[*CreateOrderCommand, *CreateOrderResponse](c.Request().Context(), cmd)
    if err != nil {
        return c.JSON(500, map[string]string{"error": err.Error()})
    }

    return c.JSON(201, response)
}
```

---

## gRPC Integration

```go
type OrderServiceServer struct {
    pb.UnimplementedOrderServiceServer
}

func (s *OrderServiceServer) CreateOrder(ctx context.Context, req *pb.CreateOrderRequest) (*pb.CreateOrderResponse, error) {
    cmd := &CreateOrderCommand{
        UserID: uuid.MustParse(req.UserId),
        Items:  mapProtoItems(req.Items),
    }

    response, err := mediatr.Send[*CreateOrderCommand, *CreateOrderResponse](ctx, cmd)
    if err != nil {
        return nil, status.Errorf(codes.Internal, "failed to create order: %v", err)
    }

    return &pb.CreateOrderResponse{
        OrderId: response.OrderID.String(),
    }, nil
}
```

---

## Message Queue Integration

### RabbitMQ Publisher

```go
type OrderCreatedEventHandler struct {
    rabbitmq *amqp.Channel
}

func (h *OrderCreatedEventHandler) Handle(ctx context.Context, e *OrderCreatedEvent) error {
    body, err := json.Marshal(e)
    if err != nil {
        return err
    }

    return h.rabbitmq.Publish(
        "orders",           // exchange
        "order.created",    // routing key
        false,
        false,
        amqp.Publishing{
            ContentType: "application/json",
            Body:        body,
        },
    )
}
```

---

### RabbitMQ Consumer

```go
func ConsumeOrderMessages(ch *amqp.Channel) {
    msgs, _ := ch.Consume("order_queue", "", false, false, false, false, nil)

    for msg := range msgs {
        var event OrderCreatedEvent
        json.Unmarshal(msg.Body, &event)

        // Send to MediatR
        err := mediatr.Publish[*OrderCreatedEvent](context.Background(), &event)

        if err == nil {
            msg.Ack(false)
        } else {
            msg.Nack(false, true) // Requeue
        }
    }
}
```

---

## Testing Patterns

### Mock Repository

```go
type MockOrderRepository struct {
    mock.Mock
}

func (m *MockOrderRepository) Save(ctx context.Context, order *Order) error {
    args := m.Called(ctx, order)
    return args.Error(0)
}
```

---

### Unit Test

```go
func TestCreateOrderHandler(t *testing.T) {
    mockRepo := new(MockOrderRepository)
    handler := NewCreateOrderHandler(mockRepo)

    mockRepo.On("Save", mock.Anything, mock.AnythingOfType("*Order")).Return(nil)

    cmd := &CreateOrderCommand{UserID: uuid.New(), Items: []Item{{...}}}
    response, err := handler.Handle(context.Background(), cmd)

    assert.NoError(t, err)
    assert.NotNil(t, response)
    mockRepo.AssertExpectations(t)
}
```

---

### Integration Test

```go
func TestOrderFlow(t *testing.T) {
    db := setupTestDB(t)
    defer db.Close()

    repo := NewOrderRepository(db)
    handler := NewCreateOrderHandler(repo)

    mediatr.RegisterRequestHandler[*CreateOrderCommand, *CreateOrderResponse](handler)

    cmd := &CreateOrderCommand{...}
    response, err := mediatr.Send[*CreateOrderCommand, *CreateOrderResponse](context.Background(), cmd)

    assert.NoError(t, err)
    assert.NotEqual(t, uuid.Nil, response.OrderID)

    // Verify in database
    order, _ := repo.FindByID(context.Background(), response.OrderID)
    assert.NotNil(t, order)
}
```

---

## Common Errors & Solutions

### Error: "Handler not found"

**Cause**: Handler not registered

**Solution**:
```go
// Ensure handler is registered before sending
mediatr.RegisterRequestHandler[*MyCommand, *MyResponse](handler)
```

---

### Error: "Validation failed"

**Cause**: ValidationBehavior catching invalid input

**Solution**: Check struct tags
```go
type MyCommand struct {
    Name string `validate:"required,min=3"`
    Age  int    `validate:"required,gte=0"`
}
```

---

### Error: Events not firing

**Cause**: Notification handlers not registered

**Solution**:
```go
mediatr.RegisterNotificationHandlers[*MyEvent](
    &Handler1{},
    &Handler2{},
)
```

---

## Performance Tips

1. **Use Connection Pooling**
```go
db, _ := sql.Open("postgres", dsn)
db.SetMaxOpenConns(25)
db.SetMaxIdleConns(5)
```

2. **Cache Queries**
```go
// Use CachingBehavior for read-heavy queries
```

3. **Async Event Processing**
```go
// Don't block on event handlers
go mediatr.Publish(ctx, event)
```

4. **Batch Operations**
```go
// Group multiple operations in single transaction
```

5. **Index Database**
```sql
CREATE INDEX idx_orders_user_id ON orders(user_id);
```

---

## Folder Structure

```
/service
├── cmd/
│   └── api/
│       └── main.go                    # Entry point
├── internal/
│   ├── application/
│   │   ├── commands/
│   │   │   ├── create_order.go
│   │   │   └── handlers/
│   │   │       └── create_order_handler.go
│   │   ├── queries/
│   │   │   ├── get_order.go
│   │   │   └── handlers/
│   │   │       └── get_order_handler.go
│   │   ├── events/
│   │   │   ├── order_created.go
│   │   │   └── handlers/
│   │   │       ├── email_handler.go
│   │   │       └── inventory_handler.go
│   │   └── behaviors/
│   │       ├── validation_behavior.go
│   │       ├── logging_behavior.go
│   │       └── transaction_behavior.go
│   ├── domain/
│   │   └── order/
│   │       ├── order.go
│   │       └── repository.go
│   └── infrastructure/
│       ├── persistence/
│       │   └── postgres/
│       └── messaging/
│           └── rabbitmq/
└── go.mod
```

---

## Quick Checklist

- [ ] Install go-mediatr
- [ ] Define command/query structs
- [ ] Create handlers
- [ ] Register handlers with MediatR
- [ ] Register pipeline behaviors
- [ ] Send commands/queries via mediatr.Send()
- [ ] Publish events via mediatr.Publish()
- [ ] Add validation tags to structs
- [ ] Write unit tests
- [ ] Write integration tests

---

**More Details**: See full documentation in README.md, USE-CASES.md, and PRACTICAL-EXAMPLES.md
