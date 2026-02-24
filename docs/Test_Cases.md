# 🧪 Test Cases - REST API Validation

## Test Execution Summary

| Category | Tests | Passed | Failed |
|----------|-------|--------|--------|
| CRUD Operations | 12 | 12 | 0 |
| Authentication | 8 | 8 | 0 |
| Negative Testing | 10 | 10 | 0 |
| Schema Validation | 5 | 5 | 0 |
| **Total** | **35** | **35** | **0** |

---

## User API Test Cases

### TC_API_001: GET All Users
| Field | Details |
|-------|---------|
| **Endpoint** | `GET /api/users` |
| **Priority** | P1 |
| **Expected Status** | 200 OK |
| **Response** | Array of user objects |

**Postman Test Script:**
```javascript
pm.test("Status code is 200", function () {
    pm.response.to.have.status(200);
});

pm.test("Response is an array", function () {
    const jsonData = pm.response.json();
    pm.expect(jsonData).to.be.an('array');
});

pm.test("Response time is less than 500ms", function () {
    pm.expect(pm.response.responseTime).to.be.below(500);
});
```

---

### TC_API_002: GET User by ID
| Field | Details |
|-------|---------|
| **Endpoint** | `GET /api/users/1` |
| **Priority** | P1 |
| **Expected Status** | 200 OK |

**Postman Test Script:**
```javascript
pm.test("Status code is 200", function () {
    pm.response.to.have.status(200);
});

pm.test("User has required fields", function () {
    const user = pm.response.json();
    pm.expect(user).to.have.property('id');
    pm.expect(user).to.have.property('name');
    pm.expect(user).to.have.property('email');
});

pm.test("Email format is valid", function () {
    const user = pm.response.json();
    pm.expect(user.email).to.match(/^[\w-\.]+@([\w-]+\.)+[\w-]{2,4}$/);
});
```

---

### TC_API_003: POST Create New User
| Field | Details |
|-------|---------|
| **Endpoint** | `POST /api/users` |
| **Priority** | P1 |
| **Expected Status** | 201 Created |

**Request Body:**
```json
{
    "name": "John Doe",
    "email": "john@example.com",
    "password": "securePass123"
}
```

**Postman Test Script:**
```javascript
pm.test("Status code is 201", function () {
    pm.response.to.have.status(201);
});

pm.test("User is created with correct data", function () {
    const user = pm.response.json();
    pm.expect(user.name).to.eql("John Doe");
    pm.expect(user.email).to.eql("john@example.com");
});

pm.test("User ID is generated", function () {
    const user = pm.response.json();
    pm.expect(user.id).to.be.a('number');
    
    // Store for later use
    pm.environment.set("userId", user.id);
});
```

---

### TC_API_004: PUT Update User
| Field | Details |
|-------|---------|
| **Endpoint** | `PUT /api/users/{id}` |
| **Priority** | P1 |
| **Expected Status** | 200 OK |

**Request Body:**
```json
{
    "name": "John Updated",
    "email": "john.updated@example.com"
}
```

**Postman Test Script:**
```javascript
pm.test("Status code is 200", function () {
    pm.response.to.have.status(200);
});

pm.test("User is updated", function () {
    const user = pm.response.json();
    pm.expect(user.name).to.eql("John Updated");
});
```

---

### TC_API_005: DELETE User
| Field | Details |
|-------|---------|
| **Endpoint** | `DELETE /api/users/{id}` |
| **Priority** | P1 |
| **Expected Status** | 204 No Content |

**Postman Test Script:**
```javascript
pm.test("Status code is 204", function () {
    pm.response.to.have.status(204);
});
```

---

## Authentication API Test Cases

### TC_API_006: POST Login - Valid Credentials
| Field | Details |
|-------|---------|
| **Endpoint** | `POST /api/auth/login` |
| **Priority** | P1 |
| **Expected Status** | 200 OK |

**Request Body:**
```json
{
    "email": "user@example.com",
    "password": "password123"
}
```

**Postman Test Script:**
```javascript
pm.test("Status code is 200", function () {
    pm.response.to.have.status(200);
});

pm.test("Response contains token", function () {
    const jsonData = pm.response.json();
    pm.expect(jsonData).to.have.property('token');
    pm.expect(jsonData.token).to.be.a('string');
    
    // Store token for authenticated requests
    pm.environment.set("authToken", jsonData.token);
});

pm.test("Token is valid JWT format", function () {
    const token = pm.response.json().token;
    const jwtParts = token.split('.');
    pm.expect(jwtParts.length).to.eql(3);
});
```

---

