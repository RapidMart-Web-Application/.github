# 🛒 RapidMart – Multi-Store Quick Commerce Platform

**RapidMart** is a full-stack, location-aware multi-store quick-commerce platform designed to deliver a seamless online shopping experience. It connects customers with nearby operational stores, provides real-time product availability, and supports distributed order fulfillment across multiple stores.

Built using **Angular, ASP.NET Core Web API, SQL Server, and Redis**, RapidMart incorporates location-based store discovery, store-specific inventory, online payments, delivery routing, real-time notifications, and role-based management.

---

## 🚀 Key Features

### 🛍️ Customer Experience
- User registration and JWT-based authentication.
- Browse products, categories, and subcategories.
- Product search, filtering, and sorting.
- Location-aware product discovery.
- Nearby store-based product availability.
- Shopping cart and Buy Now functionality.
- Checkout with Razorpay and Cash on Delivery.
- Order history and order tracking.
- Order cancellation and return requests.
- Refund status tracking.
- Real-time notifications.

### 🏬 Multi-Store Management
- Multiple operational stores within one platform.
- Location-based store discovery using Uber H3.
- Individual inventory management for each store.
- Total, reserved, and available stock tracking.
- Store-specific employee management.
- Store-level order fulfillment.
- SalesStaff assignment to store fulfillments.
- Store-level operational dashboards.

### 👑 SuperAdmin Management
- Centralized platform management.
- Create and manage stores.
- View individual store details.
- Centralized product catalog management.
- Category and subcategory management.
- Platform-level business overview.
- Store performance and reporting interfaces.

### 👨‍💼 Employee Management
- Role-based access control.
- Admin and Manager store-level operations.
- SalesStaff order fulfillment.
- Employee account creation and management.
- Role-specific dashboards.
- Order processing and status updates.
- Return and refund workflows.
- Inventory monitoring and stock alerts.

### 🔔 Real-Time Notifications
- SignalR-based real-time communication.
- New order notifications.
- Order status updates.
- Return request notifications.
- Inventory alerts.
- Role-related notifications.

---

## 🏗️ System Architecture

RapidMart follows a layered backend architecture with a separate Angular frontend.

```text
                    ┌──────────────────────┐
                    │    Angular Frontend  │
                    │                      │
                    │  Customer Application│
                    │  Employee Management │
                    │  SuperAdmin Portal   │
                    └──────────┬───────────┘
                               │
                         HTTP / JWT
                               │
                         SignalR
                               │
                    ┌──────────▼───────────┐
                    │  ASP.NET Core Web API│
                    │                      │
                    │  API Layer           │
                    │  Application Layer   │
                    │  Domain Layer        │
                    │  Infrastructure Layer│
                    └──────────┬───────────┘
                               │
             ┌─────────────────┼─────────────────┐
             │                 │                 │
      ┌──────▼──────┐   ┌──────▼──────┐   ┌──────▼──────┐
      │  SQL Server │   │    Redis    │   │  External   │
      │             │   │             │   │  Services   │
      │ Application │   │   Caching   │   │             │
      │    Data     │   │             │   │  Razorpay   │
      └─────────────┘   └─────────────┘   │  H3         │
                                          │  OSRM       │
                                          └─────────────┘
```

### Backend Architecture

The backend follows a layered architecture:

| Layer | Responsibility |
|---|---|
| RapidMart.API | HTTP endpoints, authentication, middleware, and SignalR hubs |
| RapidMart.Application | Business logic, services, DTOs, and interfaces |
| RapidMart.Domain | Domain entities and core business models |
| RapidMart.Infrastructure | Database access, repositories, Identity, and external integrations |

The backend uses Repository Pattern, Unit of Work, Dependency Injection, and Entity Framework Core.

---

## 🏬 Multi-Store Architecture

A key feature of RapidMart is its location-aware multi-store architecture.

Unlike a traditional single-store e-commerce application, RapidMart supports multiple stores, each maintaining its own inventory and operational data.

