# E-commerce Authentication & Authorization Module

A complete authentication and authorization system for an E-commerce application built with NestJS (backend) and Angular 19 (frontend).

## 🧱 Tech Stack

- **Frontend**: Angular 19 (TypeScript)
- **Backend**: NestJS (Node.js)
- **Database**: PostgreSQL
- **ORM**: TypeORM
- **Auth**: JWT (Access + Refresh Tokens)
- **Password Hashing**: bcrypt

## 🔐 Features

### Authentication
- ✅ User registration with email & password
- ✅ Secure password hashing using bcrypt
- ✅ Login with JWT-based authentication
- ✅ Access token and refresh token generation
- ✅ Refresh token endpoint
- ✅ Logout (invalidate refresh token)
- ✅ Get current logged-in user profile

### Authorization (RBAC)
- ✅ Role-Based Access Control
- ✅ Multiple roles per user (ADMIN, SELLER, CUSTOMER)
- ✅ Protected backend APIs using role guards
- ✅ Admin-only routes restriction

## 📁 Project Structure

```
workshop/
├── backend/          # NestJS Backend
│   ├── src/
│   │   ├── auth/     # Authentication module
│   │   ├── users/    # User entity
│   │   └── app.module.ts
│   └── package.json
└── frontend/         # Angular 19 Frontend
    ├── src/
    │   └── app/
    │       ├── auth/  # Auth components & services
    │       ├── dashboard/
    │       └── admin/
    └── package.json
```

## 🚀 Getting Started

### Prerequisites

- Node.js (v18 or higher)
- PostgreSQL (v12 or higher)
- npm or yarn

### Backend Setup

1. Navigate to the backend directory:
```bash
cd backend
```

2. Install dependencies:
```bash
npm install
```

3. Create a `.env` file in the backend directory:
```env
DB_HOST=localhost
DB_PORT=5432
DB_USERNAME=postgres
DB_PASSWORD=postgres
DB_NAME=ecommerce

JWT_SECRET=your-super-secret-jwt-key-change-in-production
JWT_REFRESH_SECRET=your-super-secret-refresh-key-change-in-production
JWT_EXPIRATION=15m
JWT_REFRESH_EXPIRATION=7d

PORT=3000
NODE_ENV=development
FRONTEND_URL=http://localhost:4200
```

4. Create the PostgreSQL database:
```sql
CREATE DATABASE ecommerce;
```

5. Start the backend server:
```bash
npm run start:dev
```

The backend will be running on `http://localhost:3000`

**Swagger Documentation**: Once the server is running, visit `http://localhost:3000/api` to access the interactive Swagger UI documentation.

### Frontend Setup

1. Navigate to the frontend directory:
```bash
cd frontend
```

2. Install dependencies:
```bash
npm install
```

3. Start the development server:
```bash
npm start
```

The frontend will be running on `http://localhost:4200`

## 📡 API Endpoints

### Swagger Documentation

Interactive API documentation is available at: **`http://localhost:3000/api`**

The Swagger UI provides:
- Complete API endpoint documentation
- Request/response schemas with examples
- Try-it-out functionality to test endpoints
- Authentication support (JWT Bearer token)
- Detailed error responses

### Authentication Endpoints

- `POST /auth/register` - Register a new user
- `POST /auth/login` - Login and get tokens
- `POST /auth/refresh` - Refresh access token
- `POST /auth/logout` - Logout and invalidate refresh token
- `GET /auth/me` - Get current user profile
- `GET /auth/admin-only` - Admin-only endpoint (requires ADMIN role)

### Example Requests

#### Register
```bash
POST http://localhost:3000/auth/register
Content-Type: application/json

{
  "email": "user@example.com",
  "password": "password123",
  "roles": ["CUSTOMER"]
}
```

#### Login
```bash
POST http://localhost:3000/auth/login
Content-Type: application/json

{
  "email": "user@example.com",
  "password": "password123"
}
```

#### Refresh Token
```bash
POST http://localhost:3000/auth/refresh
Content-Type: application/json

{
  "refreshToken": "your-refresh-token"
}
```

#### Get Current User
```bash
GET http://localhost:3000/auth/me
Authorization: Bearer your-access-token
```

## 🔒 Security Features

- Passwords are hashed using bcrypt (10 rounds)
- Refresh tokens are hashed before storage
- JWT tokens with expiration
- Role-based access control
- Input validation using class-validator
- CORS configuration
- Protected routes with guards

## 🧑‍⚖️ Roles

- **ADMIN**: Full system access
- **SELLER**: Can manage products and orders
- **CUSTOMER**: Can browse and purchase

Users can have multiple roles assigned.

## 🛡️ Guards & Decorators

### Backend

- `@UseGuards(JwtAuthGuard)` - Protect routes requiring authentication
- `@UseGuards(JwtAuthGuard, RolesGuard)` - Protect routes with role requirements
- `@Roles(UserRole.ADMIN)` - Specify required roles

### Frontend

- `authGuard` - Protect routes requiring authentication
- `roleGuard` - Protect routes based on user roles

## 📝 Usage Examples

### Backend - Protect a Route

```typescript
@Get('admin-only')
@UseGuards(JwtAuthGuard, RolesGuard)
@Roles(UserRole.ADMIN)
getAdminData() {
  return { message: 'Admin only data' };
}
```

### Frontend - Protect a Route

```typescript
{
  path: 'admin',
  component: AdminComponent,
  canActivate: [authGuard, roleGuard],
  data: { roles: ['ADMIN'] },
}
```

## 🧪 Testing

### Backend Tests
```bash
cd backend
npm run test
```

### Frontend Tests
```bash
cd frontend
npm run test
```

## 📦 Production Deployment

1. Set `NODE_ENV=production` in your `.env` file
2. Update JWT secrets to strong, random values
3. Disable `synchronize` in TypeORM (use migrations instead)
4. Build the frontend: `npm run build`
5. Build the backend: `npm run build`
6. Start production server: `npm run start:prod`

## 🔧 Troubleshooting

- **Database connection errors**: Verify PostgreSQL is running and credentials are correct
- **CORS errors**: Check `FRONTEND_URL` in backend `.env` matches your frontend URL
- **JWT errors**: Ensure JWT secrets are set in environment variables

## 📄 License

MIT

