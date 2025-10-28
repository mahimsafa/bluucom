# API Design

## Overview

The platform exposes two main API interfaces:
- **Admin API**: For shop owners and administrators to manage their stores
- **Storefront API**: For customers to browse products and place orders

All APIs follow REST principles and use JSON for data exchange.

---

## 1. Admin API

**Base URL**: `https://api.example.com/admin/v1`

**Authentication**: Bearer token (JWT)

**Common Headers:**
```
Authorization: Bearer <token>
X-Tenant-ID: <tenant_id>
X-API-Version: 1.0
Content-Type: application/json
```

**Response Format:**
```json
{
  "success": true,
  "data": { ... },
  "meta": {
    "page": 1,
    "per_page": 20,
    "total": 100
  },
  "errors": null
}
```

### Authentication Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/admin/auth/login` | Login with email and password |
| POST | `/admin/auth/logout` | Logout current session |
| POST | `/admin/auth/refresh-token` | Refresh access token |
| GET | `/admin/auth/me` | Get current user info |

### Products

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/admin/products` | List products (with filters, search, pagination) |
| GET | `/admin/products/:id` | Get product details |
| POST | `/admin/products` | Create new product |
| PUT | `/admin/products/:id` | Update product |
| DELETE | `/admin/products/:id` | Delete product |
| POST | `/admin/products/:id/duplicate` | Duplicate product |
| PUT | `/admin/products/:id/variants` | Manage product variants |
| POST | `/admin/products/:id/images` | Upload product images |

**Query Parameters:**
- `page`, `per_page` - Pagination
- `search` - Search term
- `status` - Filter by status (active, draft, archived)
- `tags` - Filter by tags
- `vendor` - Filter by vendor
- `collection_id` - Filter by collection

### Orders

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/admin/orders` | List orders |
| GET | `/admin/orders/:id` | Get order details |
| POST | `/admin/orders` | Create order manually |
| PUT | `/admin/orders/:id` | Update order |
| POST | `/admin/orders/:id/fulfill` | Fulfill order |
| POST | `/admin/orders/:id/cancel` | Cancel order |
| POST | `/admin/orders/:id/refund` | Create refund |
| GET | `/admin/orders/:id/invoice` | Get order invoice |

**Query Parameters:**
- `status` - Filter by status
- `financial_status` - Filter by payment status
- `customer_id` - Filter by customer
- `created_at_min`, `created_at_max` - Date range
- `fulfillment_status` - Filter by fulfillment

### Customers

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/admin/customers` | List customers |
| GET | `/admin/customers/:id` | Get customer details |
| POST | `/admin/customers` | Create customer |
| PUT | `/admin/customers/:id` | Update customer |
| DELETE | `/admin/customers/:id` | Delete customer |
| GET | `/admin/customers/:id/orders` | Get customer orders |
| GET | `/admin/customers/segments` | List customer segments |

### Inventory

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/admin/inventory` | List inventory items |
| GET | `/admin/inventory/:id` | Get inventory details |
| POST | `/admin/inventory/adjustments` | Create inventory adjustment |
| GET | `/admin/inventory/locations` | List inventory locations |
| POST | `/admin/inventory/locations` | Create inventory location |
| GET | `/admin/inventory/transactions` | Get inventory transaction history |
| POST | `/admin/inventory/transfers` | Transfer inventory between locations |

### Shipping

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/admin/shipping/methods` | List shipping methods |
| POST | `/admin/shipping/methods` | Create shipping method |
| PUT | `/admin/shipping/methods/:id` | Update shipping method |
| DELETE | `/admin/shipping/methods/:id` | Delete shipping method |
| GET | `/admin/shipping/zones` | List shipping zones |
| GET | `/admin/shipping/carriers` | List shipping carriers |

### Payments

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/admin/payments` | List payments |
| GET | `/admin/payments/:id` | Get payment details |
| POST | `/admin/payments/:id/capture` | Capture payment |
| POST | `/admin/payments/:id/refund` | Refund payment |
| GET | `/admin/payments/methods` | List payment methods |

### Promotions

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/admin/promotions` | List promotions |
| POST | `/admin/promotions` | Create promotion |
| PUT | `/admin/promotions/:id` | Update promotion |
| DELETE | `/admin/promotions/:id` | Delete promotion |
| POST | `/admin/discount-codes` | Generate discount codes |
| GET | `/admin/promotions/usage` | Get promotion usage stats |

### Shop Management

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/admin/shops/:id` | Get shop details |
| PUT | `/admin/shops/:id` | Update shop details |
| PUT | `/admin/shops/:id/settings` | Update shop settings |
| POST | `/admin/shops/:id/domains` | Add custom domain |
| GET | `/admin/shops/:id/analytics` | Get shop analytics |

### Users (Staff)

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/admin/users` | List staff users |
| POST | `/admin/users` | Create staff user |
| PUT | `/admin/users/:id` | Update staff user |
| DELETE | `/admin/users/:id` | Delete staff user |
| GET | `/admin/users/roles` | List available roles |
| POST | `/admin/users/invitations` | Invite new staff member |

---

## 2. Storefront API

**Base URL**: `https://api.example.com/api/v1`

**Authentication**: Optional (JWT for logged-in customers)