### 1. Location-Based Store Discovery

RapidMart uses the **Uber H3 geospatial indexing system** to identify nearby candidate stores.

```text
Customer Location
       │
       ▼
   H3 Indexing
       │
       ▼
 Nearby Store Discovery
       │
       ▼
 Store Prioritization
       │
       ▼
 Inventory Availability Check
       │
       ▼
 Product Availability
```

The system uses geographic indexing to narrow down nearby store candidates before checking their inventory.

### 2. Store-Specific Inventory

Each store maintains independent inventory records.

Inventory tracks:

- Total Quantity
- Reserved Quantity
- Available Quantity
- Availability Status

This allows RapidMart to manage stock independently across multiple locations.

### 3. Multi-Store Order Fulfillment

A single customer order can contain products fulfilled by different stores.

The backend groups order items by their assigned stores and creates store-specific fulfillment records.

```text
              Customer Order
                    │
                    ▼
             Item Grouping
                    │
             ┌──────┴──────┐
             │             │
             ▼             ▼
          Store A       Store B
             │             │
             ▼             ▼
        Fulfillment A  Fulfillment B
             │             │
             ▼             ▼
         SalesStaff A  SalesStaff B
             │             │
             └──────┬──────┘
                    │
                    ▼
             Customer Order
```

This architecture separates the overall customer order from individual store fulfillment operations.

---

## 💳 Payment Integration – Razorpay

RapidMart integrates Razorpay for online payments.

The payment flow includes:

1. Customer initiates checkout.
2. Backend creates a payment order through Razorpay.
3. Frontend opens the Razorpay checkout interface.
4. Customer completes payment.
5. Payment details are returned to the frontend.
6. Backend verifies the payment.
7. Razorpay webhooks provide server-to-server payment event notifications.

The integration keeps sensitive payment credentials on the backend.

Refund processing is also supported through the payment integration.

---

## 🗺️ Geospatial & Delivery Integration

### Uber H3

RapidMart uses H3 geospatial indexing for location-based store discovery.

Benefits:
- Efficient geographic grouping.
- Nearby store candidate identification.
- Reduced search space for store discovery.
- Scalable location-aware architecture.

### OpenStreetMap & OSRM

RapidMart uses OpenStreetMap data and OSRM (Open Source Routing Machine) for route and distance calculations.

These integrations support delivery-related distance and routing operations without relying on a paid Google Maps routing integration.

---

## ⚡ Redis Caching

Redis is integrated to support caching and improve application performance.

It helps reduce repeated database operations for suitable frequently accessed data.

---

## 🔐 Authentication & Security

RapidMart implements authentication and authorization using ASP.NET Core Identity and JWT.

Security features include:

- JWT-based authentication.
- Refresh token support.
- Role-based authorization.
- Password management.
- Protected API endpoints.
- Rate limiting.
- Webhook endpoint handling.
- Secure configuration using .NET User Secrets during development.

### Application Roles

| Role | Responsibility |
|---|---|
| SuperAdmin | Platform-level management |
| Admin | Store administration |
| Manager | Store operations and employee management |
| SalesStaff | Store-specific order fulfillment |
| Customer | Shopping and order management |

Authorization is enforced by the backend, ensuring users can access only the operations permitted by their roles.

---

## 🛠️ Technology Stack

### Frontend

| Technology | Purpose |
|---|---|
| Angular | Frontend framework |
| TypeScript | Programming language |
| Angular Signals | Reactive state management |
| Tailwind CSS | UI styling |
| Angular Router | Application navigation |
| HttpClient | Backend API communication |
| SignalR Client | Real-time notifications |

### Backend

| Technology | Purpose |
|---|---|
| ASP.NET Core Web API | Backend framework |
| C# | Programming language |
| Entity Framework Core | ORM |
| ASP.NET Core Identity | Authentication and user management |
| JWT | Token-based authentication |
| Repository Pattern | Data access abstraction |
| Unit of Work | Transaction coordination |
| SignalR | Real-time communication |

