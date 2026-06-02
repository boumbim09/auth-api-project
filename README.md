# Auth API Project

ລະບົບ Authentication API ທີ່ສ້າງດ້ວຍ Node.js ແລະ Express ເຊື່ອມຕໍ່ກັບ MySQL ໂດຍໃຊ້ JWT ສໍາລັບການຢືນຢັນຕົວຕົນ

## Tech Stack

- **Runtime:** Node.js
- **Framework:** Express.js
- **Database:** MySQL
- **Authentication:** JSON Web Token (JWT)
- **Password Hashing:** bcryptjs
- **Environment:** dotenv
- **Dev Tool:** nodemon

## Project Structure

auth-api-project/
├── src/
│   ├── config/
│   │   └── db.js
│   ├── controllers/
│   │   └── authController.js
│   ├── middleware/
│   │   └── authMiddleware.js
│   ├── routes/
│   │   └── authRoutes.js
│   └── server.js
├── .env
├── .gitignore
└── package.json

## Installation

```bash
# Clone repository
git clone https://github.com/boumbim09/auth-api-project.git

# ເຂົ້າໄປໃນໂຟລເດີ
cd auth-api-project

# ຕິດຕັ້ງ dependencies
npm install
```

## Setup

ສ້າງໄຟລ `.env`

```
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=your_password
DB_NAME=auth_project
JWT_SECRET=your_secret_key
PORT=3000
```

ສ້າງ Database ແລະ Table ใน MySQL

```sql
CREATE DATABASE auth_project;

USE auth_project;

CREATE TABLE users (
  id INT AUTO_INCREMENT PRIMARY KEY,
  username VARCHAR(100) NOT NULL,
  email VARCHAR(255) NOT NULL UNIQUE,
  password VARCHAR(255) NOT NULL,
  role ENUM('user', 'admin') DEFAULT 'user',
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

## Running the App

```bash
npm run dev
```

Server  `http://localhost:3000`

## API Endpoints

| Method | Endpoint | Description | Required Auth |
|--------|----------|-------------|---------------|
| POST | /api/auth/register | ສະໝັກສະມາຊິກ | No |
| POST | /api/auth/login | ເຂົ້າສູ່ລະບົບ | No |
| GET | /api/auth/profile | ເບິ່ງຂໍ້ມູນຜູ້ໃຊ້ | Yes |

## Usage

### Register

```http
POST /api/auth/register
Content-Type: application/json

{
  "username": "john",
  "email": "john@example.com",
  "password": "123456"
}
```

Response

```json
{
  "message": "User registered successfully"
}
```

### Login

```http
POST /api/auth/login
Content-Type: application/json

{
  "email": "john@example.com",
  "password": "123456"
}
```

Response

```json
{
  "message": "Login successful",
  "token": "eyJhbGci...",
  "user": {
    "id": 1,
    "username": "john",
    "email": "john@example.com",
    "role": "user"
  }
}
```

### Profile (Protected)

```http
GET /api/auth/profile
Authorization: Bearer <token>
```

Response

```json
{
  "message": "Welcome!",
  "user": {
    "id": 1,
    "role": "user"
  }
}
```

## Notes

- Password ທຸກອັນຈະຖືກ hash ດ້ວຍ bcryptjs ກ່ອນບັນທຶກລົງ Database
- Token ມີອາຍຸ 1 ມື້ ຫລັງຈາກນັ້ນຕ້ອງ Login ໃຫມ່
- Route `/profile` ຈະເຂົ້າບໍ່ໄດ້ຖ້າບໍ່ມີ Token