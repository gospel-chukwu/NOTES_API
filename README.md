# Notes API

A RESTful API for managing personal notes with user authentication, JWT authorization, MongoDB persistence, and endpoint rate limiting, built with Node.js, Express 5, TypeScript, and Mongoose.

---

## Table of Contents

- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Prerequisites](#prerequisites)
- [Getting Started](#getting-started)
  - [Installation](#installation)
  - [Environment Variables](#environment-variables)
  - [Running the Server](#running-the-server)
- [Scripts](#scripts)
- [Security & Middleware](#security--middleware)
- [Data Models](#data-models)
- [API Reference](#api-reference)
  - [Health Check](#health-check)
  - [Authentication (`/api/auth`)](#authentication-apiauth)
  - [Notes (`/api/notes`)](#notes-apinotes)
- [Current Implementation Notes](#current-implementation-notes)
- [License](#license)

---

## Features

- **User Registration & Login**: Password hashing with `bcrypt` and stateless JWT access tokens (`1h` expiration).
- **User-Scoped Notes CRUD**: Create, read (all or single), update, and delete notes restricted to the authenticated owner.
- **Session Tracking Schema**: Mongoose `Session` model with SHA-256 hashed refresh tokens, token family IDs, revocation fields, and MongoDB TTL auto-expiration (7 days).
- **Rate Limiting**: Tiered rate limiting via `express-rate-limit` for authentication routes (`strictLimiter`) and notes routes (`apiLimiter`).
- **TypeScript + ESM**: Strict TypeScript configuration targeting `ES2022` with `NodeNext` module resolution.

---

## Tech Stack

| Category | Technology |
| --- | --- |
| Runtime | Node.js (ESM) |
| Language | TypeScript `^5.9.2` |
| Framework | Express `^5.1.0` |
| Database / ODM | MongoDB & Mongoose `^8.18.3` |
| Authentication | `jsonwebtoken`, `bcrypt`, `node:crypto` |
| Security | `cors`, `express-rate-limit` |
| Dev Tooling | `tsx`, `nodemon`, `dotenv` |

---

## Project Structure

```text
notes_api/
├── src/
│   ├── controllers/
│   │   ├── auth/
│   │   │   ├── login.controller.ts
│   │   │   ├── logout.all.controller.ts
│   │   │   ├── logout.controller.ts
│   │   │   ├── refresh.controller.ts
│   │   │   └── register.controller.ts
│   │   └── notes/
│   │       ├── all.notes.controller.ts
│   │       ├── create.note.controller.ts
│   │       ├── delete.note.controller.ts
│   │       ├── single.note.controller.ts
│   │       └── update.note.controller.ts
│   ├── db/
│   │   └── db.connection.ts
│   ├── middleware/
│   │   ├── authMiddleware.ts
│   │   └── rateLimiter.ts
│   ├── models/
│   │   ├── Note.ts
│   │   ├── Sessions.ts
│   │   └── User.ts
│   ├── routes/
│   │   ├── auth.ts
│   │   └── notes.ts
│   ├── types/
│   │   ├── global/
│   │   │   └── express.d.ts
│   │   ├── auth.types.ts
│   │   └── notes.types.ts
│   ├── utils/
│   │   ├── generate.refresh.token.ts
│   │   └── hash.refresh.token.ts
│   └── server.ts
├── .env.example
├── nodemon.json
├── package.json
├── tsconfig.json
└── README.md
```

---

## Prerequisites

- **Node.js** (v18+ recommended; `@types/node` v24 is configured)
- **npm**
- **MongoDB** instance (local or hosted, e.g., MongoDB Atlas)

---

## Getting Started

### Installation

1. Clone the repository and navigate to the project directory:

   ```bash
   git clone <repository-url>
   cd notes_api
   ```

2. Install dependencies:

   ```bash
   npm install
   ```

### Environment Variables

Create a `.env` file in the project root based on [`.env.example`](.env.example):

```env
PORT=4040
MONGODB_URL=mongodb://localhost:27017/notes_api
JWT_SECRET=your_generated_64_character_hex_string_here
```

| Variable | Required | Default | Description |
| --- | --- | --- | --- |
| `PORT` | No | `4040` | Port the Express server listens on. |
| `MONGODB_URL` | Yes | — | MongoDB connection URI used by Mongoose. |
| `JWT_SECRET` | Yes | — | Secret used to sign and verify JWT access tokens. Startup throws an error if missing. |

You can generate a strong `JWT_SECRET` with:

```bash
node -e "console.log(require('crypto').randomBytes(64).toString('hex'))"
```

### Running the Server

- **Development mode** (auto-reloads on `.ts` changes in `src/`):

  ```bash
  npm run dev
  ```

- **Production build & start**:

  ```bash
  npm run build
  npm start
  ```

Once running, the server logs:

```text
Connecting to database...
Database connected successfully.
Server is running on port: 4040
```

---

## Scripts

| Script | Command | Description |
| --- | --- | --- |
| `npm run dev` | `nodemon --exec tsx src/server.ts` | Runs the TypeScript server directly with hot reloading via `nodemon.json`. |
| `npm run build` | `tsc` | Compiles TypeScript source files from `src/` into `dist/`. |
| `npm start` | `node dist/server.js` | Runs the compiled JavaScript build from `dist/`. |
| `npm test` | — | Not yet configured (exits with an error). |

---

## Security & Middleware

- **CORS**: Enabled globally with `cors()`.
- **Body Parsing**: `express.json()` and `express.urlencoded({ extended: false })`.
- **Rate Limiting** (`src/middleware/rateLimiter.ts`, `standardHeaders: 'draft-8'`, `ipv6Subnet: 56`):
  - **Auth Routes (`/api/auth`)** — `strictLimiter`: Maximum **20 requests per 15 minutes**. Responds with `"Too many login attempts, please try again after 15 minutes."` when exceeded.
  - **Notes Routes (`/api/notes`)** — `apiLimiter`: Maximum **300 requests per 15 minutes**. Responds with `"Too many requests, please try again after 15 minutes."` when exceeded.
- **Authentication Middleware** (`src/middleware/authMiddleware.ts`):
  - Applied to all `/api/notes` routes.
  - Requires `Authorization: Bearer <token>`.
  - Verifies the JWT signature against `JWT_SECRET`, validates that the decoded payload contains a string `userId`, and attaches `req.user = { userId }`.
  - Returns `401 Unauthorized` if the header is missing, malformed, expired, or has an invalid payload.

---

## Data Models

### `User` (`src/models/User.ts`)

| Field | Type | Constraints |
| --- | --- | --- |
| `name` | `String` | Optional |
| `email` | `String` | Required, Unique |
| `password` | `String` | Required (bcrypt-hashed, 10 salt rounds) |
| `createdAt` / `updatedAt` | `Date` | Automatically managed (`timestamps: true`) |

### `Note` (`src/models/Note.ts`)

| Field | Type | Constraints |
| --- | --- | --- |
| `userId` | `ObjectId` | Required, references `User` |
| `title` | `String` | Optional |
| `content` | `String` | Optional |
| `createdAt` / `updatedAt` | `Date` | Automatically managed (`timestamps: true`) |

### `Session` (`src/models/Sessions.ts`)

| Field | Type | Constraints |
| --- | --- | --- |
| `userId` | `ObjectId` | Required, Indexed, references `User` |
| `tokenHash` | `String` | Required, Unique (SHA-256 hash of refresh token) |
| `familyId` | `ObjectId` | Required, Indexed |
| `expiresAt` | `Date` | Required, defaults to 7 days from creation, TTL index (`expires: 0`) |
| `revokedAt` | `Date \| null` | Default `null` |
| `replacedByTokenId` | `ObjectId \| null` | Default `null`, references `Session` |
| `createdAt` / `updatedAt` | `Date` | Automatically managed (`timestamps: true`) |

---

## API Reference

Base URL (default): `http://localhost:4040`

### Health Check

#### `GET /`

Returns a plain text welcome message.

- **Response (`200 OK`)**:
  ```text
  Welcome to the Notes API
  ```

---

### Authentication (`/api/auth`)

Rate-limited by `strictLimiter` (20 requests / 15 min).

#### `POST /api/auth/register`

Registers a new user and returns a signed JWT access token (`1h` expiry).

- **Request Body**:
  ```json
  {
    "name": "Jane Doe",
    "email": "jane@example.com",
    "password": "securePassword123"
  }
  ```
  - `email` and `password` are required; `name` is optional.

- **Responses**:
  - `201 Created`:
    ```json
    {
      "_id": "674c1a2b3c4d5e6f7a8b9c0d",
      "name": "Jane Doe",
      "email": "jane@example.com",
      "createdAt": "2026-12-01T02:00:00.000Z",
      "updatedAt": "2026-12-01T02:00:00.000Z",
      "token": "<jwt_access_token>"
    }
    ```
  - `400 Bad Request`:
    ```json
    { "message": "User already exists" }
    ```
    or `{ "error": "<error message>" }` on validation/server errors.

---

#### `POST /api/auth/login`

Authenticates an existing user, creates a `Session` record in MongoDB with a hashed refresh token and `familyId`, and returns a signed JWT access token (`1h` expiry).

- **Request Body**:
  ```json
  {
    "email": "jane@example.com",
    "password": "securePassword123"
  }
  ```

- **Responses**:
  - `200 OK`:
    ```json
    {
      "_id": "674c1a2b3c4d5e6f7a8b9c0d",
      "name": "Jane Doe",
      "email": "jane@example.com",
      "createdAt": "2026-12-01T02:00:00.000Z",
      "updatedAt": "2026-12-01T02:00:00.000Z",
      "token": "<jwt_access_token>"
    }
    ```
  - `401 Unauthorized`:
    ```json
    { "message": "Invalid email or password" }
    ```
  - `400 Bad Request`:
    ```json
    { "error": "<error message>" }
    ```

---

#### `POST /api/auth/logout`

> **Status**: Placeholder stub.

- **Response (`200 OK`)**:
  ```json
  { "message": "User has logged out" }
  ```

---

#### `POST /api/auth/logout-all`

> **Status**: Placeholder stub.

- **Response (`200 OK`)**:
  ```json
  { "message": "User has logged out on all devices" }
  ```

---

#### `GET /api/auth/refresh`

> **Status**: Placeholder stub.

- **Response (`200 OK`)**:
  ```json
  { "message": "Session refreshed.. New access token" }
  ```

---

### Notes (`/api/notes`)

All endpoints require:
- Header: `Authorization: Bearer <jwt_access_token>`
- Rate-limited by `apiLimiter` (300 requests / 15 min).

Unauthorized responses across all `/api/notes` endpoints (`401 Unauthorized`):
- `{ "message": "Access Denied: No Token Provided" }`
- `{ "message": "Invalid token payload" }`
- `{ "message": "Invalid or Expired Token" }`

---

#### `GET /api/notes`

Fetches all notes belonging to the authenticated user.

- **Response (`200 OK`)**:
  ```json
  {
    "data": [
      {
        "_id": "674c1b103c4d5e6f7a8b9c10",
        "userId": "674c1a2b3c4d5e6f7a8b9c0d",
        "title": "Shopping List",
        "content": "Milk, Eggs, Bread",
        "createdAt": "2026-12-01T02:05:00.000Z",
        "updatedAt": "2026-12-01T02:05:00.000Z",
        "__v": 0
      }
    ],
    "length": 1
  }
  ```

---

#### `POST /api/notes`

Creates a new note for the authenticated user.

- **Request Body**:
  ```json
  {
    "title": "Meeting Notes",
    "content": "Discuss Q1 roadmap."
  }
  ```

- **Responses**:
  - `201 Created`:
    ```json
    {
      "_id": "674c1b103c4d5e6f7a8b9c11",
      "userId": "674c1a2b3c4d5e6f7a8b9c0d",
      "title": "Meeting Notes",
      "content": "Discuss Q1 roadmap.",
      "createdAt": "2026-12-01T02:10:00.000Z",
      "updatedAt": "2026-12-01T02:10:00.000Z"
    }
    ```
  - `400 Bad Request`:
    ```json
    { "error": "<error message>" }
    ```

---

#### `GET /api/notes/:id`

Fetches a single note by ID if owned by the authenticated user.

- **Responses**:
  - `200 OK`: Returns the note object (excluding `__v`).
  - `404 Not Found`:
    ```json
    { "message": "Note not found" }
    ```
  - `500 Internal Server Error`:
    ```json
    { "error": "<error message>" }
    ```

---

#### `PATCH /api/notes/:id`

Partially updates a note's `title` and/or `content` if owned by the authenticated user. At least one valid string field (`title` or `content`) must be provided.

- **Request Body**:
  ```json
  {
    "title": "Updated Title",
    "content": "Updated content."
  }
  ```

- **Responses**:
  - `200 OK`: Returns the updated note object (excluding `__v`).
  - `400 Bad Request`:
    - `{ "message": "Title must be a string." }`
    - `{ "message": "Content must be a string." }`
    - `{ "message": "No update data provided." }`
  - `404 Not Found`:
    ```json
    { "message": "Note not found or unauthorized to update" }
    ```
  - `500 Internal Server Error`:
    ```json
    { "error": "<error message>" }
    ```

---

#### `DELETE /api/notes/:id`

Deletes a note by ID if owned by the authenticated user.

- **Responses**:
  - `204 No Content`: Empty body on successful deletion.
  - `404 Not Found`:
    ```json
    { "error": "Note not found" }
    ```
  - `500 Internal Server Error`:
    ```json
    { "error": "<error message>" }
    ```

---

## Current Implementation Notes

- **Refresh Token Flow (In Progress)**: `loginController` generates a random 64-byte refresh token, hashes it with SHA-256, and saves a `Session` document in MongoDB, but does not yet set a cookie or return the refresh token to the client. `refreshController`, `logoutController`, and `logoutAllController` currently return placeholder JSON messages.
- **Database Connection**: If `MONGODB_URL` is omitted, `connectDB` logs an error and returns without connecting instead of exiting.

---

## License

ISC — Author: `aboobae`
