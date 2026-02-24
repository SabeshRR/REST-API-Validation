# 📚 API Documentation

## Base URL
```
https://api.example.com/v1
```

## Authentication
All protected endpoints require Bearer token authentication:
```
Authorization: Bearer <token>
```

---

## User Endpoints

### GET /api/users
Get list of all users.

**Request:**
```http
GET /api/users HTTP/1.1
Host: api.example.com
```

**Response (200 OK):**
```json
[
    {
        "id": 1,
        "name": "John Doe",
        "email": "john@example.com",
        "createdAt": "2026-01-15T10:30:00Z"
    },
    {
        "id": 2,
        "name": "Jane Smith",
        "email": "jane@example.com",
        "createdAt": "2026-01-16T14:20:00Z"
    }
]
```

---

### GET /api/users/{id}
Get user by ID.

**Request:**
```http
GET /api/users/1 HTTP/1.1
Host: api.example.com
```

**Response (200 OK):**
```json
{
    "id": 1,
    "name": "John Doe",
    "email": "john@example.com",
    "phone": "+91-9876543210",
    "address": {
        "city": "Coimbatore",
        "state": "Tamil Nadu",
        "country": "India"
    },
    "createdAt": "2026-01-15T10:30:00Z"
}
```

**Response (404 Not Found):**
```json
{
    "error": "User not found",
    "statusCode": 404
}
```

---

### POST /api/users
Create a new user.

**Request:**
```http
POST /api/users HTTP/1.1
Host: api.example.com
Content-Type: application/json

{
    "name": "New User",
    "email": "newuser@example.com",
    "password": "securePass123",
    "phone": "+91-9876543210"
}
```

**Response (201 Created):**
```json
{
    "id": 3,
    "name": "New User",
    "email": "newuser@example.com",
    "createdAt": "2026-02-03T10:00:00Z",
    "message": "User created successfully"
}
```

**Response (400 Bad Request):**
```json
{
    "errors": {
        "email": "Email already exists",
        "password": "Password must be at least 8 characters"
    }
}
```

---

### PUT /api/users/{id}
Update user details.

**Request:**
```http
PUT /api/users/1 HTTP/1.1
Host: api.example.com
Content-Type: application/json
Authorization: Bearer {{token}}

{
    "name": "John Updated",
    "phone": "+91-9999999999"
}
```

**Response (200 OK):**
```json
{
    "id": 1,
    "name": "John Updated",
    "email": "john@example.com",
    "phone": "+91-9999999999",
    "updatedAt": "2026-02-03T10:30:00Z"
}
```

---

### DELETE /api/users/{id}
Delete a user.

**Request:**
```http
DELETE /api/users/1 HTTP/1.1
Host: api.example.com
Authorization: Bearer {{token}}
```

**Response (204 No Content):**
```
(empty body)
```

---

## Authentication Endpoints

### POST /api/auth/login
User login.

**Request:**
```http
POST /api/auth/login HTTP/1.1
Host: api.example.com
Content-Type: application/json

{
    "email": "user@example.com",
    "password": "password123"
}
```

**Response (200 OK):**
```json
{
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "expiresIn": 3600,
    "user": {
        "id": 1,
        "name": "John Doe",
        "email": "user@example.com"
    }
}
```

**Response (401 Unauthorized):**
```json
{
    "error": "Invalid credentials"
}
```

---

### POST /api/auth/register
User registration.

**Request:**
```http
POST /api/auth/register HTTP/1.1
Host: api.example.com
Content-Type: application/json

{
    "name": "New User",
    "email": "newuser@example.com",
    "password": "securePass123"
}
```

**Response (201 Created):**
```json
{
    "message": "User registered successfully",
    "userId": 5
}
```

---

## Product Endpoints

### GET /api/products
Get all products with optional filters.

**Request:**
```http
GET /api/products?category=electronics&limit=10 HTTP/1.1
Host: api.example.com
```

**Response (200 OK):**
```json
{
    "data": [
        {
            "id": 1,
            "name": "Laptop",
            "price": 75000,
            "category": "electronics",
            "inStock": true
        }
    ],
    "total": 50,
    "page": 1,
    "limit": 10
}
```

---

### POST /api/products
Create new product.

**Request:**
```http
POST /api/products HTTP/1.1
Host: api.example.com
Content-Type: application/json
Authorization: Bearer {{token}}

{
    "name": "New Product",
    "price": 999.99,
    "category": "electronics",
    "description": "Product description",
    "stock": 100
}
```

**Response (201 Created):**
```json
{
    "id": 10,
    "name": "New Product",
    "price": 999.99,
    "createdAt": "2026-02-03T10:00:00Z"
}
```

---

## Order Endpoints

### POST /api/orders
Create new order.

**Request:**
```http
POST /api/orders HTTP/1.1
Host: api.example.com
Content-Type: application/json
Authorization: Bearer {{token}}

{
    "items": [
        { "productId": 1, "quantity": 2 },
        { "productId": 3, "quantity": 1 }
    ],
    "shippingAddress": {
        "street": "123 Main St",
        "city": "Coimbatore",
        "state": "Tamil Nadu",
        "pincode": "641001"
    }
}
```

**Response (201 Created):**
```json
{
    "orderId": "ORD-2026-001",
    "status": "pending",
    "total": 2500.00,
    "estimatedDelivery": "2026-02-10"
}
```

---

## Status Codes Reference

| Code | Description |
|------|-------------|
| 200 | OK - Success |
| 201 | Created - Resource created |
| 204 | No Content - Deleted |
| 400 | Bad Request - Validation error |
| 401 | Unauthorized - Auth required |
| 403 | Forbidden - No permission |
| 404 | Not Found - Resource missing |
| 500 | Server Error |

---
*API Documentation by Sabesh R R*
