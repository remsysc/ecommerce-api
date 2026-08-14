# E-Commerce API

A RESTful e-commerce back-end built with Spring Boot 3 and Java 21. Handles product catalog management, shopping cart operations, order processing, and user authentication with role-based access control.

## Tech Stack

- **Framework:** Spring Boot 3.5, Spring Security, Spring Data JPA
- **Language:** Java 21
- **Database:** PostgreSQL
- **Auth:** JWT (jjwt) with role-based access (Admin / User / Viewer)
- **Mapping:** MapStruct for DTO ↔ Entity conversion
- **Validation:** Jakarta Bean Validation
- **Build:** Maven

## Features

### Authentication & Authorization
- JWT-based stateless authentication
- Role-based access control with custom annotations (`@IsAdmin`, `@IsUser`, `@IsViewer`)
- Secure password hashing with Spring Security

### Product Management
- Full CRUD for products with brand, pricing, inventory tracking, and category association
- Product image upload and management (one-to-many)
- Category management with search functionality
- Paginated product and category search with filtering

### Shopping Cart
- Per-user cart with add/update/remove item operations
- Inventory validation on item addition

### Order Processing
- Cart-to-order conversion
- Order status lifecycle: `PENDING → PROCESSING → SHIPPED → DELIVERED / CANCELLED`
- Order history per user

### User Management
- User registration and profile updates
- Email uniqueness enforcement

## Project Structure

```
src/main/java/com/sysc/workshop/
├── core/               ← Shared: security, auth, exceptions, response wrappers
│   ├── auth/             JWT login endpoint
│   ├── security/         SecurityConfig, JWT filter, UserDetails
│   ├── exception/        Global exception handler
│   └── role/             Role entity and repository
├── product/            ← Product domain: catalog, categories, images
│   ├── controller/
│   ├── model/
│   ├── repository/
│   ├── service/
│   ├── dto/
│   └── mapper/
├── cart/               ← Shopping cart domain
│   ├── controller/
│   ├── model/
│   ├── repository/
│   ├── service/
│   └── mapper/
├── order/              ← Order domain: checkout, order history
│   ├── controller/
│   ├── model/
│   ├── repository/
│   ├── service/
│   └── mapper/
└── user/               ← User domain: registration, profile
    ├── controller/
    ├── model/
    ├── repository/
    └── service/
```

## API Endpoints

### Auth
| Method | Endpoint       | Description       |
|--------|----------------|-------------------|
| POST   | `/api/v1/auth/login` | Login, returns JWT |

### Products
| Method | Endpoint                | Auth   | Description            |
|--------|-------------------------|--------|------------------------|
| GET    | `/api/v1/products`      | —      | Search/list products   |
| GET    | `/api/v1/products/{id}` | —      | Get product by ID      |
| POST   | `/api/v1/products`      | Admin  | Create product         |
| PUT    | `/api/v1/products/{id}` | Admin  | Update product         |
| DELETE | `/api/v1/products/{id}` | Admin  | Delete product         |

### Categories
| Method | Endpoint                  | Auth   | Description            |
|--------|---------------------------|--------|------------------------|
| GET    | `/api/v1/categories`      | —      | Search/list categories |
| POST   | `/api/v1/categories`      | Admin  | Create category        |
| PUT    | `/api/v1/categories/{id}` | Admin  | Update category        |
| DELETE | `/api/v1/categories/{id}` | Admin  | Delete category        |

### Cart
| Method | Endpoint                    | Auth | Description         |
|--------|-----------------------------|------|---------------------|
| GET    | `/api/v1/carts`             | ✓    | Get user's cart     |
| POST   | `/api/v1/carts/items`       | ✓    | Add item to cart    |
| PUT    | `/api/v1/carts/items/{id}`  | ✓    | Update cart item    |
| DELETE | `/api/v1/carts/items/{id}`  | ✓    | Remove cart item    |
| DELETE | `/api/v1/carts`             | ✓    | Clear cart          |

### Orders
| Method | Endpoint              | Auth | Description          |
|--------|-----------------------|------|----------------------|
| POST   | `/api/v1/orders`      | ✓    | Place order (checkout) |
| GET    | `/api/v1/orders`      | ✓    | Get user's orders    |
| GET    | `/api/v1/orders/{id}` | ✓    | Get order details    |

### Users
| Method | Endpoint             | Auth   | Description         |
|--------|----------------------|--------|---------------------|
| POST   | `/api/v1/users`      | —      | Register            |
| GET    | `/api/v1/users/{id}` | ✓      | Get user profile    |
| PUT    | `/api/v1/users/{id}` | ✓      | Update profile      |

## Getting Started

### Prerequisites
- Java 21+
- Maven
- PostgreSQL

### Run

```bash
# Clone the repo
git clone https://github.com/remsysc/ecommerce-api.git
cd ecommerce-api

# Configure database in application.properties
# Then run:
./mvnw spring-boot:run
```

## Status

In active development — core e-commerce flow (browse → cart → order) is fully functional.
