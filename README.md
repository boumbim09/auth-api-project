# Auth API Project

ລະບົບ Authentication API ທີ່ສ້າງດ້ວຍ Node.js ແລະ Express ສໍາລັບໂຄງການປະจໍາວັນ (Personal Project)

โปรเจ็กต์นี้เป็นระบบยืนยันตัวตนขั้นพื้นฐาน โดยใช้ JWT Token สำหรับการจัดการ Authentication และ Authorization สำหรับแอปพลิเคชัน Backend

## Tech Stack

- **Runtime:** Node.js (v18+)
- **Framework:** Express.js (v5.2.1)
- **Database:** MySQL (mysql2)
- **Authentication:** JSON Web Token (JWT)
- **Password Hashing:** bcryptjs (v3.0.3)
- **Environment Management:** dotenv
- **Dev Tool:** nodemon
- **CORS:** Enabled for cross-origin requests

## Project Structure

```
auth-api-project/
├── src/
│   ├── config/
│   │   └── db.js                 # Database connection configuration
│   ├── controllers/
│   │   └── authController.js     # Authentication logic (register, login, profile)
│   ├── middleware/
│   │   └── authMiddleware.js     # JWT verification middleware
│   ├── routes/
│   │   └── authRoutes.js         # API route definitions
│   └── server.js                 # Main server entry point
├── .env                          # Environment variables (not in repo)
├── .gitignore                    # Git ignore file
└── package.json                  # Dependencies and scripts
```

## Installation

### Prerequisites
- Node.js v18 or higher
- MySQL Server running locally
- npm or yarn

### Steps

```bash
# Clone repository
git clone https://github.com/boumbim09/auth-api-project.git

# Navigate to project directory
cd auth-api-project

# Install dependencies
npm install
```

## Setup

### 1. Create Environment Configuration

Create a `.env` file in the root directory:

```env
# Database Configuration
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=your_database_password
DB_NAME=auth_project
DB_PORT=3306

# JWT Configuration
JWT_SECRET=your_very_secret_key_change_this_in_production
JWT_EXPIRY=1d

# Server Configuration
PORT=3000
NODE_ENV=development
```

### 2. Create MySQL Database and Table

Connect to MySQL and run:

```sql
CREATE DATABASE auth_project;

USE auth_project;

CREATE TABLE users (
  id INT AUTO_INCREMENT PRIMARY KEY,
  username VARCHAR(100) NOT NULL UNIQUE,
  email VARCHAR(255) NOT NULL UNIQUE,
  password VARCHAR(255) NOT NULL,
  role ENUM('user', 'admin') DEFAULT 'user',
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);
```

## Running the App

```bash
# Development mode (with auto-reload)
npm run dev

# Production mode
node src/server.js
```

Server will run at `http://localhost:3000`

## API Endpoints

### Overview Table

| Method | Endpoint | Description | Auth Required | Status Codes |
|--------|----------|-------------|---------------|--------------|
| POST | /api/auth/register | Register new user | No | 201, 400, 409, 500 |
| POST | /api/auth/login | User login | No | 200, 400, 401, 500 |
| GET | /api/auth/profile | Get user profile | Yes (Bearer Token) | 200, 401, 403, 500 |

## API Usage & Examples

### 1. Register User

**Request:**

```http
POST /api/auth/register
Content-Type: application/json

{
  "username": "john_doe",
  "email": "john@example.com",
  "password": "SecurePassword123"
}
```

**Input Validation Requirements:**
- `username`: 3-50 characters, alphanumeric and underscore only, must be unique
- `email`: Valid email format, must be unique
- `password`: Minimum 8 characters, should contain uppercase, lowercase, and numbers

**Success Response (201 Created):**

```json
{
  "message": "User registered successfully",
  "user": {
    "id": 1,
    "username": "john_doe",
    "email": "john@example.com",
    "role": "user",
    "created_at": "2026-06-02T10:30:00Z"
  }
}
```

**Error Responses:**

```json
// 400 Bad Request - Missing fields
{
  "message": "Validation error",
  "errors": {
    "username": "Username is required",
    "email": "Invalid email format",
    "password": "Password must be at least 8 characters"
  }
}

// 409 Conflict - User already exists
{
  "message": "User already exists",
  "field": "email"
}

// 500 Internal Server Error
{
  "message": "Registration failed, please try again later"
}
```

---

### 2. Login User

**Request:**

```http
POST /api/auth/login
Content-Type: application/json

{
  "email": "john@example.com",
  "password": "SecurePassword123"
}
```

**Input Validation Requirements:**
- `email`: Valid email format
- `password`: Not empty

**Success Response (200 OK):**

