# ChatApp Backend (Recruiter Overview)

This repository contains the backend service for a real-time chat platform.  
It demonstrates practical backend engineering skills across API design, authentication, database modeling, and real-time communication.

## Why this project is strong for recruiter review

- **Production-style architecture**: layered structure with `routes -> controllers -> models` for maintainability.
- **Real-time systems**: WebSocket chat with online/offline presence and typing indicators.
- **Authentication & security foundations**: Google OAuth login + server-side session handling.
- **Relational data modeling**: user, friendship, and message entities with query-driven workflows.
- **Deployment-minded setup**: environment-driven config compatible with local and Railway-style environments.

---

## Feature highlights

### 1) User lifecycle
- Create, read, update, and delete users.
- Query users by ID and email.
- Profile endpoint for authenticated user.
- Suggested-friends logic based on current friend relationships.

### 2) Social graph / friend requests
- Send friend requests.
- Accept/reject/update request status.
- Fetch friend list by status (e.g., pending/accepted).
- Fetch request ID using pairwise user IDs.

### 3) Messaging
- Persist direct messages in MySQL.
- Retrieve two-user message history.
- Enforce friend relationship before allowing message send.

### 4) Real-time chat with WebSocket
- Peer-to-peer real-time message delivery.
- Typing signal events.
- In-memory online presence tracking.
- Last-seen tracking for offline users.

### 5) OAuth & session-based auth
- Google OAuth login + callback flow.
- Session cookie setup and teardown on login/logout.
- Session guard helper used by protected endpoints.

---

## Tech stack

- **Language**: Go
- **Routing**: Gorilla Mux
- **Realtime**: Gorilla WebSocket
- **Auth session storage**: Gorilla Sessions
- **ORM**: GORM v1 (`github.com/jinzhu/gorm`)
- **Database**: MySQL
- **Cross-origin support**: `github.com/rs/cors`

---

## Project structure

- `cmd/main/main.go` - app bootstrap, migration, routes, CORS, server startup
- `pkg/config` - environment loading and DB connection
- `pkg/routes` - endpoint registrations
- `pkg/controllers` - request handlers and business orchestration
- `pkg/models` - persistence models and DB operations
- `pkg/auth` - Google OAuth + session logic
- `pkg/utils` - request/session utility helpers

---

## Environment variables

The app supports `.env` (via `godotenv`) plus runtime environment variables.

### Database (choose one style)

**A. Single URL (Railway style)**
- `MYSQL_URL` (example: `mysql://user:pass@host:3306/dbname`)

**B. Split variables**
- `MYSQLUSER`
- `MYSQLPASSWORD`
- `MYSQLHOST`
- `MYSQLPORT`
- `MYSQLDATABASE`

### Google OAuth
- `GOOGLE_CLIENT_ID`
- `GOOGLE_CLIENT_SECRET`
- `RedirectURL` (e.g., `http://localhost:8080/auth/google/callback`)
- `DashboardURL` (frontend redirect target post-login)

### Runtime
- `PORT` (optional, default `8080`)

---

## Run locally

```bash
go mod download
go run ./cmd/main
```

Server runs on `0.0.0.0:$PORT` (default `8080`).

---

## API surface (high-level)

### Auth
- `GET /auth/google/login`
- `GET /auth/google/callback`
- `GET /auth/google/logout`

### Users
- `GET /users/me`
- `GET /users`
- `GET /users/{ID}`
- `POST /users`
- `PUT /users/{ID}`
- `DELETE /users/{ID}`
- `GET /users/email/{email}`
- `GET /users/suggestedfriends/{ID}`

### Friends
- `GET /friends/friendRequestStatus/{ID}/{status}`
- `GET /friends/friendRequestUserCanAccept/{ID}`
- `POST /friends`
- `PUT /friends/{Friend1ID}/{Friend2ID}/{status}`
- `DELETE /friends/{ID}`
- `GET /friends/{Friend1ID}/{Friend2ID}`

### Messages
- `POST /messages`
- `GET /messages/{Friend1ID}/{Friend2ID}`

### WebSocket
- `GET /ws/{SenderID}/{ReceiverID}`
- `GET /ws/isOnline/{userID}`

---

## Implementation notes

- Auto-migrates `User`, `Friends`, and `Messages` tables on startup.
- Uses allowlisted CORS and WebSocket origins for local + deployed frontend.
- Most protected routes rely on session cookie key `session-name` with `user_id`.

