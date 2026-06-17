# User Authentication API

A Node.js + Express + MongoDB API for user registration and login, with
bcrypt password hashing and JWT-based authentication.

## Tech stack

- Express
- MongoDB + Mongoose
- bcryptjs (password hashing)
- jsonwebtoken (JWT auth)

## Setup

```bash
npm install
cp .env.example .env
# then edit .env with your own MONGO_URI and JWT_SECRET
npm run dev   # or: npm start
```

Required environment variables (see `.env.example`):

| Variable     | Description                                  |
|--------------|-----------------------------------------------|
| `PORT`       | Port the server listens on (default 5000)     |
| `MONGO_URI`  | MongoDB connection string                     |
| `JWT_SECRET` | Secret used to sign JWTs — make this long & random |
| `JWT_EXPIRE` | Token lifetime, e.g. `1d`, `12h`, `7d`         |

## Project structure

```
config/db.js                 MongoDB connection
models/User.js                Mongoose schema, password hashing hook, comparePassword()
controllers/authController.js Register / login / getMe handlers
routes/authRoutes.js          /api/auth route definitions
middleware/authMiddleware.js  JWT verification ("protect" middleware)
middleware/errorHandler.js    Centralized error handling + 404 handler
utils/generateToken.js        JWT signing helper
utils/asyncHandler.js         Wraps async handlers to forward errors
server.js                     App entry point
```

## How authentication works

- Passwords are never stored in plain text. The User model hashes the
  password with bcrypt (salt rounds: 10) in a `pre('save')` hook, so it
  happens automatically for any new user or password change.
- The password field has `select: false` in the schema, so it's excluded
  from query results by default. The login handler explicitly opts in with
  `.select('+password')` since it needs the hash to compare against.
- On successful register/login, the API returns a JWT signed with
  `JWT_SECRET` containing the user's id, valid for `JWT_EXPIRE`.
- Protected routes use the `protect` middleware, which reads the
  `Authorization: Bearer <token>` header, verifies the JWT, and attaches
  the corresponding user to `req.user`.

## API Reference

Base URL: `/api/auth`

### POST /api/auth/register

Create a new account.

Request body:
```json
{
  "username": "johndoe",
  "email": "john@example.com",
  "password": "SecurePass123"
}
```

Success response — `201 Created`:
```json
{
  "success": true,
  "data": {
    "user": {
      "id": "66f1...",
      "username": "johndoe",
      "email": "john@example.com",
      "createdAt": "2026-06-17T06:34:39.076Z"
    },
    "token": "eyJhbGciOiJIUzI1NiIs..."
  }
}
```

Error cases:
- `400` — missing username/email/password
- `409` — an account with that email already exists

### POST /api/auth/login

Authenticate and receive a token.

Request body:
```json
{
  "email": "john@example.com",
  "password": "SecurePass123"
}
```

Success response — `200 OK`: same shape as register's response.

Error cases:
- `400` — missing email/password
- `401` — invalid email or password (intentionally generic, to avoid
  revealing whether an email is registered)

### GET /api/auth/me  (protected)

Returns the logged-in user's profile.

Header:
```
Authorization: Bearer <token>
```

Success response — `200 OK`:
```json
{
  "success": true,
  "data": {
    "id": "66f1...",
    "username": "johndoe",
    "email": "john@example.com",
    "createdAt": "2026-06-17T06:34:39.076Z"
  }
}
```

Error cases:
- `401` — no token, or token invalid/expired, or the user no longer exists

## Example curl commands

```bash
# Register
curl -X POST http://localhost:5000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{"username":"johndoe","email":"john@example.com","password":"SecurePass123"}'

# Login
curl -X POST http://localhost:5000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"john@example.com","password":"SecurePass123"}'

# Access protected route (replace TOKEN with the token from register/login)
curl http://localhost:5000/api/auth/me \
  -H "Authorization: Bearer TOKEN"
```

## Notes / things to consider for production

- Add rate limiting on `/login` and `/register` to slow down brute-force
  and account-enumeration attempts.
- Add a refresh-token flow if you want short-lived access tokens without
  forcing frequent re-logins.
- Add stronger password rules (this starter only enforces 8+ characters)
  and email verification if needed.
- Set `NODE_ENV=production` to suppress stack traces in error responses.
