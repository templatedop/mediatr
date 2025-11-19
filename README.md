# Go-MediatR Microservices Implementation Guide

> A comprehensive guide for implementing the Mediator pattern in Go microservices using [go-mediatr](https://github.com/mehdihadeli/go-mediatr)

## What is Go-MediatR?

Go-MediatR is a Go implementation of the Mediator pattern, inspired by C#'s MediatR library. It enables decoupled communication in microservices through:

- **Request/Response Pattern** (Commands & Queries)
- **Notification Pattern** (Domain Events)
- **Pipeline Behaviors** (Cross-cutting concerns)

## Why Use Go-MediatR in Microservices?

### Problems It Solves

1. **Tight Coupling**: Services directly depend on each other
2. **Code Duplication**: Validation, logging repeated everywhere
3. **Difficult Testing**: Hard to test handlers in isolation
4. **Inconsistent Patterns**: Different approaches across services
5. **Complex Orchestration**: Hard to manage multi-step workflows

### Benefits

✅ **Decoupling**: Components communicate through messages
✅ **Testability**: Handlers are isolated and easy to test
✅ **Maintainability**: Cross-cutting concerns in one place
✅ **Scalability**: Easy to add new features without changing existing code
✅ **Consistency**: Uniform approach across all services

## Quick Start

### Installation

```bash
go get github.com/mehdihadeli/go-mediatr
```

### 5-Minute Example

```go
package main

import (
    "context"
    "fmt"
    "github.com/mehdihadeli/go-mediatr"
)

// 1. Define a command
type CreateUserCommand struct {
    Name  string `validate:"required"`
    Email string `validate:"required,email"`
}

type CreateUserResponse struct {
    UserID string
}

// 2. Create a handler
type CreateUserHandler struct{}

func (h *CreateUserHandler) Handle(ctx context.Context, cmd *CreateUserCommand) (*CreateUserResponse, error) {
    fmt.Printf("Creating user: %s\n", cmd.Name)
    return &CreateUserResponse{UserID: "123"}, nil
}

func main() {
    // 3. Register the handler
    handler := &CreateUserHandler{}
    mediatr.RegisterRequestHandler[*CreateUserCommand, *CreateUserResponse](handler)

    // 4. Send the command
    ctx := context.Background()
    cmd := &CreateUserCommand{Name: "John", Email: "john@example.com"}

    response, err := mediatr.Send[*CreateUserCommand, *CreateUserResponse](ctx, cmd)
    if err != nil {
        panic(err)
    }

    fmt.Printf("User created: %s\n", response.UserID)
}
```

## Documentation Overview

This repository contains comprehensive documentation for implementing Go-MediatR in microservices:

### 📚 [GO-MEDIATR-USE-CASES.md](./GO-MEDIATR-USE-CASES.md)

**Comprehensive use cases organized by category:**

1. **Core CQRS Patterns**
   - Commands for state mutations
   - Queries for data retrieval

2. **Event-Driven Communication**
   - Domain events (intra-service)
   - Integration events (inter-service)

3. **Cross-Cutting Concerns (Pipeline Behaviors)**
   - Validation
   - Logging & Monitoring
   - Caching
   - Transaction Management
   - Rate Limiting

4. **Service Integration Patterns**
   - API Gateway orchestration
   - Message Queue integration
   - gRPC service implementation

5. **Data Consistency Patterns**
   - Outbox Pattern
   - Saga Pattern (distributed transactions)

6. **Resilience Patterns**
   - Retry with exponential backoff
   - Circuit Breaker
   - Timeout handling

7. **Security & Authorization**
   - Authorization behaviors
   - Audit logging

8. **Advanced Microservices Patterns**
   - Event Sourcing
   - Async background jobs
   - Multi-tenancy
   - Feature flags
   - Request deduplication

### 💻 [PRACTICAL-EXAMPLES.md](./PRACTICAL-EXAMPLES.md)

**Complete, runnable code examples:**

- Full project structure
- Order Service implementation with:
  - Commands (CreateOrder)
  - Queries (GetOrder)
  - Events (OrderCreated with multiple handlers)
  - Pipeline Behaviors (Validation, Logging, Transaction)
- Testing examples (unit & integration)
- In-memory repository for quick prototyping

### 🗺️ [IMPLEMENTATION-ROADMAP.md](./IMPLEMENTATION-ROADMAP.md)

**8-week implementation plan:**

- **Phase 1 (Week 1-2)**: Foundation - Basic CQRS, Events, Behaviors
- **Phase 2 (Week 3-4)**: Infrastructure - Database, API, Message Queue
- **Phase 3 (Week 5-6)**: Resilience - Retry, Circuit Breaker, Caching
- **Phase 4 (Week 7-8)**: Production - Security, Deployment, Monitoring

Includes:
- Daily task breakdowns
- Service-specific examples
- Common pitfalls & solutions
- Success metrics
- Tool recommendations

## Core Concepts

### 1. Commands (Write Operations)

Commands change system state and return a result.

```go
type CreateOrderCommand struct {
    UserID      uuid.UUID
    ProductIDs  []uuid.UUID
    TotalAmount float64
}

type CreateOrderHandler struct {
    repo OrderRepository
}

func (h *CreateOrderHandler) Handle(ctx context.Context, cmd *CreateOrderCommand) (*OrderResponse, error) {
    order := NewOrder(cmd.UserID, cmd.ProductIDs)
    if err := h.repo.Save(ctx, order); err != nil {
        return nil, err
    }
    return &OrderResponse{OrderID: order.ID}, nil
}
```

### 2. Queries (Read Operations)

Queries retrieve data without side effects.

```go
type GetOrderQuery struct {
    OrderID uuid.UUID
}

type GetOrderHandler struct {
    repo OrderRepository
}

func (h *GetOrderHandler) Handle(ctx context.Context, q *GetOrderQuery) (*OrderResponse, error) {
    order, err := h.repo.FindByID(ctx, q.OrderID)
    if err != nil {
        return nil, err
    }
    return &OrderResponse{Order: order}, nil
}
```

### 3. Events (Notifications)

Events trigger multiple handlers for a single occurrence.

```go
type OrderCreatedEvent struct {
    OrderID     uuid.UUID
    UserID      uuid.UUID
    TotalAmount float64
}

// Handler 1: Send email
type EmailNotificationHandler struct{}

func (h *EmailNotificationHandler) Handle(ctx context.Context, e *OrderCreatedEvent) error {
    // Send confirmation email
    return nil
}

// Handler 2: Update inventory
type InventoryUpdateHandler struct{}

func (h *InventoryUpdateHandler) Handle(ctx context.Context, e *OrderCreatedEvent) error {
    // Reserve stock
    return nil
}

// Register multiple handlers
mediatr.RegisterNotificationHandlers[*OrderCreatedEvent](
    &EmailNotificationHandler{},
    &InventoryUpdateHandler{},
)

// Publish event
mediatr.Publish(ctx, &OrderCreatedEvent{...})
```

### 4. Pipeline Behaviors (Middleware)

Behaviors wrap all requests with cross-cutting concerns.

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

// Register behaviors (executed in order)
mediatr.RegisterRequestPipelineBehaviors(
    NewLoggingBehavior(),
    NewValidationBehavior(),
    NewTransactionBehavior(),
)
```

## Common Use Cases by Service Type

### E-Commerce Services

**Order Service**
- Commands: CreateOrder, UpdateOrderStatus, CancelOrder
- Queries: GetOrder, GetOrderHistory
- Events: OrderPlaced, OrderConfirmed, OrderShipped

**Inventory Service**
- Commands: AddStock, ReserveStock, ReleaseStock
- Queries: GetStockLevel, CheckAvailability
- Events: StockReserved, StockLevelLow

**Payment Service**
- Commands: ProcessPayment, RefundPayment
- Queries: GetPaymentStatus
- Events: PaymentProcessed, PaymentFailed

### SaaS Services

**User Service**
- Commands: RegisterUser, UpdateProfile, ChangePassword
- Queries: GetUser, SearchUsers
- Events: UserRegistered, UserUpdated

**Subscription Service**
- Commands: CreateSubscription, UpgradePlan, CancelSubscription
- Queries: GetSubscription, GetUsageMetrics
- Events: SubscriptionCreated, PlanUpgraded

**Billing Service**
- Commands: GenerateInvoice, ProcessPayment
- Queries: GetInvoices, GetPaymentHistory
- Events: InvoiceGenerated, PaymentReceived

## Architecture Patterns

### CQRS (Command Query Responsibility Segregation)

```
┌─────────────┐
│   API       │
└──────┬──────┘
       │
       ├────────────┬────────────┐
       ▼            ▼            ▼
  ┌─────────┐ ┌─────────┐ ┌─────────┐
  │Command  │ │ Query   │ │ Event   │
  └────┬────┘ └────┬────┘ └────┬────┘
       │           │           │
       ▼           ▼           ▼
  ┌─────────┐ ┌─────────┐ ┌─────────┐
  │Handler  │ │Handler  │ │Handlers │
  └────┬────┘ └────┬────┘ └────┬────┘
       │           │           │
       ▼           ▼           ▼
  ┌─────────┐ ┌─────────┐ ┌─────────┐
  │Write DB │ │Read DB  │ │Side     │
  │         │ │(Cached) │ │Effects  │
  └─────────┘ └─────────┘ └─────────┘
```

### Event-Driven Microservices

```
┌──────────────┐         ┌──────────────┐
│Order Service │         │Email Service │
│              │         │              │
│ CreateOrder ─┼──┐      │              │
└──────────────┘  │      └──────────────┘
                  │              ▲
                  │              │
                  ▼              │
            ┌──────────┐         │
            │ Message  │─────────┤
            │  Queue   │         │
            └──────────┘         │
                  │              │
                  │              │
                  ├──────────────┤
                  │              │
                  ▼              ▼
┌──────────────┐         ┌──────────────┐
│Inventory Svc │         │Analytics Svc │
└──────────────┘         └──────────────┘
```

### Pipeline Behaviors Execution Order

```
Request
  │
  ▼
┌─────────────────┐
│ Logging         │ ◄─ 1. Log request start
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Validation      │ ◄─ 2. Validate input
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Authorization   │ ◄─ 3. Check permissions
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Caching         │ ◄─ 4. Check cache
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Transaction     │ ◄─ 5. Begin transaction
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Retry           │ ◄─ 6. Retry on failure
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Handler         │ ◄─ 7. Execute business logic
└────────┬────────┘
         │
         ▼
      Response
```

## Technology Stack Recommendations

### Core
- **Go**: 1.21+
- **MediatR**: github.com/mehdihadeli/go-mediatr
- **Validation**: github.com/go-playground/validator/v10

### Data
- **Database**: PostgreSQL (with pgx driver)
- **Caching**: Redis
- **Message Queue**: RabbitMQ, NATS, or Kafka

### Observability
- **Logging**: zap or zerolog
- **Metrics**: Prometheus
- **Tracing**: OpenTelemetry + Jaeger

### Resilience
- **Circuit Breaker**: github.com/sony/gobreaker
- **Retry**: github.com/avast/retry-go
- **Rate Limiting**: golang.org/x/time/rate

### API
- **HTTP Framework**: Gin, Echo, or Chi
- **gRPC**: google.golang.org/grpc

## Best Practices

### 1. Command Naming
✅ **Good**: `CreateOrderCommand`, `UpdateUserCommand`
❌ **Bad**: `OrderCommand`, `UserCommand`

### 2. Handler Responsibility
✅ **Good**: Single responsibility, no direct external calls
❌ **Bad**: Handler calling multiple services directly

### 3. Event Design
✅ **Good**: Past tense, immutable, rich with context
❌ **Bad**: Present tense, mutable, minimal data

### 4. Behavior Order
✅ **Good**: Logging → Validation → Auth → Transaction
❌ **Bad**: Random order

### 5. Error Handling
✅ **Good**: Wrap errors with context
❌ **Bad**: Swallow errors or generic messages

## Performance Considerations

### Optimization Tips

1. **Use Connection Pooling**: For database and Redis
2. **Implement Caching**: For frequently accessed queries
3. **Async Event Processing**: Don't block on event handlers
4. **Batch Operations**: Group database writes when possible
5. **Index Optimization**: Ensure queries are indexed
6. **Profile Regularly**: Use pprof to identify bottlenecks

### Benchmarks

Expected performance (on modern hardware):

- **Command Execution**: 1-5ms (in-memory)
- **Query Execution**: 5-20ms (with DB)
- **Event Publishing**: < 1ms
- **Pipeline Overhead**: < 0.5ms per behavior

## Testing Strategy

### Unit Tests
```go
func TestCreateOrderHandler(t *testing.T) {
    mockRepo := &MockOrderRepository{}
    handler := NewCreateOrderHandler(mockRepo)

    cmd := &CreateOrderCommand{...}
    response, err := handler.Handle(context.Background(), cmd)

    assert.NoError(t, err)
    assert.NotNil(t, response)
}
```

### Integration Tests
```go
func TestOrderFlow_Integration(t *testing.T) {
    // Setup real dependencies
    db := setupTestDB()
    defer db.Close()

    // Test full flow
    createResp := sendCommand(CreateOrderCommand{...})
    getResp := sendQuery(GetOrderQuery{OrderID: createResp.OrderID})

    assert.Equal(t, createResp.OrderID, getResp.Order.ID)
}
```

## Troubleshooting

### Common Issues

**Issue**: Handler not found
**Solution**: Ensure handler is registered before sending request

**Issue**: Events not firing
**Solution**: Check if notification handlers are registered

**Issue**: Validation not working
**Solution**: Verify ValidationBehavior is registered first in pipeline

**Issue**: Transaction not rolling back
**Solution**: Ensure TransactionBehavior is wrapping the handler

## Migration Guide

### From Existing Codebase

1. **Identify Commands/Queries**: Extract from existing handlers
2. **Create MediatR Handlers**: Wrap existing business logic
3. **Add Behaviors Incrementally**: Start with logging, then validation
4. **Migrate Endpoint by Endpoint**: Don't rewrite everything at once
5. **Add Tests**: Ensure behavior matches before removing old code

## Contributing

Contributions are welcome! Please:

1. Read the use cases document
2. Check the practical examples
3. Follow the Go style guide
4. Add tests for new features
5. Update documentation

## Resources

### Official Documentation
- [Go-MediatR GitHub](https://github.com/mehdihadeli/go-mediatr)
- [MediatR C# Original](https://github.com/jbogard/MediatR)

### Learning Materials
- [CQRS Pattern - Martin Fowler](https://martinfowler.com/bliki/CQRS.html)
- [Microservices Patterns](https://microservices.io/patterns/)
- [Domain-Driven Design](https://www.domainlanguage.com/ddd/)

### Community
- GitHub Issues: Report bugs or request features
- Discussions: Ask questions and share experiences

## License

This documentation is provided as-is for educational and commercial use.

---

## Quick Links

- 📚 **[Use Cases](./GO-MEDIATR-USE-CASES.md)** - Comprehensive patterns and solutions
- 💻 **[Examples](./PRACTICAL-EXAMPLES.md)** - Complete working code
- 🗺️ **[Roadmap](./IMPLEMENTATION-ROADMAP.md)** - 8-week implementation plan

---

**Ready to get started?**

1. Read [GO-MEDIATR-USE-CASES.md](./GO-MEDIATR-USE-CASES.md) to understand patterns
2. Study [PRACTICAL-EXAMPLES.md](./PRACTICAL-EXAMPLES.md) for implementation
3. Follow [IMPLEMENTATION-ROADMAP.md](./IMPLEMENTATION-ROADMAP.md) for step-by-step guidance

Happy coding! 🚀
