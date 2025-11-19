# Go-MediatR Use Cases for Microservices Architecture

## Overview
This document outlines practical use cases for implementing the Go-MediatR library in microservices architecture. Each use case addresses real-world challenges and demonstrates how the Mediator pattern enhances decoupling, testability, and maintainability.

---

## Table of Contents
1. [Core CQRS Patterns](#1-core-cqrs-patterns)
2. [Event-Driven Communication](#2-event-driven-communication)
3. [Cross-Cutting Concerns with Pipeline Behaviors](#3-cross-cutting-concerns-with-pipeline-behaviors)
4. [Service Integration Patterns](#4-service-integration-patterns)
5. [Data Consistency Patterns](#5-data-consistency-patterns)
6. [Resilience Patterns](#6-resilience-patterns)
7. [Security & Authorization](#7-security--authorization)
8. [Advanced Microservices Patterns](#8-advanced-microservices-patterns)

---

## 1. Core CQRS Patterns

### 1.1 Command Pattern - State Mutation Operations

**Problem**: Tight coupling between API handlers and business logic makes code hard to test and maintain.

**Solution**: Use MediatR commands to separate concerns.

**Use Cases**:
- **User Registration**: `CreateUserCommand` → Validates, creates user, triggers welcome email
- **Order Processing**: `CreateOrderCommand` → Validates inventory, creates order, reserves stock
- **Payment Processing**: `ProcessPaymentCommand` → Validates payment, updates transaction status
- **Profile Updates**: `UpdateProfileCommand` → Validates data, updates user profile, publishes event

**Benefits**:
- Single responsibility per command handler
- Easy to test in isolation
- Clear separation between API layer and business logic
- Async processing capabilities

**Example Structure**:
```go
type CreateOrderCommand struct {
    UserID      uuid.UUID
    ProductIDs  []uuid.UUID
    TotalAmount float64
}

type CreateOrderCommandHandler struct {
    orderRepo    OrderRepository
    inventoryAPI InventoryService
}
```

---

### 1.2 Query Pattern - Data Retrieval Operations

**Problem**: Complex query logic scattered across controllers leads to code duplication.

**Solution**: Centralize query logic in dedicated handlers.

**Use Cases**:
- **User Lookup**: `GetUserByIDQuery` → Retrieves user with caching
- **Order History**: `GetOrderHistoryQuery` → Fetches paginated order history
- **Product Search**: `SearchProductsQuery` → Full-text search with filters
- **Dashboard Stats**: `GetDashboardStatsQuery` → Aggregates data from multiple sources
- **Report Generation**: `GenerateReportQuery` → Complex data aggregation and transformation

**Benefits**:
- Optimized read models separate from write models
- Easier to implement caching strategies
- Query logic reusable across different API endpoints
- Can use different data stores for reads vs writes

**Example Structure**:
```go
type GetOrderHistoryQuery struct {
    UserID   uuid.UUID
    Page     int
    PageSize int
    Status   string
}

type GetOrderHistoryQueryHandler struct {
    readDB    *sql.DB
    cacheRepo CacheRepository
}
```

---

## 2. Event-Driven Communication

### 2.1 Domain Events - Intra-Service Communication

**Problem**: When an action occurs, multiple side effects need to happen, leading to tightly coupled code.

**Solution**: Publish domain events that trigger multiple handlers.

**Use Cases**:
- **Order Placed Event**: Triggers inventory update, notification, analytics tracking
- **User Registered Event**: Sends welcome email, creates wallet, logs analytics
- **Payment Completed Event**: Updates order status, sends receipt, triggers fulfillment
- **Product Price Changed Event**: Updates cache, notifies subscribers, logs audit trail

**Benefits**:
- Loose coupling between components
- Easy to add new side effects without modifying existing code
- Natural fit for event sourcing
- Each handler can fail independently

**Example Structure**:
```go
type OrderPlacedEvent struct {
    OrderID    uuid.UUID
    UserID     uuid.UUID
    TotalAmount float64
    Products   []Product
}

// Multiple handlers for same event
type NotificationHandler struct { }
type InventoryUpdateHandler struct { }
type AnalyticsHandler struct { }
```

---

### 2.2 Integration Events - Inter-Service Communication

**Problem**: Services need to communicate without direct dependencies.

**Solution**: Use notifications to publish events to message queues/event bus.

**Use Cases**:
- **Order Service → Shipping Service**: Order approved, trigger shipping
- **Payment Service → Order Service**: Payment confirmed, complete order
- **Inventory Service → Catalog Service**: Stock levels changed, update availability
- **User Service → Email Service**: User action occurred, send notification

**Benefits**:
- Services remain independent
- Easy to add new subscribing services
- Natural message queue integration (RabbitMQ, Kafka, NATS)
- Supports eventual consistency

**Example Structure**:
```go
type PaymentCompletedIntegrationEvent struct {
    OrderID       uuid.UUID
    TransactionID uuid.UUID
    Amount        float64
}

type MessageQueuePublisherHandler struct {
    rabbitMQ *amqp.Channel
}

type OrderStatusUpdateHandler struct {
    orderRepo OrderRepository
}
```

---

## 3. Cross-Cutting Concerns with Pipeline Behaviors

### 3.1 Validation Behavior

**Problem**: Validation logic scattered across handlers and duplicated.

**Solution**: Centralized validation pipeline behavior.

**Use Cases**:
- Validate all commands before execution
- Check business rules consistency
- Ensure data integrity

**Benefits**:
- DRY principle - validation in one place
- Automatic validation for all requests
- Early failure before handler execution

**Example**:
```go
type ValidationBehavior struct {
    validator *validator.Validate
}

func (b *ValidationBehavior) Handle(ctx context.Context, request interface{},
    next mediatr.RequestHandlerFunc) (interface{}, error) {
    if err := b.validator.Struct(request); err != nil {
        return nil, fmt.Errorf("validation failed: %w", err)
    }
    return next()
}
```

---

### 3.2 Logging & Monitoring Behavior

**Problem**: Inconsistent logging across different handlers.

**Solution**: Centralized logging behavior for all requests.

**Use Cases**:
- Request/Response logging for debugging
- Performance monitoring and metrics
- Error tracking and alerting
- Audit trail for compliance

**Benefits**:
- Consistent log format across all handlers
- Performance metrics automatically tracked
- Easy to add distributed tracing (Jaeger, Zipkin)

**Example**:
```go
type LoggingBehavior struct {
    logger *zap.Logger
}

func (b *LoggingBehavior) Handle(ctx context.Context, request interface{},
    next mediatr.RequestHandlerFunc) (interface{}, error) {
    start := time.Now()
    b.logger.Info("Executing request", zap.String("type", fmt.Sprintf("%T", request)))

    response, err := next()

    duration := time.Since(start)
    b.logger.Info("Request completed",
        zap.Duration("duration", duration),
        zap.Error(err))

    return response, err
}
```

---

### 3.3 Caching Behavior

**Problem**: Repetitive database queries for frequently accessed data.

**Solution**: Transparent caching layer via pipeline behavior.

**Use Cases**:
- Cache query results for read-heavy operations
- Invalidate cache on command execution
- Multi-level caching (memory, Redis)

**Benefits**:
- Reduces database load
- Improves response times
- Cache logic separate from business logic

**Example**:
```go
type CachingBehavior struct {
    cache redis.Client
}

func (b *CachingBehavior) Handle(ctx context.Context, request interface{},
    next mediatr.RequestHandlerFunc) (interface{}, error) {
    // Only cache queries, not commands
    if _, ok := request.(Query); !ok {
        return next()
    }

    key := generateCacheKey(request)
    if cached := b.cache.Get(key); cached != nil {
        return cached, nil
    }

    response, err := next()
    if err == nil {
        b.cache.Set(key, response, 5*time.Minute)
    }

    return response, err
}
```

---

### 3.4 Transaction Management Behavior

**Problem**: Inconsistent transaction handling across handlers.

**Solution**: Automatic transaction management via behavior.

**Use Cases**:
- Wrap command handlers in database transactions
- Automatic rollback on errors
- Distributed transaction coordination (Saga pattern)

**Benefits**:
- Consistent error handling
- Automatic rollback
- Handlers don't manage transactions directly

**Example**:
```go
type TransactionBehavior struct {
    db *sql.DB
}

func (b *TransactionBehavior) Handle(ctx context.Context, request interface{},
    next mediatr.RequestHandlerFunc) (interface{}, error) {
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

    if err := tx.Commit(); err != nil {
        return nil, err
    }

    return response, nil
}
```

---

### 3.5 Rate Limiting Behavior

**Problem**: Need to protect services from overload.

**Solution**: Rate limiting at the request level.

**Use Cases**:
- Protect expensive operations
- Prevent abuse
- Fair resource distribution

**Example**:
```go
type RateLimitBehavior struct {
    limiter *rate.Limiter
}

func (b *RateLimitBehavior) Handle(ctx context.Context, request interface{},
    next mediatr.RequestHandlerFunc) (interface{}, error) {
    if !b.limiter.Allow() {
        return nil, errors.New("rate limit exceeded")
    }
    return next()
}
```

---

## 4. Service Integration Patterns

### 4.1 API Gateway Integration

**Problem**: Orchestrating multiple microservice calls from API gateway.

**Solution**: Use MediatR to coordinate service calls.

**Use Cases**:
- **Order Placement**: Call inventory, pricing, user services in sequence
- **User Profile Aggregation**: Combine data from multiple services
- **Payment Processing**: Coordinate with payment gateway, fraud check, order service

**Benefits**:
- Clean orchestration logic
- Easy to test integration flows
- Retry and error handling in behaviors

---

### 4.2 Message Queue Integration

**Problem**: Processing messages from RabbitMQ/Kafka consistently.

**Solution**: Map queue messages to MediatR commands/notifications.

**Use Cases**:
- **Queue Consumer**: Receives message → Creates command → Processes via handler
- **Event Publishing**: Handler completion → Publishes to queue
- **Dead Letter Queue Handling**: Failed messages → Retry command → Log errors

**Benefits**:
- Consistent message processing
- Easy to test without queue infrastructure
- Reuse handlers for both API and queue inputs

---

### 4.3 gRPC Service Implementation

**Problem**: Implementing gRPC services with complex business logic.

**Solution**: gRPC handlers delegate to MediatR commands/queries.

**Use Cases**:
- gRPC endpoint receives request → Maps to command → Returns response
- Streaming responses via query handlers
- Bidirectional streaming with notification handlers

**Benefits**:
- gRPC layer is thin and focused on serialization
- Business logic remains protocol-agnostic
- Easy to expose same logic via REST and gRPC

---

## 5. Data Consistency Patterns

### 5.1 Outbox Pattern

**Problem**: Ensuring database changes and event publishing are atomic.

**Solution**: Write events to outbox table in same transaction, publish separately.

**Use Cases**:
- Order created → Save order + outbox event in transaction → Publish event later
- User registered → Save user + outbox event → Email sent reliably

**Implementation**:
- Command handler saves entity + outbox record
- Background worker publishes outbox events
- Notification handlers consume events

---

### 5.2 Saga Pattern (Distributed Transactions)

**Problem**: Coordinating multi-step transactions across services.

**Solution**: Use MediatR to orchestrate saga steps.

**Use Cases**:
- **Order Saga**: Reserve inventory → Process payment → Create shipment → Complete order
- **Compensation**: If step fails, trigger compensating commands

**Implementation**:
- Saga orchestrator sends commands sequentially
- Each command handler updates saga state
- On failure, send compensating commands

---

## 6. Resilience Patterns

### 6.1 Retry Behavior

**Problem**: Transient failures cause operations to fail unnecessarily.

**Solution**: Automatic retry logic via pipeline behavior.

**Use Cases**:
- Retry database deadlocks
- Retry external API calls
- Exponential backoff for rate-limited APIs

**Example**:
```go
type RetryBehavior struct {
    maxRetries int
}

func (b *RetryBehavior) Handle(ctx context.Context, request interface{},
    next mediatr.RequestHandlerFunc) (interface{}, error) {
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

### 6.2 Circuit Breaker Behavior

**Problem**: Cascading failures when dependent services are down.

**Solution**: Circuit breaker prevents calls to failing services.

**Use Cases**:
- Protect against failing external APIs
- Prevent database overload
- Graceful degradation

**Example**:
```go
type CircuitBreakerBehavior struct {
    breaker *gobreaker.CircuitBreaker
}

func (b *CircuitBreakerBehavior) Handle(ctx context.Context, request interface{},
    next mediatr.RequestHandlerFunc) (interface{}, error) {
    result, err := b.breaker.Execute(func() (interface{}, error) {
        return next()
    })
    return result, err
}
```

---

### 6.3 Timeout Behavior

**Problem**: Long-running operations block resources.

**Solution**: Enforce timeouts on all requests.

**Example**:
```go
type TimeoutBehavior struct {
    timeout time.Duration
}

func (b *TimeoutBehavior) Handle(ctx context.Context, request interface{},
    next mediatr.RequestHandlerFunc) (interface{}, error) {
    ctx, cancel := context.WithTimeout(ctx, b.timeout)
    defer cancel()

    done := make(chan struct{})
    var response interface{}
    var err error

    go func() {
        response, err = next()
        close(done)
    }()

    select {
    case <-done:
        return response, err
    case <-ctx.Done():
        return nil, errors.New("request timeout")
    }
}
```

---

## 7. Security & Authorization

### 7.1 Authorization Behavior

**Problem**: Inconsistent authorization checks across handlers.

**Solution**: Centralized authorization via pipeline behavior.

**Use Cases**:
- Check user permissions before command execution
- Role-based access control (RBAC)
- Resource-level authorization

**Example**:
```go
type AuthorizationBehavior struct {
    authService AuthService
}

func (b *AuthorizationBehavior) Handle(ctx context.Context, request interface{},
    next mediatr.RequestHandlerFunc) (interface{}, error) {
    user := getUserFromContext(ctx)

    if !b.authService.IsAuthorized(user, request) {
        return nil, errors.New("unauthorized")
    }

    return next()
}
```

---

### 7.2 Audit Logging Behavior

**Problem**: Compliance requirements for tracking user actions.

**Solution**: Automatic audit logging for sensitive operations.

**Use Cases**:
- Track all data modifications
- Log user access to sensitive resources
- Maintain compliance audit trail

**Example**:
```go
type AuditBehavior struct {
    auditRepo AuditRepository
}

func (b *AuditBehavior) Handle(ctx context.Context, request interface{},
    next mediatr.RequestHandlerFunc) (interface{}, error) {
    user := getUserFromContext(ctx)

    audit := AuditLog{
        UserID:    user.ID,
        Action:    fmt.Sprintf("%T", request),
        Timestamp: time.Now(),
        Data:      request,
    }

    response, err := next()

    audit.Success = err == nil
    audit.Error = err

    b.auditRepo.Save(audit)

    return response, err
}
```

---

## 8. Advanced Microservices Patterns

### 8.1 CQRS with Event Sourcing

**Problem**: Need complete audit trail and ability to rebuild state.

**Solution**: Store events instead of current state.

**Implementation**:
- Commands append events to event store
- Event handlers update read models
- Queries read from optimized read models

**Use Cases**:
- Financial transactions requiring complete history
- Complex business domains needing temporal queries
- Systems requiring point-in-time state reconstruction

---

### 8.2 Async Processing with Background Jobs

**Problem**: Long-running operations block HTTP requests.

**Solution**: Commands trigger async background jobs.

**Use Cases**:
- Report generation
- Bulk data processing
- Email sending
- Image/video processing

**Implementation**:
- Command handler queues job (Redis, RabbitMQ)
- Background worker picks up job
- Worker sends command to MediatR for processing

---

### 8.3 Multi-Tenancy Support

**Problem**: Isolating data between tenants.

**Solution**: Tenant-aware pipeline behavior.

**Use Cases**:
- SaaS applications with multiple customers
- Ensure data isolation
- Tenant-specific configuration

**Example**:
```go
type TenantBehavior struct {}

func (b *TenantBehavior) Handle(ctx context.Context, request interface{},
    next mediatr.RequestHandlerFunc) (interface{}, error) {
    tenantID := getTenantFromContext(ctx)

    // Inject tenant filter into query context
    ctx = context.WithValue(ctx, "tenantID", tenantID)

    return next()
}
```

---

### 8.4 Feature Flags

**Problem**: Gradual rollout of new features.

**Solution**: Feature flag behavior controls handler execution.

**Example**:
```go
type FeatureFlagBehavior struct {
    flagService FeatureFlagService
}

func (b *FeatureFlagBehavior) Handle(ctx context.Context, request interface{},
    next mediatr.RequestHandlerFunc) (interface{}, error) {
    feature := getFeatureName(request)

    if !b.flagService.IsEnabled(feature) {
        return nil, errors.New("feature not enabled")
    }

    return next()
}
```

---

### 8.5 Request Deduplication

**Problem**: Duplicate requests due to retries or network issues.

**Solution**: Idempotency check via pipeline behavior.

**Use Cases**:
- Payment processing
- Order creation
- Any operation that shouldn't execute twice

**Example**:
```go
type IdempotencyBehavior struct {
    cache redis.Client
}

func (b *IdempotencyBehavior) Handle(ctx context.Context, request interface{},
    next mediatr.RequestHandlerFunc) (interface{}, error) {
    idempotencyKey := getIdempotencyKey(ctx)

    if cached := b.cache.Get(idempotencyKey); cached != nil {
        return cached, nil
    }

    response, err := next()
    if err == nil {
        b.cache.Set(idempotencyKey, response, 24*time.Hour)
    }

    return response, err
}
```

---

## Implementation Priority

### Phase 1: Foundation (Week 1-2)
1. Basic CQRS setup (Commands & Queries)
2. Simple domain events
3. Validation behavior
4. Logging behavior

### Phase 2: Core Microservices (Week 3-4)
1. Integration events for inter-service communication
2. Message queue integration (RabbitMQ/NATS)
3. Transaction management
4. Caching behavior

### Phase 3: Resilience (Week 5-6)
1. Retry behavior
2. Circuit breaker
3. Timeout behavior
4. Rate limiting

### Phase 4: Advanced (Week 7-8)
1. Event sourcing (if needed)
2. Saga pattern for distributed transactions
3. Multi-tenancy
4. Feature flags
5. Request deduplication

---

## Recommended Tech Stack

### Core Libraries
- **MediatR**: github.com/mehdihadeli/go-mediatr
- **Validation**: github.com/go-playground/validator/v10
- **Logging**: go.uber.org/zap or github.com/rs/zerolog
- **Configuration**: github.com/spf13/viper

### Resilience
- **Circuit Breaker**: github.com/sony/gobreaker
- **Rate Limiting**: golang.org/x/time/rate
- **Retry**: github.com/avast/retry-go

### Data & Messaging
- **Database**: PostgreSQL with pgx driver
- **Caching**: Redis (github.com/go-redis/redis)
- **Message Queue**: RabbitMQ (github.com/rabbitmq/amqp091-go) or NATS

### Observability
- **Tracing**: OpenTelemetry
- **Metrics**: Prometheus (github.com/prometheus/client_golang)
- **Distributed Tracing**: Jaeger or Zipkin

---

## Testing Strategy

### Unit Tests
- Test handlers in isolation
- Mock dependencies
- Fast feedback loop

### Integration Tests
- Test with real dependencies (database, cache)
- Use testcontainers for isolated environment
- Test pipeline behaviors

### End-to-End Tests
- Test complete workflows
- Verify event publishing
- Test saga compensation logic

---

## Folder Structure Recommendation

```
/microservice
├── cmd/
│   └── api/
│       └── main.go
├── internal/
│   ├── application/
│   │   ├── commands/
│   │   │   ├── create_order_command.go
│   │   │   └── create_order_handler.go
│   │   ├── queries/
│   │   │   ├── get_order_query.go
│   │   │   └── get_order_handler.go
│   │   ├── events/
│   │   │   ├── order_created_event.go
│   │   │   └── order_created_handler.go
│   │   └── behaviors/
│   │       ├── validation_behavior.go
│   │       ├── logging_behavior.go
│   │       └── transaction_behavior.go
│   ├── domain/
│   │   ├── order/
│   │   │   ├── order.go
│   │   │   └── repository.go
│   │   └── errors/
│   ├── infrastructure/
│   │   ├── persistence/
│   │   │   └── postgres/
│   │   ├── messaging/
│   │   │   └── rabbitmq/
│   │   └── cache/
│   │       └── redis/
│   └── api/
│       ├── http/
│       │   └── handlers/
│       └── grpc/
├── pkg/
│   └── shared/
└── go.mod
```

---

## Summary

Go-MediatR solves critical microservices challenges:

1. **Decoupling**: Services communicate through messages, not direct calls
2. **Testability**: Handlers are isolated and easy to test
3. **Maintainability**: Cross-cutting concerns in behaviors, not scattered
4. **Scalability**: Easy to add new features without modifying existing code
5. **Resilience**: Built-in patterns for retry, circuit breaking, timeouts
6. **Consistency**: Uniform approach to handling requests across services

Start with basic CQRS patterns and gradually add behaviors as needed. The library's flexibility allows you to implement patterns incrementally without major refactoring.