### Database & Infrastructure

| Technology | Purpose |
|---|---|
| Microsoft SQL Server | Relational database |
| Redis | Caching |
| Razorpay | Payment gateway |
| Uber H3 | Geospatial indexing |
| OpenStreetMap | Geographic data |
| OSRM | Route and distance calculation |

### Development Tools

- Visual Studio / Visual Studio Code
- SQL Server Management Studio
- Postman / Swagger
- Git and GitHub
- ngrok for local webhook testing

---

## 📁 Repository Structure

RapidMart is maintained as separate frontend and backend repositories.

### Backend

```text
RapidMart/
├── RapidMart.API/
├── RapidMart.Application/
├── RapidMart.Domain/
├── RapidMart.Infrastructure/
└── RapidMart.slnx
```

### Frontend

```text
RapidMart-Frontend/
└── src/
    ├── app/
    │   ├── admin/
    │   ├── auth/
    │   ├── cart/
    │   ├── checkout/
    │   ├── customer/
    │   ├── employee/
    │   ├── manager/
    │   ├── orders/
    │   ├── products/
    │   ├── services/
    │   ├── shared/
    │   └── superadmin/
    ├── assets/
    └── environments/
```

---

## ⚙️ Running the Project Locally

### Prerequisites

Install the following:

- .NET SDK 10
- Node.js and npm
- Angular CLI
- Microsoft SQL Server
- Redis
- Git

### 1. Clone the Repositories

**Backend**

```bash
git clone <backend-repository-url>
```

**Frontend**

```bash
git clone <frontend-repository-url>
```

### 2. Configure the Backend

Navigate to the backend project and configure:

- SQL Server connection string.
- JWT configuration.
- Razorpay credentials.
- Redis connection string.
- Other required application settings.

Use .NET User Secrets for sensitive development configuration.

### 3. Apply Database Migrations

From the backend solution directory, run:

```bash
dotnet ef database update \
  --project RapidMart.Infrastructure \
  --startup-project RapidMart
```

Ensure the EF Core tools are installed and the project paths match your local solution structure.

### 4. Run the Backend

```bash
dotnet restore
dotnet build
dotnet run --project RapidMart
```

The local API is configured to run at:

```text
http://localhost:5051
```

Swagger can be used to explore and test the API endpoints.

### 5. Run the Frontend

Navigate to the Angular project directory:

```bash
npm install
ng serve
```

The frontend is normally available at:

```text
http://localhost:4200
```

Ensure the frontend environment configuration points to the running backend API.

---

## 📈 Engineering Highlights

RapidMart demonstrates practical implementation of several full-stack engineering concepts:

- Full-stack development using Angular and ASP.NET Core.
- Clean separation of frontend and backend responsibilities.
- Layered backend architecture.
- Repository and Unit of Work patterns.
- Entity Framework Core and relational database design.
- JWT authentication and refresh token management.
- Role-based authorization.
- Multi-store inventory architecture.
- Geospatial indexing using H3.
- Multi-store order fulfillment.
- Third-party payment gateway integration.
- Webhook-based payment event handling.
- Real-time communication using SignalR.
- Redis caching.
- Route and distance calculation using OSRM.
- API rate limiting.
- RESTful API development.

---

## 📌 Project Status

RapidMart's core full-stack multi-store functionality has been implemented.

The project includes customer shopping workflows, store management, SuperAdmin functionality, location-aware product discovery, multi-store order fulfillment, payment integration, and real-time notifications.

Deployment and further infrastructure improvements can be carried out as the next phase.

---

## 👨‍💻 About the Project

RapidMart is a full-stack portfolio project developed to explore and implement real-world e-commerce and quick-commerce architecture.

The project focuses on solving challenges associated with multi-store operations, distributed inventory, location-aware product discovery, and order fulfillment while maintaining a clear separation between frontend presentation and backend business logic.

**Built with Angular, ASP.NET Core, SQL Server, and Redis.**
