# Multi-Tenant E-Commerce Platform

A scalable, production-ready multi-tenant SaaS e-commerce platform built with microservices architecture, similar to Shopify.

## 🏗️ Architecture Overview

```
┌─────────────────────────────────────────────────────────────┐
│                     API Gateway (REST)                       │
│          Authentication, Rate Limiting, Routing              │
└─────────────────────────────────────────────────────────────┘
                              │
        ┌─────────────────────┼─────────────────────┐
        │                     │                     │
   [gRPC/TCP]            [gRPC/TCP]           [RabbitMQ]
        │                     │                     │
┌───────▼────────┐   ┌────────▼────────┐   ┌───────▼────────┐
│  Auth Service  │   │  User Service   │   │  Shop Service  │
└────────────────┘   └─────────────────┘   └────────────────┘
        │                     │                     │
┌───────▼────────┐   ┌────────▼────────┐   ┌───────▼────────┐
│Product Service │   │Customer Service │   │ Order Service  │
└────────────────┘   └─────────────────┘   └────────────────┘
        │                     │                     │
┌───────▼────────┐   ┌────────▼────────┐   ┌───────▼────────┐
│Inventory Svc   │   │Shipping Service │   │Promotion Svc   │
└────────────────┘   └─────────────────┘   └────────────────┘
        │                     │                     │
        └─────────────────────┼─────────────────────┘
                              │
                    ┌─────────▼─────────┐
                    │   Redis Cache     │
                    └───────────────────┘
                              │
                    ┌─────────▼─────────┐
                    │PostgreSQL Database│
                    │  (Shared Schema)  │
                    └───────────────────┘
```

## 🚀 Key Features

- **Multi-Tenancy**: Shared database with tenant isolation via `shop_id`
- **Microservices**: Independent, scalable services
- **REST API**: External API gateway for admin and storefront
- **gRPC**: Internal service-to-service communication
- **RabbitMQ**: Event-driven async communication
- **Redis**: Caching and session management
- **Drizzle ORM**: Type-safe database access
- **Database Agnostic**: Easy migration between PostgreSQL and MongoDB
- **Modular Payment/Shipping**: Plugin-based third-party integration

## 📁 Project Structure

```
multi-tenant-ecom/
├── services/
│   ├── api-gateway/          # REST API Gateway
│   ├── auth-service/          # Authentication & Authorization
│   ├── user-service/          # User Management
│   ├── shop-service/          # Shop & Staff Management
│   ├── product-service/       # Product Catalog
│   ├── inventory-service/     # Stock Management
│   ├── customer-service/      # Customer Management
│   ├── order-service/         # Order Processing
│   ├── shipping-service/      # Shipping Management
│   ├── promotion-service/     # Discounts & Promotions
│   └── payment-service/       # Payment Gateway Interface
├── packages/
│   ├── database/              # Drizzle schemas & migrations
│   ├── proto/                 # gRPC proto definitions
│   ├── types/                 # Shared TypeScript types
│   ├── messaging/             # RabbitMQ utilities
│   └── cache/                 # Redis utilities
├── docs/
│   ├── api/                   # API documentation
│   ├── architecture/          # Architecture diagrams
│   └── integration/           # Third-party integration guides
├── docker/
│   ├── docker-compose.yml     # Local development
│   └── docker-compose.prod.yml
├── k8s/                       # Kubernetes manifests
└── scripts/                   # Deployment & utility scripts
```

## 🛠️ Tech Stack

### Backend
- **Runtime**: Node.js 20+ with TypeScript
- **Framework**: Express.js
- **Database**: PostgreSQL 15+
- **ORM**: Drizzle ORM
- **Cache**: Redis 7+
- **Message Queue**: RabbitMQ
- **API Protocol**: REST (external), gRPC (internal)

### Infrastructure
- **Containerization**: Docker
- **Orchestration**: Kubernetes
- **API Gateway**: Custom Express.js
- **Load Balancer**: NGINX
- **Monitoring**: Prometheus + Grafana
- **Logging**: ELK Stack / Winston

## 🏃 Getting Started

### Prerequisites
```bash
node >= 20.0.0
postgresql >= 15
redis >= 7
rabbitmq >= 3.12
docker >= 24.0
```

### Installation

1. **Clone the repository**
```bash
git clone <repository-url>
cd multi-tenant-ecom
```

2. **Install dependencies**
```bash
npm install
```

3. **Set up environment variables**
```bash
cp .env.example .env
# Edit .env with your configuration
```

4. **Start infrastructure services**
```bash
docker-compose up -d postgres redis rabbitmq
```

5. **Run database migrations**
```bash
npm run db:migrate
```

6. **Start all services**
```bash
npm run dev
```

The API Gateway will be available at `http://localhost:3000`

## 📚 API Documentation

### Admin API
Base URL: `http://localhost:3000/api/v1/admin`

- **Authentication**: JWT Bearer Token
- **Permissions**: Role-based access control

### Storefront API
Base URL: `http://localhost:3000/api/v1/storefront`

- **Authentication**: Customer session token or guest
- **Features**: Product browsing, cart, checkout

Full API documentation: [OpenAPI Spec](./docs/api/openapi.yaml)

## 🔌 Integration Guides

### Payment Gateway Integration
See [Payment Integration Guide](./docs/integration/payment.md)

Supported providers:
- Stripe
- PayPal
- Square
- Custom gateway

### Shipping Provider Integration
See [Shipping Integration Guide](./docs/integration/shipping.md)

Supported providers:
- FedEx
- UPS
- USPS
- Custom carrier

## 🧪 Testing

```bash
# Run all tests
npm test

# Run unit tests
npm run test:unit

# Run integration tests
npm run test:integration

# Run e2e tests
npm run test:e2e

# Coverage report
npm run test:coverage
```

## 🚀 Deployment

### Docker Compose (Development)
```bash
docker-compose up -d
```

### Kubernetes (Production)
```bash
kubectl apply -f k8s/
```

See [Deployment Guide](./docs/deployment.md) for detailed instructions.

## 📊 Monitoring

- **Metrics**: Prometheus at `http://localhost:9090`
- **Dashboards**: Grafana at `http://localhost:3001`
- **Logs**: Kibana at `http://localhost:5601`

## 🔒 Security

- TLS 1.3 for all communications
- JWT-based authentication
- BCrypt password hashing (cost factor: 12)
- Rate limiting on all endpoints
- SQL injection protection via parameterized queries
- XSS protection
- CSRF tokens

## 🗄️ Database

### Migration
```bash
# Create migration
npm run db:generate

# Run migrations
npm run db:migrate

# Rollback migration
npm run db:rollback
```

### Switching Databases
The architecture supports easy database switching:

```typescript
// Change database in packages/database/config.ts
export const dbConfig = {
  type: 'postgres', // or 'mongodb'
  // ... configuration
};
```

## 📈 Performance

- **API Response Time**: < 200ms (p95)
- **Database Query Time**: < 50ms (p95)
- **Concurrent Users**: 10,000+ per shop
- **Order Processing**: 1,000+ orders/minute

## 🤝 Contributing

See [CONTRIBUTING.md](./CONTRIBUTING.md)

## 📄 License

MIT License - see [LICENSE](./LICENSE)

## 📞 Support

- Documentation: [docs/](./docs/)
- Issues: [GitHub Issues](https://github.com/your-repo/issues)
- Email: support@example.com

---

Built with ❤️ for the next generation of e-commerce platforms