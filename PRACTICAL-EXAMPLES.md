# Practical Implementation Examples

This document provides complete, runnable code examples for implementing Go-MediatR patterns in a microservices architecture.

---

## Table of Contents
1. [Basic Setup](#1-basic-setup)
2. [Command Example: Create Order](#2-command-example-create-order)
3. [Query Example: Get Order](#3-query-example-get-order)
4. [Event Example: Order Created](#4-event-example-order-created)
5. [Pipeline Behaviors](#5-pipeline-behaviors)
6. [Complete Integration](#6-complete-integration)
7. [Testing Examples](#7-testing-examples)

---

## 1. Basic Setup

### Project Initialization

```bash
# Initialize Go module
go mod init github.com/yourusername/order-service

# Install dependencies
go get github.com/mehdihadeli/go-mediatr
go get github.com/go-playground/validator/v10
go get go.uber.org/zap
go get github.com/google/uuid
```

### Directory Structure

```
order-service/
├── cmd/
│   └── api/
│       └── main.go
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
│   │   │       ├── notification_handler.go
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
│       └── persistence/
│           └── order_repository.go
└── go.mod
```

---

## 2. Command Example: Create Order

### Domain Model

**File**: `internal/domain/order/order.go`

```go
package order

import (
    "time"
    "github.com/google/uuid"
)

type OrderStatus string

const (
    OrderStatusPending   OrderStatus = "PENDING"
    OrderStatusConfirmed OrderStatus = "CONFIRMED"
    OrderStatusCancelled OrderStatus = "CANCELLED"
)

type OrderItem struct {
    ProductID uuid.UUID `json:"product_id"`
    Quantity  int       `json:"quantity"`
    Price     float64   `json:"price"`
}

type Order struct {
    ID          uuid.UUID   `json:"id"`
    UserID      uuid.UUID   `json:"user_id"`
    Items       []OrderItem `json:"items"`
    TotalAmount float64     `json:"total_amount"`
    Status      OrderStatus `json:"status"`
    CreatedAt   time.Time   `json:"created_at"`
    UpdatedAt   time.Time   `json:"updated_at"`
}

func NewOrder(userID uuid.UUID, items []OrderItem) *Order {
    totalAmount := 0.0
    for _, item := range items {
        totalAmount += item.Price * float64(item.Quantity)
    }

    return &Order{
        ID:          uuid.New(),
        UserID:      userID,
        Items:       items,
        TotalAmount: totalAmount,
        Status:      OrderStatusPending,
        CreatedAt:   time.Now(),
        UpdatedAt:   time.Now(),
    }
}
```

### Repository Interface

**File**: `internal/domain/order/repository.go`

```go
package order

import (
    "context"
    "github.com/google/uuid"
)

type Repository interface {
    Save(ctx context.Context, order *Order) error
    FindByID(ctx context.Context, id uuid.UUID) (*Order, error)
    FindByUserID(ctx context.Context, userID uuid.UUID) ([]*Order, error)
    Update(ctx context.Context, order *Order) error
}
```

### Command Definition

**File**: `internal/application/commands/create_order.go`

```go
package commands

import (
    "github.com/google/uuid"
    "github.com/yourusername/order-service/internal/domain/order"
)

// CreateOrderCommand represents a request to create a new order
type CreateOrderCommand struct {
    UserID uuid.UUID         `json:"user_id" validate:"required"`
    Items  []order.OrderItem `json:"items" validate:"required,min=1,dive"`
}

// CreateOrderResponse is the result of creating an order
type CreateOrderResponse struct {
    OrderID     uuid.UUID `json:"order_id"`
    TotalAmount float64   `json:"total_amount"`
    Status      string    `json:"status"`
}
```

### Command Handler

**File**: `internal/application/commands/handlers/create_order_handler.go`

```go
package handlers

import (
    "context"
    "fmt"

    "github.com/mehdihadeli/go-mediatr"
    "github.com/yourusername/order-service/internal/application/commands"
    "github.com/yourusername/order-service/internal/application/events"
    "github.com/yourusername/order-service/internal/domain/order"
    "go.uber.org/zap"
)

type CreateOrderCommandHandler struct {
    orderRepo order.Repository
    logger    *zap.Logger
}

func NewCreateOrderCommandHandler(
    orderRepo order.Repository,
    logger *zap.Logger,
) *CreateOrderCommandHandler {
    return &CreateOrderCommandHandler{
        orderRepo: orderRepo,
        logger:    logger,
    }
}

// Handle processes the CreateOrderCommand
func (h *CreateOrderCommandHandler) Handle(
    ctx context.Context,
    cmd *commands.CreateOrderCommand,
) (*commands.CreateOrderResponse, error) {
    h.logger.Info("Creating order",
        zap.String("user_id", cmd.UserID.String()),
        zap.Int("items_count", len(cmd.Items)),
    )

    // Create domain object
    newOrder := order.NewOrder(cmd.UserID, cmd.Items)

    // Save to repository
    if err := h.orderRepo.Save(ctx, newOrder); err != nil {
        h.logger.Error("Failed to save order", zap.Error(err))
        return nil, fmt.Errorf("failed to save order: %w", err)
    }

    // Publish domain event
    event := &events.OrderCreatedEvent{
        OrderID:     newOrder.ID,
        UserID:      newOrder.UserID,
        TotalAmount: newOrder.TotalAmount,
        Items:       newOrder.Items,
    }

    if err := mediatr.Publish[*events.OrderCreatedEvent](ctx, event); err != nil {
        h.logger.Error("Failed to publish OrderCreatedEvent", zap.Error(err))
        // Note: We don't return error here as the order was created successfully
    }

    h.logger.Info("Order created successfully",
        zap.String("order_id", newOrder.ID.String()),
    )

    return &commands.CreateOrderResponse{
        OrderID:     newOrder.ID,
        TotalAmount: newOrder.TotalAmount,
        Status:      string(newOrder.Status),
    }, nil
}
```

---

## 3. Query Example: Get Order

### Query Definition

**File**: `internal/application/queries/get_order.go`

```go
package queries

import (
    "github.com/google/uuid"
    "github.com/yourusername/order-service/internal/domain/order"
)

// GetOrderQuery represents a request to retrieve an order
type GetOrderQuery struct {
    OrderID uuid.UUID `json:"order_id" validate:"required"`
}

// GetOrderResponse contains the order details
type GetOrderResponse struct {
    Order *order.Order `json:"order"`
}
```

### Query Handler

**File**: `internal/application/queries/handlers/get_order_handler.go`

```go
package handlers

import (
    "context"
    "fmt"

    "github.com/yourusername/order-service/internal/application/queries"
    "github.com/yourusername/order-service/internal/domain/order"
    "go.uber.org/zap"
)

type GetOrderQueryHandler struct {
    orderRepo order.Repository
    logger    *zap.Logger
}

func NewGetOrderQueryHandler(
    orderRepo order.Repository,
    logger *zap.Logger,
) *GetOrderQueryHandler {
    return &GetOrderQueryHandler{
        orderRepo: orderRepo,
        logger:    logger,
    }
}

// Handle processes the GetOrderQuery
func (h *GetOrderQueryHandler) Handle(
    ctx context.Context,
    query *queries.GetOrderQuery,
) (*queries.GetOrderResponse, error) {
    h.logger.Info("Fetching order", zap.String("order_id", query.OrderID.String()))

    order, err := h.orderRepo.FindByID(ctx, query.OrderID)
    if err != nil {
        h.logger.Error("Failed to fetch order", zap.Error(err))
        return nil, fmt.Errorf("failed to fetch order: %w", err)
    }

    if order == nil {
        return nil, fmt.Errorf("order not found: %s", query.OrderID)
    }

    return &queries.GetOrderResponse{
        Order: order,
    }, nil
}
```

---

## 4. Event Example: Order Created

### Event Definition

**File**: `internal/application/events/order_created.go`

```go
package events

import (
    "github.com/google/uuid"
    "github.com/yourusername/order-service/internal/domain/order"
)

// OrderCreatedEvent is published when a new order is created
type OrderCreatedEvent struct {
    OrderID     uuid.UUID         `json:"order_id"`
    UserID      uuid.UUID         `json:"user_id"`
    TotalAmount float64           `json:"total_amount"`
    Items       []order.OrderItem `json:"items"`
}
```

### Notification Handler 1: Send Email

**File**: `internal/application/events/handlers/notification_handler.go`

```go
package handlers

import (
    "context"
    "fmt"

    "github.com/yourusername/order-service/internal/application/events"
    "go.uber.org/zap"
)

type OrderCreatedNotificationHandler struct {
    logger *zap.Logger
}

func NewOrderCreatedNotificationHandler(logger *zap.Logger) *OrderCreatedNotificationHandler {
    return &OrderCreatedNotificationHandler{
        logger: logger,
    }
}

// Handle sends notification when order is created
func (h *OrderCreatedNotificationHandler) Handle(
    ctx context.Context,
    event *events.OrderCreatedEvent,
) error {
    h.logger.Info("Sending order confirmation email",
        zap.String("order_id", event.OrderID.String()),
        zap.String("user_id", event.UserID.String()),
    )

    // Here you would integrate with email service
    // emailService.SendOrderConfirmation(event.UserID, event.OrderID)

    fmt.Printf("📧 Email sent to user %s for order %s\n",
        event.UserID, event.OrderID)

    return nil
}
```

### Notification Handler 2: Update Inventory

**File**: `internal/application/events/handlers/inventory_handler.go`

```go
package handlers

import (
    "context"
    "fmt"

    "github.com/yourusername/order-service/internal/application/events"
    "go.uber.org/zap"
)

type OrderCreatedInventoryHandler struct {
    logger *zap.Logger
}

func NewOrderCreatedInventoryHandler(logger *zap.Logger) *OrderCreatedInventoryHandler {
    return &OrderCreatedInventoryHandler{
        logger: logger,
    }
}

// Handle updates inventory when order is created
func (h *OrderCreatedInventoryHandler) Handle(
    ctx context.Context,
    event *events.OrderCreatedEvent,
) error {
    h.logger.Info("Reserving inventory for order",
        zap.String("order_id", event.OrderID.String()),
        zap.Int("items", len(event.Items)),
    )

    // Here you would integrate with inventory service
    for _, item := range event.Items {
        fmt.Printf("📦 Reserved %d units of product %s\n",
            item.Quantity, item.ProductID)
        // inventoryService.ReserveStock(item.ProductID, item.Quantity)
    }

    return nil
}
```

### Notification Handler 3: Analytics

**File**: `internal/application/events/handlers/analytics_handler.go`

```go
package handlers

import (
    "context"
    "fmt"

    "github.com/yourusername/order-service/internal/application/events"
    "go.uber.org/zap"
)

type OrderCreatedAnalyticsHandler struct {
    logger *zap.Logger
}

func NewOrderCreatedAnalyticsHandler(logger *zap.Logger) *OrderCreatedAnalyticsHandler {
    return &OrderCreatedAnalyticsHandler{
        logger: logger,
    }
}

// Handle tracks analytics when order is created
func (h *OrderCreatedAnalyticsHandler) Handle(
    ctx context.Context,
    event *events.OrderCreatedEvent,
) error {
    h.logger.Info("Recording analytics for order",
        zap.String("order_id", event.OrderID.String()),
        zap.Float64("amount", event.TotalAmount),
    )

    // Here you would send to analytics service
    fmt.Printf("📊 Analytics recorded: Order value $%.2f\n", event.TotalAmount)

    return nil
}
```

---

## 5. Pipeline Behaviors

### Validation Behavior

**File**: `internal/application/behaviors/validation_behavior.go`

```go
package behaviors

import (
    "context"
    "fmt"

    "github.com/go-playground/validator/v10"
    "github.com/mehdihadeli/go-mediatr"
)

type ValidationBehavior struct {
    validator *validator.Validate
}

func NewValidationBehavior() *ValidationBehavior {
    return &ValidationBehavior{
        validator: validator.New(),
    }
}

func (b *ValidationBehavior) Handle(
    ctx context.Context,
    request interface{},
    next mediatr.RequestHandlerFunc,
) (interface{}, error) {
    // Validate the request
    if err := b.validator.Struct(request); err != nil {
        validationErrors := err.(validator.ValidationErrors)
        return nil, fmt.Errorf("validation failed: %v", validationErrors)
    }

    // Continue to next behavior or handler
    return next()
}
```

### Logging Behavior

**File**: `internal/application/behaviors/logging_behavior.go`

```go
package behaviors

import (
    "context"
    "fmt"
    "time"

    "github.com/mehdihadeli/go-mediatr"
    "go.uber.org/zap"
)

type LoggingBehavior struct {
    logger *zap.Logger
}

func NewLoggingBehavior(logger *zap.Logger) *LoggingBehavior {
    return &LoggingBehavior{
        logger: logger,
    }
}

func (b *LoggingBehavior) Handle(
    ctx context.Context,
    request interface{},
    next mediatr.RequestHandlerFunc,
) (interface{}, error) {
    requestType := fmt.Sprintf("%T", request)

    b.logger.Info("Executing request",
        zap.String("request_type", requestType),
    )

    start := time.Now()

    // Execute the handler
    response, err := next()

    duration := time.Since(start)

    if err != nil {
        b.logger.Error("Request failed",
            zap.String("request_type", requestType),
            zap.Duration("duration", duration),
            zap.Error(err),
        )
    } else {
        b.logger.Info("Request completed successfully",
            zap.String("request_type", requestType),
            zap.Duration("duration", duration),
        )
    }

    return response, err
}
```

### Transaction Behavior (Simulated)

**File**: `internal/application/behaviors/transaction_behavior.go`

```go
package behaviors

import (
    "context"
    "fmt"

    "github.com/mehdihadeli/go-mediatr"
    "go.uber.org/zap"
)

type TransactionBehavior struct {
    logger *zap.Logger
}

func NewTransactionBehavior(logger *zap.Logger) *TransactionBehavior {
    return &TransactionBehavior{
        logger: logger,
    }
}

func (b *TransactionBehavior) Handle(
    ctx context.Context,
    request interface{},
    next mediatr.RequestHandlerFunc,
) (interface{}, error) {
    // In a real implementation, you would:
    // 1. Begin database transaction
    // 2. Inject transaction into context
    // 3. Execute handler
    // 4. Commit or rollback based on error

    b.logger.Info("Starting transaction")

    response, err := next()

    if err != nil {
        b.logger.Warn("Rolling back transaction", zap.Error(err))
        // tx.Rollback()
        fmt.Println("🔄 Transaction rolled back")
        return nil, err
    }

    b.logger.Info("Committing transaction")
    // tx.Commit()
    fmt.Println("✅ Transaction committed")

    return response, nil
}
```

---

## 6. Complete Integration

### Main Application Setup

**File**: `cmd/api/main.go`

```go
package main

import (
    "context"
    "fmt"
    "log"

    "github.com/google/uuid"
    "github.com/mehdihadeli/go-mediatr"
    "go.uber.org/zap"

    "github.com/yourusername/order-service/internal/application/behaviors"
    "github.com/yourusername/order-service/internal/application/commands"
    cmdHandlers "github.com/yourusername/order-service/internal/application/commands/handlers"
    "github.com/yourusername/order-service/internal/application/events"
    eventHandlers "github.com/yourusername/order-service/internal/application/events/handlers"
    "github.com/yourusername/order-service/internal/application/queries"
    queryHandlers "github.com/yourusername/order-service/internal/application/queries/handlers"
    "github.com/yourusername/order-service/internal/domain/order"
    "github.com/yourusername/order-service/internal/infrastructure/persistence"
)

func main() {
    // Initialize logger
    logger, err := zap.NewDevelopment()
    if err != nil {
        log.Fatal(err)
    }
    defer logger.Sync()

    // Initialize repository (in-memory for demo)
    orderRepo := persistence.NewInMemoryOrderRepository()

    // Register Pipeline Behaviors (executed in order)
    // Note: Behaviors are executed in the order they are registered
    mediatr.RegisterRequestPipelineBehaviors(
        behaviors.NewLoggingBehavior(logger),
        behaviors.NewValidationBehavior(),
        behaviors.NewTransactionBehavior(logger),
    )

    // Register Command Handlers
    createOrderHandler := cmdHandlers.NewCreateOrderCommandHandler(orderRepo, logger)
    err = mediatr.RegisterRequestHandler[*commands.CreateOrderCommand, *commands.CreateOrderResponse](
        createOrderHandler,
    )
    if err != nil {
        logger.Fatal("Failed to register CreateOrderCommandHandler", zap.Error(err))
    }

    // Register Query Handlers
    getOrderHandler := queryHandlers.NewGetOrderQueryHandler(orderRepo, logger)
    err = mediatr.RegisterRequestHandler[*queries.GetOrderQuery, *queries.GetOrderResponse](
        getOrderHandler,
    )
    if err != nil {
        logger.Fatal("Failed to register GetOrderQueryHandler", zap.Error(err))
    }

    // Register Event Handlers (multiple handlers for same event)
    err = mediatr.RegisterNotificationHandlers[*events.OrderCreatedEvent](
        eventHandlers.NewOrderCreatedNotificationHandler(logger),
        eventHandlers.NewOrderCreatedInventoryHandler(logger),
        eventHandlers.NewOrderCreatedAnalyticsHandler(logger),
    )
    if err != nil {
        logger.Fatal("Failed to register OrderCreatedEvent handlers", zap.Error(err))
    }

    logger.Info("✅ All handlers registered successfully")

    // Run demo
    runDemo(logger)
}

func runDemo(logger *zap.Logger) {
    ctx := context.Background()

    fmt.Println("\n" + "="*60)
    fmt.Println("🚀 Go-MediatR Demo: Order Service")
    fmt.Println("="*60 + "\n")

    // Demo 1: Create Order (Command)
    fmt.Println("📝 Demo 1: Creating a new order...")
    fmt.Println("-" * 60)

    createOrderCmd := &commands.CreateOrderCommand{
        UserID: uuid.New(),
        Items: []order.OrderItem{
            {
                ProductID: uuid.New(),
                Quantity:  2,
                Price:     29.99,
            },
            {
                ProductID: uuid.New(),
                Quantity:  1,
                Price:     49.99,
            },
        },
    }

    createResponse, err := mediatr.Send[*commands.CreateOrderCommand, *commands.CreateOrderResponse](
        ctx,
        createOrderCmd,
    )
    if err != nil {
        logger.Error("Failed to create order", zap.Error(err))
        return
    }

    fmt.Printf("\n✅ Order created successfully!\n")
    fmt.Printf("   Order ID: %s\n", createResponse.OrderID)
    fmt.Printf("   Total: $%.2f\n", createResponse.TotalAmount)
    fmt.Printf("   Status: %s\n", createResponse.Status)

    // Demo 2: Get Order (Query)
    fmt.Println("\n" + "-"*60)
    fmt.Println("🔍 Demo 2: Retrieving the order...")
    fmt.Println("-" * 60)

    getOrderQuery := &queries.GetOrderQuery{
        OrderID: createResponse.OrderID,
    }

    getResponse, err := mediatr.Send[*queries.GetOrderQuery, *queries.GetOrderResponse](
        ctx,
        getOrderQuery,
    )
    if err != nil {
        logger.Error("Failed to get order", zap.Error(err))
        return
    }

    fmt.Printf("\n✅ Order retrieved successfully!\n")
    fmt.Printf("   Order ID: %s\n", getResponse.Order.ID)
    fmt.Printf("   User ID: %s\n", getResponse.Order.UserID)
    fmt.Printf("   Items: %d\n", len(getResponse.Order.Items))
    fmt.Printf("   Total: $%.2f\n", getResponse.Order.TotalAmount)
    fmt.Printf("   Status: %s\n", getResponse.Order.Status)

    // Demo 3: Validation Error
    fmt.Println("\n" + "-"*60)
    fmt.Println("❌ Demo 3: Testing validation (should fail)...")
    fmt.Println("-" * 60)

    invalidCmd := &commands.CreateOrderCommand{
        // Missing required UserID and Items
    }

    _, err = mediatr.Send[*commands.CreateOrderCommand, *commands.CreateOrderResponse](
        ctx,
        invalidCmd,
    )
    if err != nil {
        fmt.Printf("\n⚠️  Validation failed as expected:\n")
        fmt.Printf("   %v\n", err)
    }

    fmt.Println("\n" + "="*60)
    fmt.Println("✅ Demo completed!")
    fmt.Println("="*60 + "\n")
}
```

### In-Memory Repository (for demo)

**File**: `internal/infrastructure/persistence/order_repository.go`

```go
package persistence

import (
    "context"
    "fmt"
    "sync"

    "github.com/google/uuid"
    "github.com/yourusername/order-service/internal/domain/order"
)

// InMemoryOrderRepository is a simple in-memory implementation for demo purposes
type InMemoryOrderRepository struct {
    orders map[uuid.UUID]*order.Order
    mu     sync.RWMutex
}

func NewInMemoryOrderRepository() *InMemoryOrderRepository {
    return &InMemoryOrderRepository{
        orders: make(map[uuid.UUID]*order.Order),
    }
}

func (r *InMemoryOrderRepository) Save(ctx context.Context, o *order.Order) error {
    r.mu.Lock()
    defer r.mu.Unlock()

    r.orders[o.ID] = o
    return nil
}

func (r *InMemoryOrderRepository) FindByID(ctx context.Context, id uuid.UUID) (*order.Order, error) {
    r.mu.RLock()
    defer r.mu.RUnlock()

    o, exists := r.orders[id]
    if !exists {
        return nil, fmt.Errorf("order not found: %s", id)
    }

    return o, nil
}

func (r *InMemoryOrderRepository) FindByUserID(ctx context.Context, userID uuid.UUID) ([]*order.Order, error) {
    r.mu.RLock()
    defer r.mu.RUnlock()

    var userOrders []*order.Order
    for _, o := range r.orders {
        if o.UserID == userID {
            userOrders = append(userOrders, o)
        }
    }

    return userOrders, nil
}

func (r *InMemoryOrderRepository) Update(ctx context.Context, o *order.Order) error {
    r.mu.Lock()
    defer r.mu.Unlock()

    if _, exists := r.orders[o.ID]; !exists {
        return fmt.Errorf("order not found: %s", o.ID)
    }

    r.orders[o.ID] = o
    return nil
}
```

---

## 7. Testing Examples

### Unit Test: Command Handler

**File**: `internal/application/commands/handlers/create_order_handler_test.go`

```go
package handlers

import (
    "context"
    "testing"

    "github.com/google/uuid"
    "github.com/stretchr/testify/assert"
    "github.com/stretchr/testify/mock"
    "go.uber.org/zap"

    "github.com/yourusername/order-service/internal/application/commands"
    "github.com/yourusername/order-service/internal/domain/order"
)

// MockOrderRepository is a mock implementation of order.Repository
type MockOrderRepository struct {
    mock.Mock
}

func (m *MockOrderRepository) Save(ctx context.Context, o *order.Order) error {
    args := m.Called(ctx, o)
    return args.Error(0)
}

func (m *MockOrderRepository) FindByID(ctx context.Context, id uuid.UUID) (*order.Order, error) {
    args := m.Called(ctx, id)
    if args.Get(0) == nil {
        return nil, args.Error(1)
    }
    return args.Get(0).(*order.Order), args.Error(1)
}

func (m *MockOrderRepository) FindByUserID(ctx context.Context, userID uuid.UUID) ([]*order.Order, error) {
    args := m.Called(ctx, userID)
    return args.Get(0).([]*order.Order), args.Error(1)
}

func (m *MockOrderRepository) Update(ctx context.Context, o *order.Order) error {
    args := m.Called(ctx, o)
    return args.Error(0)
}

func TestCreateOrderCommandHandler_Handle(t *testing.T) {
    // Arrange
    mockRepo := new(MockOrderRepository)
    logger, _ := zap.NewDevelopment()
    handler := NewCreateOrderCommandHandler(mockRepo, logger)

    userID := uuid.New()
    cmd := &commands.CreateOrderCommand{
        UserID: userID,
        Items: []order.OrderItem{
            {
                ProductID: uuid.New(),
                Quantity:  2,
                Price:     29.99,
            },
        },
    }

    mockRepo.On("Save", mock.Anything, mock.AnythingOfType("*order.Order")).Return(nil)

    // Act
    response, err := handler.Handle(context.Background(), cmd)

    // Assert
    assert.NoError(t, err)
    assert.NotNil(t, response)
    assert.NotEqual(t, uuid.Nil, response.OrderID)
    assert.Equal(t, 59.98, response.TotalAmount)
    assert.Equal(t, "PENDING", response.Status)

    mockRepo.AssertExpectations(t)
}

func TestCreateOrderCommandHandler_Handle_RepositoryError(t *testing.T) {
    // Arrange
    mockRepo := new(MockOrderRepository)
    logger, _ := zap.NewDevelopment()
    handler := NewCreateOrderCommandHandler(mockRepo, logger)

    cmd := &commands.CreateOrderCommand{
        UserID: uuid.New(),
        Items: []order.OrderItem{
            {ProductID: uuid.New(), Quantity: 1, Price: 10.0},
        },
    }

    expectedError := fmt.Errorf("database error")
    mockRepo.On("Save", mock.Anything, mock.AnythingOfType("*order.Order")).Return(expectedError)

    // Act
    response, err := handler.Handle(context.Background(), cmd)

    // Assert
    assert.Error(t, err)
    assert.Nil(t, response)
    assert.Contains(t, err.Error(), "failed to save order")

    mockRepo.AssertExpectations(t)
}
```

### Integration Test: Full Flow

**File**: `cmd/api/integration_test.go`

```go
package main

import (
    "context"
    "testing"

    "github.com/google/uuid"
    "github.com/mehdihadeli/go-mediatr"
    "github.com/stretchr/testify/assert"
    "go.uber.org/zap"

    "github.com/yourusername/order-service/internal/application/behaviors"
    "github.com/yourusername/order-service/internal/application/commands"
    cmdHandlers "github.com/yourusername/order-service/internal/application/commands/handlers"
    "github.com/yourusername/order-service/internal/application/queries"
    queryHandlers "github.com/yourusername/order-service/internal/application/queries/handlers"
    "github.com/yourusername/order-service/internal/domain/order"
    "github.com/yourusername/order-service/internal/infrastructure/persistence"
)

func TestOrderCreationAndRetrieval_Integration(t *testing.T) {
    // Setup
    logger, _ := zap.NewDevelopment()
    orderRepo := persistence.NewInMemoryOrderRepository()

    // Register behaviors
    mediatr.RegisterRequestPipelineBehaviors(
        behaviors.NewValidationBehavior(),
        behaviors.NewLoggingBehavior(logger),
    )

    // Register handlers
    createHandler := cmdHandlers.NewCreateOrderCommandHandler(orderRepo, logger)
    mediatr.RegisterRequestHandler[*commands.CreateOrderCommand, *commands.CreateOrderResponse](createHandler)

    getHandler := queryHandlers.NewGetOrderQueryHandler(orderRepo, logger)
    mediatr.RegisterRequestHandler[*queries.GetOrderQuery, *queries.GetOrderResponse](getHandler)

    ctx := context.Background()

    // Test: Create order
    createCmd := &commands.CreateOrderCommand{
        UserID: uuid.New(),
        Items: []order.OrderItem{
            {ProductID: uuid.New(), Quantity: 2, Price: 25.0},
        },
    }

    createResp, err := mediatr.Send[*commands.CreateOrderCommand, *commands.CreateOrderResponse](ctx, createCmd)
    assert.NoError(t, err)
    assert.NotNil(t, createResp)

    // Test: Retrieve order
    getQuery := &queries.GetOrderQuery{
        OrderID: createResp.OrderID,
    }

    getResp, err := mediatr.Send[*queries.GetOrderQuery, *queries.GetOrderResponse](ctx, getQuery)
    assert.NoError(t, err)
    assert.NotNil(t, getResp)
    assert.Equal(t, createResp.OrderID, getResp.Order.ID)
    assert.Equal(t, 50.0, getResp.Order.TotalAmount)
}
```

---

## Running the Examples

### 1. Initialize the project

```bash
cd order-service
go mod init github.com/yourusername/order-service
go mod tidy
```

### 2. Run the main demo

```bash
go run cmd/api/main.go
```

### Expected Output:

```
============================================================
🚀 Go-MediatR Demo: Order Service
============================================================

📝 Demo 1: Creating a new order...
------------------------------------------------------------
INFO    Executing request       {"request_type": "*commands.CreateOrderCommand"}
INFO    Creating order  {"user_id": "...", "items_count": 2}
INFO    Starting transaction
📧 Email sent to user ... for order ...
📦 Reserved 2 units of product ...
📦 Reserved 1 units of product ...
📊 Analytics recorded: Order value $109.97
✅ Transaction committed
INFO    Request completed successfully  {"request_type": "*commands.CreateOrderCommand", "duration": "..."}

✅ Order created successfully!
   Order ID: ...
   Total: $109.97
   Status: PENDING

------------------------------------------------------------
🔍 Demo 2: Retrieving the order...
------------------------------------------------------------
INFO    Executing request       {"request_type": "*queries.GetOrderQuery"}
INFO    Fetching order  {"order_id": "..."}
INFO    Request completed successfully  {"request_type": "*queries.GetOrderQuery", "duration": "..."}

✅ Order retrieved successfully!
   Order ID: ...
   User ID: ...
   Items: 2
   Total: $109.97
   Status: PENDING

------------------------------------------------------------
❌ Demo 3: Testing validation (should fail)...
------------------------------------------------------------
⚠️  Validation failed as expected:
   validation failed: ...

============================================================
✅ Demo completed!
============================================================
```

### 3. Run tests

```bash
go test ./... -v
```

---

## Next Steps

1. **Add Database Integration**: Replace in-memory repository with PostgreSQL
2. **Add Message Queue**: Integrate RabbitMQ for publishing integration events
3. **Add HTTP API**: Create REST endpoints that use MediatR
4. **Add More Behaviors**: Implement caching, retry, circuit breaker
5. **Add Metrics**: Integrate Prometheus for monitoring
6. **Add Tracing**: Implement OpenTelemetry for distributed tracing

---

## Key Takeaways

1. **Commands** change state and return results
2. **Queries** retrieve data without side effects
3. **Events** enable one-to-many communication
4. **Behaviors** implement cross-cutting concerns
5. **Handlers** contain business logic in isolation
6. **Repository** abstracts data access

This architecture provides:
- ✅ Clear separation of concerns
- ✅ Easy testing
- ✅ Flexible pipeline behaviors
- ✅ Event-driven capabilities
- ✅ Scalable microservices foundation