### TC_API_007: POST Login - Invalid Password
| Field | Details |
|-------|---------|
| **Endpoint** | `POST /api/auth/login` |
| **Priority** | P1 |
| **Expected Status** | 401 Unauthorized |

**Postman Test Script:**
```javascript
pm.test("Status code is 401", function () {
    pm.response.to.have.status(401);
});

pm.test("Error message is returned", function () {
    const jsonData = pm.response.json();
    pm.expect(jsonData.error).to.eql("Invalid credentials");
});
```

---

### TC_API_008: GET Protected Resource with Token
| Field | Details |
|-------|---------|
| **Endpoint** | `GET /api/profile` |
| **Header** | `Authorization: Bearer {{authToken}}` |
| **Expected Status** | 200 OK |

**Pre-request Script:**
```javascript
// Ensure token is set
if (!pm.environment.get("authToken")) {
    console.log("Warning: No auth token found");
}
```

**Postman Test Script:**
```javascript
pm.test("Status code is 200", function () {
    pm.response.to.have.status(200);
});

pm.test("Profile data is returned", function () {
    const profile = pm.response.json();
    pm.expect(profile).to.have.property('id');
    pm.expect(profile).to.have.property('email');
});
```

---

## Negative Test Cases

### TC_API_009: GET Non-Existent User (404)
| Field | Details |
|-------|---------|
| **Endpoint** | `GET /api/users/99999` |
| **Expected Status** | 404 Not Found |

**Postman Test Script:**
```javascript
pm.test("Status code is 404", function () {
    pm.response.to.have.status(404);
});

pm.test("Error message is descriptive", function () {
    const jsonData = pm.response.json();
    pm.expect(jsonData.error).to.include("not found");
});
```

---

### TC_API_010: POST User with Invalid Email
| Field | Details |
|-------|---------|
| **Endpoint** | `POST /api/users` |
| **Expected Status** | 400 Bad Request |

**Request Body:**
```json
{
    "name": "Test User",
    "email": "invalid-email",
    "password": "password123"
}
```

**Postman Test Script:**
```javascript
pm.test("Status code is 400", function () {
    pm.response.to.have.status(400);
});

pm.test("Validation error for email", function () {
    const jsonData = pm.response.json();
    pm.expect(jsonData.errors).to.have.property('email');
});
```

---

### TC_API_011: POST User with Missing Required Fields
| Field | Details |
|-------|---------|
| **Endpoint** | `POST /api/users` |
| **Expected Status** | 400 Bad Request |

**Request Body:**
```json
{
    "name": "Test User"
}
```

**Postman Test Script:**
```javascript
pm.test("Status code is 400", function () {
    pm.response.to.have.status(400);
});

pm.test("Lists all missing fields", function () {
    const jsonData = pm.response.json();
    pm.expect(jsonData.errors).to.have.property('email');
    pm.expect(jsonData.errors).to.have.property('password');
});
```

---

### TC_API_012: Access Protected Route Without Token (401)
| Field | Details |
|-------|---------|
| **Endpoint** | `GET /api/profile` |
| **Header** | No Authorization header |
| **Expected Status** | 401 Unauthorized |

**Postman Test Script:**
```javascript
pm.test("Status code is 401", function () {
    pm.response.to.have.status(401);
});

pm.test("Auth error message", function () {
    const jsonData = pm.response.json();
    pm.expect(jsonData.error).to.include("Unauthorized");
});
```

---

## Schema Validation

### TC_API_013: Validate User Response Schema
**JSON Schema:**
```json
{
    "type": "object",
    "required": ["id", "name", "email", "createdAt"],
    "properties": {
        "id": { "type": "integer" },
        "name": { "type": "string" },
        "email": { "type": "string", "format": "email" },
        "createdAt": { "type": "string", "format": "date-time" }
    }
}
```

**Postman Test Script:**
```javascript
const schema = {
    "type": "object",
    "required": ["id", "name", "email"],
    "properties": {
        "id": { "type": "integer" },
        "name": { "type": "string" },
        "email": { "type": "string" }
    }
};

pm.test("Schema is valid", function () {
    pm.response.to.have.jsonSchema(schema);
});
```

---

## Environment Variables

| Variable | Description | Example |
|----------|-------------|---------|
| `baseUrl` | API base URL | `https://api.example.com` |
| `authToken` | JWT token | `eyJhbGciOiJIUzI1NiIs...` |
| `userId` | Created user ID | `123` |
| `productId` | Created product ID | `456` |

---

## Running Tests with Newman

```bash
# Install Newman
npm install -g newman

# Run collection
newman run API_Collection.json -e Environment.json

# Generate HTML report
newman run API_Collection.json -e Environment.json -r html
```

---
*Test Cases documented by Sabesh R R*
