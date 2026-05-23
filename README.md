# Task Manager REST API

A production-ready Node.js REST API for task management, built with Express, Mongoose, and JWT authentication.

## Features

- 🔐 JWT Authentication (register/login)
- ✅ Full CRUD for tasks
- 🔍 Filtering, searching, sorting, and pagination
- 📊 Task statistics endpoint
- 🛡️ Helmet security headers, CORS support
- ✔️ Input validation with express-validator
- 🚨 Centralized error handling

## Tech Stack

- **Runtime:** Node.js
- **Framework:** Express.js
- **Database:** MongoDB + Mongoose ORM
- **Auth:** JWT + bcryptjs
- **Validation:** express-validator

## Setup

```bash
# 1. Install dependencies
npm install

# 2. Copy and configure environment variables
cp .env.example .env
# Edit .env with your MongoDB URI and JWT secret

# 3. Start the server
npm run dev     # development (with nodemon)
npm start       # production
```

## Environment Variables

| Variable      | Description              | Default                              |
|---------------|--------------------------|--------------------------------------|
| PORT          | Server port              | 5000                                 |
| MONGODB_URI   | MongoDB connection string| mongodb://localhost:27017/taskmanager|
| JWT_SECRET    | JWT signing secret       | (required)                           |
| JWT_EXPIRE    | Token expiry             | 7d                                   |
| NODE_ENV      | Environment              | development                          |

---

## API Endpoints

### Auth

| Method | Endpoint           | Access  | Description        |
|--------|--------------------|---------|--------------------|
| POST   | /api/auth/register | Public  | Register new user  |
| POST   | /api/auth/login    | Public  | Login user         |
| GET    | /api/auth/me       | Private | Get current user   |

### Tasks

| Method | Endpoint         | Access  | Description              |
|--------|------------------|---------|--------------------------|
| GET    | /api/tasks       | Private | Get all tasks (paginated)|
| POST   | /api/tasks       | Private | Create a task            |
| GET    | /api/tasks/stats | Private | Get task statistics      |
| GET    | /api/tasks/:id   | Private | Get single task          |
| PUT    | /api/tasks/:id   | Private | Update task              |
| DELETE | /api/tasks/:id   | Private | Delete task              |
| DELETE | /api/tasks       | Private | Bulk delete by status    |

---

## Request & Response Examples

### Register

```http
POST /api/auth/register
Content-Type: application/json

{
  "name": "John Doe",
  "email": "john@example.com",
  "password": "password123"
}
```

**Response:**
```json
{
  "success": true,
  "message": "User registered successfully",
  "token": "eyJhbGc...",
  "user": { "id": "...", "name": "John Doe", "email": "john@example.com" }
}
```

### Create Task

```http
POST /api/tasks
Authorization: Bearer <token>
Content-Type: application/json

{
  "title": "Build REST API",
  "description": "Build a Node.js REST API",
  "status": "in-progress",
  "priority": "high",
  "dueDate": "2025-12-31",
  "tags": ["backend", "nodejs"]
}
```

### Get Tasks (with filters)

```http
GET /api/tasks?status=todo&priority=high&search=api&page=1&limit=10&sortBy=createdAt&order=desc
Authorization: Bearer <token>
```

**Query Params:**
- `status` — `todo` | `in-progress` | `completed`
- `priority` — `low` | `medium` | `high`
- `tags` — comma-separated (e.g. `backend,nodejs`)
- `search` — text search on title
- `page`, `limit` — pagination
- `sortBy`, `order` — sorting (`asc`/`desc`)

### Task Statistics

```http
GET /api/tasks/stats
Authorization: Bearer <token>
```

**Response:**
```json
{
  "success": true,
  "stats": {
    "total": 15,
    "byStatus": { "todo": 5, "in-progress": 6, "completed": 4 },
    "byPriority": { "low": 3, "medium": 7, "high": 5 }
  }
}
```

---

## Task Schema

```js
{
  title:       String  (required, max 100)
  description: String  (optional, max 500)
  status:      "todo" | "in-progress" | "completed"  (default: "todo")
  priority:    "low" | "medium" | "high"              (default: "medium")
  dueDate:     Date    (optional)
  tags:        [String]
  user:        ObjectId (auto-set from JWT)
  createdAt:   Date
  updatedAt:   Date
}
```

## Project Structure

```
task-api/
├── index.js                  # Entry point
├── .env.example
├── package.json
└── src/
    ├── config/
    │   └── db.js             # MongoDB connection
    ├── models/
    │   ├── User.js           # User schema
    │   └── Task.js           # Task schema
    ├── controllers/
    │   ├── authController.js
    │   └── taskController.js
    ├── routes/
    │   ├── authRoutes.js
    │   └── taskRoutes.js
    └── middleware/
        ├── auth.js           # JWT protect middleware
        └── errorHandler.js   # Global error handler
```
