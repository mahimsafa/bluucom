# Multi-Tenant E-Commerce Platform - Architecture Documentation & Implementation Plan

## Table of Contents
1. [Executive Summary](#executive-summary)
2. [System Architecture](#system-architecture)
3. [Technology Stack](#technology-stack)
4. [Microservices Design](#microservices-design)
5. [API Design](#api-design)
6. [Database Architecture](#database-architecture)
7. [Communication Patterns](#communication-patterns)
8. [Caching Strategy](#caching-strategy)
9. [Third-Party Integration Interfaces](#third-party-integration-interfaces)
10. [Security & Authentication](#security--authentication)
11. [Monitoring & Observability](#monitoring--observability)
12. [Development Phases](#development-phases)
13. [Implementation Guidelines](#implementation-guidelines)

---

## Executive Summary

This document outlines the architecture for a multi-tenant e-commerce platform inspired by Shopify's marketplace functionality. The platform will support thousands of merchants (tenants), each operating their independent online stores with full administrative control and customer-facing storefronts.

**Key Objectives:**
- Microservices architecture with independent deployable services
- Multi-tenancy at the application level
- Two primary API interfaces: Admin API and Storefront API
- Database independence between microservices
- Inter-service communication via gRPC, TCP, and RabbitMQ
- Redis-based caching layer
- Modular design for easy third-party integrations

---

## System Architecture

### 1. High-Level Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                      Client Applications                      │
│  (Web Apps, Mobile Apps, Third-party Integrations)           │
└──────────────────────────┬──────────────────────────────────┘
                           │
                           │ HTTPS/REST API
                           │
┌──────────────────────────▼──────────────────────────────────┐
│                    API Gateway Layer                          │
│  ┌────────────────────────────────────────────────────────┐ │
│  │  - Request Routing & Load Balancing                    │ │
│  │  - Rate Limiting & Throttling                           │ │
│  │  - Authentication & Authorization                      │ │
│  │  - Request/Response Transformation                     │ │
│  │  - API Versioning                                      │ │
│  └────────────────────────────────────────────────────────┘ │
└──────────────────────────┬──────────────────────────────────┘
                           │
        ┌──────────────────┴──────────────────┐
        │                                      │
        ▼                                      ▼
┌──────────────┐                    ┌─────────────────────┐
│  Admin API  │                    │  Storefront API     │
│  (Internal) │                    │  (Public-facing)    │
└──────┬──────┘                    └──────────┬──────────┘
       │                                      │
       └──────────────┬───────────────────────┘
                      │
       ┌──────────────┴──────────────┐
       │                             │
       ▼                             ▼
┌─────────────────────────────────────────────────────────────┐
│                   Microservices Layer                        │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐       │
│  │   Auth   │ │ Customer │ │ Product  │ │  Order  │ ...  │
│  │ Service  │ │ Service  │ │ Service  │ │ Service │       │
│  └──────────┘ └──────────┘ └──────────┘ └──────────┘       │
│                                                             │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐       │
│  │  Shop    │ │Shipping │ │Inventory│ │Payment  │ ...  │
│  │ Service  │ │ Service │ │ Service │ │ Service │       │
│  └──────────┘ └──────────┘ └──────────┘ └──────────┘       │
│                                                             │
│  ┌──────────┐ ┌──────────┐                                │
│  │Promotion │ │  Users   │                                │
│  │ Service  │ │ Service  │                                │
│  └──────────┘ └──────────┘                                │
└──────────────────┬────────────────────────────────────────┘
                   │
      ┌────────────┼────────────┐
      │            │            │
      ▼            ▼            ▼
┌──────────┐  ┌──────────┐  ┌──────────┐
│ Postgres │  │   Redis  │  │ RabbitMQ │
│          │  │  Cache   │  │  Queue   │
└──────────┘  └──────────┘  └──────────┘
```

### 2. Multi-Tenancy Model

**Tenant Isolation Strategy:**
- **Application-level isolation**: Each request includes tenant context
- **Database per tenant**: Optional, but initially shared database with tenant_id columns
- **Schema-per-tenant**: PostgreSQL schemas for tenant isolation
- **Row-level security**: PostgreSQL RLS policies for additional security

**Tenant Context Flow:**
```
Client Request
    ↓
Header: X-Tenant-ID or X-Shop-Domain
    ↓
API Gateway extracts & validates tenant
    ↓
Propagates tenant context to all microservices
    ↓
Each microservice applies tenant-specific logic
```

---

## Technology Stack

### Core Technologies

| Component | Technology | Version/Notes |
|-----------|-----------|--------------|
| **API Gateway** | Kong / Traefik / AWS API Gateway | Request routing and management |
| **Runtime** | Node.js (NestJS) | TypeScript-based framework |
| **Database** | PostgreSQL 14+ | Primary database |
| **ORM** | Drizzle ORM | Type-safe, fast, lightweight |
| **Cache** | Redis 7+ | Distributed caching |
| **Message Queue** | RabbitMQ | Async messaging |
| **API Communication** | gRPC | High-performance RPC |
| **Binary Protocol** | TCP | Custom binary protocol for high-throughput |

### Development Tools

- **Language**: TypeScript 5+
- **Package Manager**: pnpm
- **Build Tool**: Turbo (Monorepo)
- **Testing**: Jest, Supertest
- **Code Quality**: ESLint, Prettier
- **API Documentation**: OpenAPI/Swagger

---

## Microservices Design

### 1. Auth Service
**Responsibility**: Authentication, authorization, session management, OAuth/OIDC

**Key Features:**
- User authentication (JWT-based)
- Role-based access control (RBAC)
- Multi-factor authentication (MFA)
- OAuth 2.0 / OIDC integration
- Session management
- API key management
- Tenant authentication

**Database Schema:**
```sql
-- users table
- id (UUID)
- tenant_id (UUID)
- email
- password_hash
- role
- status
- created_at
- updated_at

-- sessions table
- id (UUID)
- user_id (UUID)
- token (JWT)
- expires_at
- ip_address
- user_agent

-- api_keys table
- id (UUID)
- tenant_id (UUID)
- key_hash
- permissions
- expires_at
```

**Endpoints** (Admin API):
- `POST /admin/auth/login`
- `POST /admin/auth/logout`
- `POST /admin/auth/refresh-token`
- `GET /admin/auth/me`
- `GET /admin/auth/users`
- `POST /admin/auth/users`
- `PUT /admin/auth/users/:id`
- `DELETE /admin/auth/users/:id`

---

### 2. Shop Service
**Responsibility**: Shop/tenant management, shop configuration

**Key Features:**
- Create/update shop profiles
- Shop settings and preferences
- Domain management
- Shop status (active/inactive)
- Shop subscription/plan
- Shop-specific features

**Database Schema:**
```sql
-- shops table
- id (UUID)
- domain
- name
- description
- email
- phone
- country
- currency
- timezone
- status
- plan_id
- settings (JSONB)
- created_at
- updated_at

-- shop_domains table
- id (UUID)
- shop_id (UUID)
- domain
- is_primary
- ssl_enabled
- created_at
```

**Endpoints** (Admin API):
- `GET /admin/shops`
- `GET /admin/shops/:id`
- `POST /admin/shops`
- `PUT /admin/shops/:id`
- `DELETE /admin/shops/:id`
- `PUT /admin/shops/:id/settings`
- `POST /admin/shops/:id/domains`

**gRPC Interfaces:**
```protobuf
service ShopService {
  rpc GetShop(GetShopRequest) returns (Shop);
  rpc CreateShop(CreateShopRequest) returns (Shop);
  rpc UpdateShop(UpdateShopRequest) returns (Shop);
  rpc ValidateShopDomain(ValidateDomainRequest) returns (ValidateDomainResponse);
}
```

---

### 3. Product Service
**Responsibility**: Product catalog management

**Key Features:**
- CRUD operations for products
- Product variants (size, color, etc.)
- Product images and media
- Product tags and categories
- Inventory tracking integration
- Product search and filtering
- SEO management

**Database Schema:**
```sql
-- products table
- id (UUID)
- tenant_id (UUID)
- title
- description
- slug
- sku
- barcode
- price
- compare_at_price
- cost_per_item
- status
- type
- vendor
- tags (TEXT[])
- meta_title
- meta_description
- created_at
- updated_at

-- product_variants table
- id (UUID)
- product_id (UUID)
- title
- price
- sku
- barcode
- inventory_policy
- weight
- weight_unit
- created_at

-- product_images table
- id (UUID)
- product_id (UUID)
- variant_id (UUID)
- url
- alt_text
- position
- created_at

-- product_options table
- id (UUID)
- product_id (UUID)
- name
- values (JSONB)
- position
```

**Endpoints** (Admin API):
- `GET /admin/products` (with filtering, pagination, search)
- `GET /admin/products/:id`
- `POST /admin/products`
- `PUT /admin/products/:id`
- `DELETE /admin/products/:id`
- `POST /admin/products/:id/duplicate`
- `PUT /admin/products/:id/variants`
- `POST /admin/products/:id/images`

**Endpoints** (Storefront API):
- `GET /api/products` (public catalog)
- `GET /api/products/:id` (product details)
- `GET /api/products/search` (full-text search)
- `GET /api/products/:id/recommendations` (AI-powered)

**gRPC Interfaces:**
```protobuf
service ProductService {
  rpc GetProduct(GetProductRequest) returns (Product);
  rpc GetProducts(GetProductsRequest) returns (ProductList);
  rpc CreateProduct(CreateProductRequest) returns (Product);
  rpc UpdateProduct(UpdateProductRequest) returns (Product);
  rpc DeleteProduct(DeleteProductRequest) returns (Empty);
  rpc SearchProducts(SearchRequest) returns (ProductList);
}
```

---

### 4. Inventory Service
**Responsibility**: Inventory management, stock tracking

**Key Features:**
- Real-time inventory tracking
- Stock adjustments
- Low stock alerts
- Multi-location inventory
- Inventory history/audit log
- Stock reservations
- Inventory automation rules

**Database Schema:**
```sql
-- inventory_items table
- id (UUID)
- tenant_id (UUID)
- product_id (UUID)
- variant_id (UUID)
- sku
- quantity
- reserved_quantity
- available_quantity
- location_id (UUID)
- reorder_point
- reorder_quantity
- cost
- updated_at

-- inventory_locations table
- id (UUID)
- tenant_id (UUID)
- name
- address
- country
- type (warehouse, store, etc.)
- is_default
- created_at

-- inventory_adjustments table
- id (UUID)
- item_id (UUID)
- quantity_change
- reason
- reference_type
- reference_id
- created_by
- created_at

-- inventory_transactions table
- id (UUID)
- item_id (UUID)
- transaction_type
- quantity
- unit_cost
- total_cost
- reference_id
- created_at
```

**Endpoints** (Admin API):
- `GET /admin/inventory`
- `GET /admin/inventory/:id`
- `POST /admin/inventory/adjustments`
- `GET /admin/inventory/locations`
- `POST /admin/inventory/locations`
- `GET /admin/inventory/transactions`
- `POST /admin/inventory/transfers` (location-to-location)

**gRPC Interfaces:**
```protobuf
service InventoryService {
  rpc GetInventory(GetInventoryRequest) returns (Inventory);
  rpc UpdateInventory(UpdateInventoryRequest) returns (Inventory);
  rpc ReserveInventory(ReserveRequest) returns (ReserveResponse);
  rpc ReleaseInventory(ReleaseRequest) returns (Empty);
  rpc AdjustInventory(AdjustRequest) returns (Inventory);
}
```

**RabbitMQ Events:**
- `inventory.low_stock` - Published when stock falls below threshold
- `inventory.out_of_stock` - Published when stock reaches zero
- `inventory.adjusted` - Published after any inventory adjustment

---

### 5. Order Service
**Responsibility**: Order processing, order management

**Key Features:**
- Order creation and processing
- Order status workflow
- Order fulfillment tracking
- Refund and return management
- Order history
- Order search and filtering
- Order analytics

**Database Schema:**
```sql
-- orders table
- id (UUID)
- tenant_id (UUID)
- order_number
- customer_id (UUID)
- email
- status
- financial_status
- fulfillment_status
- currency
- subtotal
- total_tax
- total_shipping
- total_discount
- total
- payment_status
- billing_address (JSONB)
- shipping_address (JSONB)
- notes
- created_at
- updated_at
- cancelled_at

-- order_items table
- id (UUID)
- order_id (UUID)
- product_id (UUID)
- variant_id (UUID)
- title
- sku
- quantity
- price
- total
- requires_shipping
- created_at

-- order_fulfillments table
- id (UUID)
- order_id (UUID)
- status
- tracking_number
- tracking_company
- shipped_at
- created_at

-- order_refunds table
- id (UUID)
- order_id (UUID)
- amount
- reason
- processed_at
- created_at
```

**Endpoints** (Admin API):
- `GET /admin/orders`
- `GET /admin/orders/:id`
- `POST /admin/orders`
- `PUT /admin/orders/:id`
- `POST /admin/orders/:id/fulfill`
- `POST /admin/orders/:id/cancel`
- `POST /admin/orders/:id/refund`
- `GET /admin/orders/:id/invoice`

**Endpoints** (Storefront API):
- `POST /api/orders` (create order)
- `GET /api/orders/:id` (order status)
- `GET /api/orders/:id/tracking`

**gRPC Interfaces:**
```protobuf
service OrderService {
  rpc GetOrder(GetOrderRequest) returns (Order);
  rpc CreateOrder(CreateOrderRequest) returns (Order);
  rpc UpdateOrderStatus(UpdateStatusRequest) returns (Order);
  rpc GetOrdersByCustomer(GetOrdersRequest) returns (OrderList);
}
```

**RabbitMQ Events:**
- `order.created` - Published when order is created
- `order.fulfilled` - Published when order is fulfilled
- `order.cancelled` - Published when order is cancelled
- `order.refunded` - Published when order is refunded

---

### 6. Customer Service
**Responsibility**: Customer data management

**Key Features:**
- Customer profiles
- Customer segmentation
- Customer communication preferences
- Order history integration
- Customer addresses
- Customer tags
- Customer lifetime value tracking

**Database Schema:**
```sql
-- customers table
- id (UUID)
- tenant_id (UUID)
- email
- phone
- first_name
- last_name
- accepts_marketing
- total_spent
- orders_count
- tags (TEXT[])
- note
- status
- created_at
- updated_at

-- customer_addresses table
- id (UUID)
- customer_id (UUID)
- type (billing, shipping)
- first_name
- last_name
- company
- address1
- address2
- city
- state
- country
- zip
- phone
- is_default
- created_at

-- customer_segments table
- id (UUID)
- tenant_id (UUID)
- name
- description
- criteria (JSONB)
- created_at
```

**Endpoints** (Admin API):
- `GET /admin/customers`
- `GET /admin/customers/:id`
- `POST /admin/customers`
- `PUT /admin/customers/:id`
- `DELETE /admin/customers/:id`
- `GET /admin/customers/:id/orders`
- `GET /admin/customers/segments`

**Endpoints** (Storefront API):
- `GET /api/customers/me`
- `PUT /api/customers/me`
- `POST /api/customers/addresses`
- `PUT /api/customers/addresses/:id`
- `DELETE /api/customers/addresses/:id`

**gRPC Interfaces:**
```protobuf
service CustomerService {
  rpc GetCustomer(GetCustomerRequest) returns (Customer);
  rpc CreateCustomer(CreateCustomerRequest) returns (Customer);
  rpc UpdateCustomer(UpdateCustomerRequest) returns (Customer);
  rpc SearchCustomers(SearchRequest) returns (CustomerList);
}
```

---

### 7. Shipping Service
**Responsibility**: Shipping calculation, carrier integration

**Key Features:**
- Shipping rate calculation
- Carrier integration interface
- Shipping zones and rules
- Packaging configurations
- Shipping methods
- Tracking integration
- Delivery customization

**Database Schema:**
```sql
-- shipping_methods table
- id (UUID)
- tenant_id (UUID)
- name
- carrier
- service_code
- zone_id
- price
- free_shipping_threshold
- is_active
- created_at

-- shipping_zones table
- id (UUID)
- tenant_id (UUID)
- name
- countries (TEXT[])
- states (TEXT[])
- is_default
- created_at

-- shipping_carriers table
- id (UUID)
- tenant_id (UUID)
- name
- type (custom, third_party)
- config (JSONB)
- api_credentials (JSONB, encrypted)
- is_active
- created_at

-- packages table
- id (UUID)
- tenant_id (UUID)
- name
- length
- width
- height
- weight
- unit
```

**Endpoints** (Admin API):
- `GET /admin/shipping/methods`
- `POST /admin/shipping/methods`
- `PUT /admin/shipping/methods/:id`
- `DELETE /admin/shipping/methods/:id`
- `GET /admin/shipping/zones`
- `GET /admin/shipping/carriers`

**Endpoints** (Storefront API):
- `POST /api/shipping/rates` (calculate shipping)
- `GET /api/shipping/track/:tracking_number`

**gRPC Interfaces:**
```protobuf
service ShippingService {
  rpc CalculateShipping(ShippingRequest) returns (ShippingResponse);
  rpc GetShippingRates(GetRatesRequest) returns (RatesResponse);
  rpc TrackShipment(TrackRequest) returns (TrackingResponse);
}
```

**Modular Integration Interface:**
```typescript
// Common interface for third-party shipping providers
interface IShippingProvider {
  name: string;
  
  // Calculate shipping rates for given items and destination
  calculateRates(request: CalculateRatesRequest): Promise<ShippingRate[]>;
  
  // Create shipping label
  createLabel(request: CreateLabelRequest): Promise<ShippingLabel>;
  
  // Track shipment
  trackShipment(trackingNumber: string): Promise<TrackingInfo>;
  
  // Cancel shipment
  cancelShipment(trackingNumber: string): Promise<boolean>;
  
  // Validate address
  validateAddress(address: Address): Promise<AddressValidationResult>;
}
```

---

### 8. Payment Service
**Responsibility**: Payment processing, payment gateway integration

**Key Features:**
- Payment method management
- Payment gateway abstraction
- Payment processing
- Refunds and disputes
- Payment method tokenization
- Subscription payments
- Multiple payment providers support

**Database Schema:**
```sql
-- payment_methods table
- id (UUID)
- tenant_id (UUID)
- customer_id (UUID)
- type (card, bank_account, etc.)
- provider
- token (encrypted)
- last4
- brand
- expiry_month
- expiry_year
- is_default
- created_at

-- payments table
- id (UUID)
- tenant_id (UUID)
- order_id (UUID)
- amount
- currency
- status
- provider
- transaction_id
- payment_method_id
- captured_at
- created_at

-- refunds table
- id (UUID)
- payment_id (UUID)
- amount
- reason
- status
- transaction_id
- created_at
```

**Endpoints** (Admin API):
- `GET /admin/payments`
- `GET /admin/payments/:id`
- `POST /admin/payments/:id/capture`
- `POST /admin/payments/:id/refund`
- `GET /admin/payments/methods`

**Endpoints** (Storefront API):
- `POST /api/payments` (process payment)
- `POST /api/payments/methods` (save payment method)

**gRPC Interfaces:**
```protobuf
service PaymentService {
  rpc ProcessPayment(ProcessPaymentRequest) returns (PaymentResponse);
  rpc CapturePayment(CaptureRequest) returns (Payment);
  rpc RefundPayment(RefundRequest) returns (Refund);
  rpc GetPaymentStatus(GetStatusRequest) returns (PaymentStatus);
}
```

**Modular Integration Interface:**
```typescript
// Common interface for third-party payment providers
interface IPaymentProvider {
  name: string;
  
  // Charge payment
  charge(request: ChargeRequest): Promise<ChargeResponse>;
  
  // Capture authorized payment
  capture(authorizationId: string, amount: number): Promise<CaptureResponse>;
  
  // Refund payment
  refund(paymentId: string, amount: number): Promise<RefundResponse>;
  
  // Create customer
  createCustomer(data: CustomerData): Promise<CustomerResponse>;
  
  // Save payment method
  savePaymentMethod(customerId: string, method: PaymentMethod): Promise<PaymentMethodToken>;
  
  // Delete payment method
  deletePaymentMethod(token: string): Promise<boolean>;
  
  // 3D Secure authentication
  authenticate3D(request: Auth3DRequest): Promise<Auth3DResponse>;
}
```

**Supported Providers:**
- Stripe
- PayPal
- Square
- Authorize.Net
- Mollie
- Razorpay
- Custom payment processors

---

### 9. Promotion Service
**Responsibility**: Discounts, coupons, promotional rules

**Key Features:**
- Discount codes
- Automatic discounts
- Bulk discounts
- Free shipping promotions
- Bundle deals
- Seasonal promotions
- A/B testing for promotions

**Database Schema:**
```sql
-- promotions table
- id (UUID)
- tenant_id (UUID)
- name
- type (percentage, fixed_amount, free_shipping, buy_x_get_y)
- value
- usage_limit
- usage_count
- starts_at
- ends_at
- minimum_purchase
- customer_segments (JSONB)
- products (UUID[])
- status
- created_at

-- discount_codes table
- id (UUID)
- tenant_id (UUID)
- code
- promotion_id
- usage_limit
- usage_count
- is_active
- created_at

-- promotion_usage table
- id (UUID)
- promotion_id
- order_id
- customer_id
- amount_saved
- used_at
```

**Endpoints** (Admin API):
- `GET /admin/promotions`
- `POST /admin/promotions`
- `PUT /admin/promotions/:id`
- `DELETE /admin/promotions/:id`
- `POST /admin/discount-codes`
- `GET /admin/promotions/usage`

**Endpoints** (Storefront API):
- `POST /api/discount-codes/validate`
- `GET /api/promotions` (active promotions)

**gRPC Interfaces:**
```protobuf
service PromotionService {
  rpc GetPromotion(GetPromotionRequest) returns (Promotion);
  rpc ValidateDiscountCode(ValidateCodeRequest) returns (Discount);
  rpc ApplyPromotion(ApplyPromotionRequest) returns (PromotionResult);
  rpc GetActivePromotions(GetActiveRequest) returns (PromotionList);
}
```

---

### 10. Users Service
**Responsibility**: Staff user management for shops

**Key Features:**
- Staff user accounts
- Role and permissions management
- Access control
- Activity logging
- Invitations

**Database Schema:**
```sql
-- staff_users table
- id (UUID)
- tenant_id (UUID)
- shop_id (UUID)
- user_id (UUID)
- role_id (UUID)
- permissions (JSONB)
- status
- invited_at
- last_login_at
- created_at

-- roles table
- id (UUID)
- tenant_id (UUID)
- name
- permissions (JSONB)
- is_system_role
- created_at

-- staff_invitations table
- id (UUID)
- tenant_id (UUID)
- email
- role_id
- token
- expires_at
- created_at
```

**Endpoints** (Admin API):
- `GET /admin/users`
- `POST /admin/users`
- `PUT /admin/users/:id`
- `DELETE /admin/users/:id`
- `GET /admin/users/roles`
- `POST /admin/users/invitations`

---

### 11. Core Service
**Responsibility**: Configuration, health checks, system management

**Key Features:**
- System configuration
- Feature flags
- Health monitoring
- Service discovery
- Utility functions

---
