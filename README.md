# Task Manager API — Backend Developer Intern Assignment

A scalable REST API featuring JWT authentication, role-based access control (`user` / `admin`),
and full CRUD operations for a `Task` entity — with a simple vanilla JS frontend for testing.

## Tech Stack

- **Backend:** Node.js, Express.js
- **Database:** MongoDB (Mongoose ODM)
- **Auth:** JWT (jsonwebtoken) + bcryptjs for password hashing
- **Validation:** express-validator
- **Security:** helmet, express-rate-limit, cors
- **Docs:** Swagger (OpenAPI 3.0) via swagger-jsdoc + swagger-ui-express
- **Frontend:** Vanilla HTML/CSS/JavaScript (no build step required)

## Project Structure

```
project/
├── backend/
│   ├── src/
│   │   ├── config/         # DB connection, Swagger config
│   │   ├── models/          # Mongoose schemas (User, Task)
│   │   ├── middleware/       # auth, validation, error handling
│   │   ├── controllers/       # business logic
│   │   ├── routes/v1/         # versioned API routes
│   │   ├── utils/             # AppError, generateToken
│   │   ├── app.js              # Express app setup
│   │   └── server.js            # entry point
│   ├── package.json
│   └── .env.example
└── frontend/
    ├── index.html       # login / register
    ├── dashboard.html    # protected task CRUD UI
    ├── css/style.css
    └── js/ (api.js, auth.js, dashboard.js)
```

## Getting Started

### Prerequisites
- Node.js v18+
- MongoDB running locally (or a MongoDB Atlas connection string)

### Backend Setup

```bash
cd backend
npm install
cp .env.example .env
# edit .env and set MONGO_URI, JWT_SECRET, etc.
npm run dev      # uses nodemon
# or
npm start
```

The API will be running at `http://localhost:5000`.

### Frontend Setup

The frontend is plain static HTML/JS — no build step needed. Simply serve the `frontend/`
folder with any static file server, for example:

```bash
cd frontend
npx serve .
# or use the VS Code "Live Server" extension
```

Open `index.html` in your browser (e.g. `http://localhost:5500`). Make sure the
`API_BASE_URL` in `frontend/js/api.js` matches your backend URL (default: `http://localhost:5000/api/v1`).

> Note: if your frontend runs on a different port than `CLIENT_ORIGIN` in `.env`,
> update `CLIENT_ORIGIN` so CORS allows the request.

## API Documentation

Once the backend is running, interactive Swagger docs are available at:

```
http://localhost:5000/api-docs
```

A raw OpenAPI JSON spec is also available at `http://localhost:5000/api-docs.json`
(importable into Postman via "Import > Link").

## API Overview

All endpoints are prefixed with `/api/v1`.

### Auth

| Method | Endpoint         | Access  | Description                  |
|--------|------------------|---------|-------------------------------|
| POST   | `/auth/register` | Public  | Register a new user           |
| POST   | `/auth/login`    | Public  | Log in, returns JWT           |
| GET    | `/auth/me`       | Private | Get current user profile      |

**Register / Login response shape:**
```json
{
  "success": true,
  "data": {
    "user": { "id": "...", "username": "...", "email": "...", "role": "user" },
    "token": "<JWT>"
  }
}
```

Send the token on subsequent requests as:
```
Authorization: Bearer <token>
```

### Tasks (all require authentication)

| Method | Endpoint      | Access            | Description                                    |
|--------|---------------|-------------------|-------------------------------------------------|
| GET    | `/tasks`      | user / admin      | List tasks (own tasks for `user`, all for `admin`). Supports `?status=`, `?priority=`, `?page=`, `?limit=` |
| GET    | `/tasks/:id`  | owner / admin     | Get a single task                              |
| POST   | `/tasks`      | user / admin      | Create a task (owned by the authenticated user) |
| PUT    | `/tasks/:id`  | owner / admin     | Update a task                                  |
| DELETE | `/tasks/:id`  | owner / admin     | Delete a task                                  |

A `user` can only see/modify their own tasks. An `admin` can see and manage all tasks.

## Data Models

**User**
- `username` (unique, 3–30 chars)
- `email` (unique, validated)
- `password` (hashed with bcrypt, never returned in responses)
- `role`: `user` | `admin` (default: `user`)

**Task**
- `title` (required, max 100 chars)
- `description` (optional, max 1000 chars)
- `status`: `pending` | `in-progress` | `completed` (default: `pending`)
- `priority`: `low` | `medium` | `high` (default: `medium`)
- `owner`: reference to `User`

## Security Practices Implemented

- Passwords hashed with `bcryptjs` (salted, never stored or returned in plaintext)
- JWT-based stateless authentication with configurable expiry
- Role-based access control middleware (`protect`, `restrictTo`)
- Input validation & sanitization via `express-validator` on every endpoint
- `helmet` for secure HTTP headers
- Rate limiting on all `/api` routes, with a stricter limit on `/api/v1/auth` to mitigate
  brute-force/credential-stuffing attacks
- Centralized error handler that avoids leaking stack traces in production
- CORS restricted via `CLIENT_ORIGIN` env variable
- Mongoose schema-level validation as a second layer of defense

## Testing the Flow

1. Register a user (or admin) via the frontend or `/auth/register`.
2. Log in to receive a JWT — the frontend stores it in `localStorage`.
3. Visit the dashboard to create, filter, edit, and delete tasks.
4. Register a second account with `role: "admin"` to see all users' tasks.

## Scalability Notes

See [`SCALABILITY.md`](./SCALABILITY.md) for a short write-up on how this system could
scale (caching, load balancing, microservices, etc.).