```json
{
  "message": "Login successful",
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "user": {
    "id": 1,
    "username": "john_doe",
    "email": "john@example.com",
    "role": "user"
  }
}
```

**Error Responses:**

```json
// 400 Bad Request - Missing fields
{
  "message": "Email and password are required"
}

// 401 Unauthorized - Invalid credentials
{
  "message": "Invalid email or password"
}

// 500 Internal Server Error
{
  "message": "Login failed, please try again later"
}
```

---

### 3. Get User Profile (Protected)

**Request:**

```http
GET /api/auth/profile
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
```

**Success Response (200 OK):**

```json
{
  "message": "Welcome!",
  "user": {
    "id": 1,
    "username": "john_doe",
    "email": "john@example.com",
    "role": "user",
    "created_at": "2026-06-02T10:30:00Z"
  }
}
```

**Error Responses:**

```json
// 401 Unauthorized - Missing token
{
  "message": "No token provided, authorization denied"
}

// 401 Unauthorized - Invalid/expired token
{
  "message": "Token is not valid or expired"
}

// 403 Forbidden - Token verification failed
{
  "message": "Access denied"
}

// 500 Internal Server Error
{
  "message": "Failed to retrieve profile"
}
```

## Security Considerations

### ✅ Implemented Security Features

1. **Password Hashing**: All passwords are hashed using bcryptjs before storing in database
   - Salt rounds: 10
   - Algorithm: bcrypt

2. **JWT Authentication**: Token-based authentication for protected routes
   - Expiry: 1 day (configurable)
   - Secret key stored in environment variables

3. **CORS Protection**: Cross-Origin Resource Sharing configured
   - Prevents unauthorized cross-domain requests

4. **Environment Variables**: Sensitive data (DB credentials, JWT secret) stored in `.env`
   - Never commit `.env` file to repository

### ⚠️ Security Notes for Production

- Change `JWT_SECRET` to a strong, random value
- Implement HTTPS/SSL in production
- Add rate limiting on login/register endpoints
- Implement refresh token mechanism
- Add request validation and sanitization
- Enable database SSL connections
- Implement logging and monitoring
- Add CORS whitelist for specific domains

## Additional Features

### Password Security
- Passwords are hashed using bcryptjs with 10 salt rounds
- Original password is never stored in database
- Password comparison uses bcryptjs verify function

### Token Management
- JWT tokens expire after 1 day
- Tokens contain user ID and role information
- Token validation middleware checks on protected routes

### Database Features
- Auto-generated primary keys
- Unique constraints on username and email
- Automatic timestamp tracking (created_at, updated_at)
- Role-based user types (user, admin)

## Common Issues & Troubleshooting

### Issue: "Cannot find module 'mysql2'"
**Solution:** Run `npm install` to install all dependencies

### Issue: "Error: connect ECONNREFUSED"
**Solution:** Ensure MySQL is running and database credentials in `.env` are correct

### Issue: "Token is not valid"
**Solution:** 
- Ensure token is sent with "Bearer" prefix in Authorization header
- Check if token has expired (1 day expiry)
- Verify JWT_SECRET matches between encoding and decoding

### Issue: "User already exists"
**Solution:** Use a different username or email, or login if account already exists

## Testing the API

### Using cURL

```bash
# Register
curl -X POST http://localhost:3000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{"username":"testuser","email":"test@example.com","password":"TestPass123"}'

# Login
curl -X POST http://localhost:3000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"test@example.com","password":"TestPass123"}'

# Get Profile (replace TOKEN with actual token)
curl -X GET http://localhost:3000/api/auth/profile \
  -H "Authorization: Bearer TOKEN"
```

### Using Postman

1. Import endpoints into Postman
2. Use `{{token}}` variable for Authorization header
3. Extract token from login response and set in environment variables

## Next Steps & Improvements

- [ ] Add refresh token mechanism
- [ ] Implement email verification
- [ ] Add password reset functionality
- [ ] Add role-based access control (RBAC) endpoints
- [ ] Implement request logging and error tracking
- [ ] Add unit and integration tests
- [ ] Add API documentation (Swagger/OpenAPI)
- [ ] Implement rate limiting
- [ ] Add database migrations
- [ ] Add TypeScript support

## Notes

- All passwords are hashed with bcryptjs before saving to database
- JWT tokens expire after 1 day - re-login required after expiration
- Protected routes require valid Bearer token in Authorization header
- Database timestamps automatically tracked (created_at, updated_at)
- Email and username must be unique in the system

## License

ISC

## Author

Boumbim09

---

**Last Updated:** 2026-06-02  
**Version:** 1.0.0