**Common Headers:**
```
Authorization: Bearer <token> (optional)
Content-Type: application/json
Accept-Language: en-US
```

### Products

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/products` | List products (public catalog) |
| GET | `/api/products/:id` | Get product details |
| GET | `/api/products/search` | Search products with full-text search |
| GET | `/api/products/:id/recommendations` | Get product recommendations |
| GET | `/api/products/featured` | Get featured products |
| GET | `/api/products/:id/reviews` | Get product reviews |

**Query Parameters:**
- `collection_id` - Filter by collection
- `tags` - Filter by tags
- `price_min`, `price_max` - Price range
- `sort` - Sort order (price, popularity, newest)
- `page`, `per_page` - Pagination

### Cart

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/cart` | Get current cart |
| POST | `/api/cart` | Add item to cart |
| PUT | `/api/cart/items/:id` | Update cart item |
| DELETE | `/api/cart/items/:id` | Remove item from cart |
| DELETE | `/api/cart` | Clear cart |
| POST | `/api/cart/discount-codes` | Apply discount code |

### Orders

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/orders` | Create order (checkout) |
| GET | `/api/orders/:id` | Get order status |
| GET | `/api/orders/:id/tracking` | Track shipment |
| GET | `/api/orders` | List customer's orders (authenticated) |

### Customers

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/customers/register` | Register new customer |
| POST | `/api/customers/login` | Customer login |
| GET | `/api/customers/me` | Get customer profile (authenticated) |
| PUT | `/api/customers/me` | Update customer profile (authenticated) |
| POST | `/api/customers/addresses` | Add address (authenticated) |
| PUT | `/api/customers/addresses/:id` | Update address (authenticated) |
| DELETE | `/api/customers/addresses/:id` | Delete address (authenticated) |

### Shipping

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/shipping/rates` | Calculate shipping rates |
| GET | `/api/shipping/track/:tracking_number` | Track shipment |

### Promotions

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/discount-codes/validate` | Validate discount code |
| GET | `/api/promotions` | Get active promotions |

### Search

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/search` | Unified search across products, collections, blogs |

---

## 3. Error Handling

**Error Response Format:**
```json
{
  "success": false,
  "errors": [
    {
      "field": "email",
      "message": "Invalid email format",
      "code": "VALIDATION_ERROR"
    }
  ],
  "meta": null
}
```

**HTTP Status Codes:**
- `200` - Success
- `201` - Created
- `400` - Bad Request
- `401` - Unauthorized
- `403` - Forbidden
- `404` - Not Found
- `422` - Validation Error
- `429` - Too Many Requests
- `500` - Internal Server Error

---

## 4. Pagination

All list endpoints support pagination:

```
GET /admin/products?page=1&per_page=20
```

**Response:**
```json
{
  "success": true,
  "data": [...],
  "meta": {
    "page": 1,
    "per_page": 20,
    "total": 150,
    "total_pages": 8
  }
}
```

---

## 5. Filtering & Sorting

**Syntax:**
```
GET /admin/products?status=active&sort=-created_at&tags=electronics,tech
```

- Multiple filters: comma-separated
- Sort: use `-` prefix for descending order
- Date ranges: `created_at_min=2024-01-01&created_at_max=2024-12-31`

---

## 6. Rate Limiting

- **Admin API**: 10,000 requests per hour
- **Storefront API**: 5,000 requests per hour

**Headers:**
```
X-RateLimit-Limit: 10000
X-RateLimit-Remaining: 9950
X-RateLimit-Reset: 1699123456
```

---

## 7. Webhooks

**Available Events:**
- `order.created` - New order placed
- `order.fulfilled` - Order shipped
- `order.cancelled` - Order cancelled
- `customer.created` - New customer registered
- `product.updated` - Product updated
- `inventory.low_stock` - Low inventory alert

**Webhook Payload:**
```json
{
  "id": "webhook-id",
  "event": "order.created",
  "tenant_id": "tenant-uuid",
  "data": {...},
  "timestamp": "2024-01-15T10:30:00Z"
}
```

---

## 8. SDK Examples

### JavaScript/TypeScript

```typescript
import { AdminClient } from '@platform/client';

const client = new AdminClient({
  apiKey: 'your-api-key',
  tenantId: 'your-tenant-id',
  baseURL: 'https://api.example.com/admin/v1'
});

// Get products
const products = await client.products.list({
  page: 1,
  per_page: 20,
  status: 'active'
});

// Create order
const order = await client.orders.create({
  customer_id: 'customer-uuid',
  items: [...],
  shipping_address: {...}
});
```

---

## 9. Development & Testing

**Sandbox Environment:**
```
https://sandbox-api.example.com/admin/v1
```

**Test Credentials:**
- Email: `test@example.com`
- Password: `test123456`

---

## 10. API Versioning

Current version: `v1`

**Versioning Strategy:**
- URL-based: `/admin/v1/`, `/admin/v2/`
- Header-based: `X-API-Version: 1.0`
- Deprecated versions supported for 12 months

---

## 11. Documentation

- **OpenAPI Spec**: `https://api.example.com/openapi.json`
- **Interactive Docs**: `https://docs.example.com`
- **Postman Collection**: [Download](https://example.com/postman-collection.json)
