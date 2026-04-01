# AAC Backend Starter

A production-ready **NestJS microservices** backend built on an **NX monorepo**.
Currently includes an **API Gateway** and a **User microservice** (sign-up & sign-in).

---

## Tech Stack

| Layer | Technology |
|---|---|
| Framework | NestJS 10 |
| Monorepo | NX 18 |
| Language | TypeScript 5 |
| Database | MongoDB (Mongoose) |
| Message Queue | RabbitMQ |
| Authentication | JWT (access + refresh tokens) |
| Package Manager | npm / pnpm |
| Containerisation | Docker |

---

## Prerequisites

Make sure the following are installed on your machine before starting.

| Tool | Version | Check |
|---|---|---|
| Node.js | 20+ | `node -v` |
| npm | 9+ | `npm -v` |
| Docker Desktop | Latest | `docker --version` |

> **Windows users:** Use **PowerShell** or **Windows Terminal**. All commands below work on both Windows and macOS/Linux.

---

## Project Structure

```
aac-backend-starter/
├── apps/
│   ├── gateway/          # HTTP API server (port 3000)
│   └── user-svc/         # User microservice (RabbitMQ consumer)
├── libs/
│   └── shared/           # Shared schemas, DTOs, repositories, constants
├── docker-compose.yml    # MongoDB + RabbitMQ
├── .env.example          # Environment variable template
└── README.md
```

---

## Step 1 — Clone & Install

```bash
# Navigate to the project folder
cd aac-backend-starter

# Install dependencies
npm install
```

---

## Step 2 — Set Up Environment Variables

```bash
# Copy the example file
copy .env.example .env        # Windows
cp .env.example .env          # macOS / Linux
```

Open `.env` and fill in the required values:

```env
# Minimum required for local development
NODE_ENV=development
API_GATEWAY_PORT=3000

DATABASE_URL=mongodb://root:password@localhost:27017/aac_db?authSource=admin
RABBITMQ_URL=amqp://guest:guest@localhost:5672

JWT_SECRET=replace-with-any-long-random-string
JWT_EXPIRES_IN=7d
JWT_REFRESH_SECRET=replace-with-another-long-random-string
JWT_REFRESH_EXPIRES_IN=30d
```

> The S3 / AWS variables are optional — only needed if you use file uploads.

---

## Step 3 — Start Docker Infrastructure

> **Make sure Docker Desktop is open and running before this step.**

```bash
# Start MongoDB and RabbitMQ containers
docker compose up -d
```

Verify both containers are running:

```bash
docker compose ps
```

Expected output:

```
NAME            STATUS
aac_mongo       Up
aac_rabbitmq    Up
```

| Service | URL | Credentials |
|---|---|---|
| MongoDB | `mongodb://localhost:27017` | root / password |
| RabbitMQ Management UI | http://localhost:15672 | guest / guest |

---

## Step 4 — Run the Services

Open **two separate terminals** and run one command in each.

**Terminal 1 — User microservice** (start this first):

```bash
npm run start:user-svc
```

Expected output:
```
🎯 user-svc is listening on queue: USER_SVC_QUEUE
```

**Terminal 2 — API Gateway:**

```bash
npm run start:gateway
```

Expected output:
```
🚀 Gateway running on: http://localhost:3000
📚 Swagger docs:        http://localhost:3000/api
```

---

## Step 5 — Verify

Open Swagger UI in your browser:

```
http://localhost:3000/api
```

---

## API Endpoints

| Method | Endpoint | Description | Auth |
|---|---|---|---|
| POST | `/auth/sign-up` | Register a new user | Public |
| POST | `/auth/sign-in` | Sign in, returns JWT tokens | Public |

### Sign Up

```bash
curl -X POST http://localhost:3000/auth/sign-up \
  -H "Content-Type: application/json" \
  -d "{\"firstName\": \"John\", \"lastName\": \"Doe\", \"email\": \"john@example.com\", \"password\": \"Password@123\"}"
```

Response:
```json
{
  "success": true,
  "message": "User registered successfully.",
  "data": {
    "_id": "...",
    "firstName": "John",
    "lastName": "Doe",
    "email": "john@example.com",
    "role": "USER",
    "status": "ACTIVE"
  }
}
```

### Sign In

```bash
curl -X POST http://localhost:3000/auth/sign-in \
  -H "Content-Type: application/json" \
  -d "{\"email\": \"john@example.com\", \"password\": \"Password@123\"}"
```

Response:
```json
{
  "success": true,
  "message": "Signed in successfully.",
  "data": {
    "user": { ... },
    "accessToken": "eyJ...",
    "refreshToken": "eyJ..."
  }
}
```

---

## Stopping Everything

```bash
# Stop the NX services
# Press Ctrl + C in each terminal

# Stop Docker containers (keeps data)
docker compose down

# Stop and wipe all data (full reset)
docker compose down -v
```

---

## Available Scripts

```bash
npm run start:gateway       # Start API gateway (dev mode)
npm run start:user-svc      # Start user microservice (dev mode)
npm run build:gateway       # Production build — gateway
npm run build:user-svc      # Production build — user-svc
npm run build:all           # Production build — all apps
npm run lint                # Lint all projects
npm run test                # Run all tests
```

---

## Troubleshooting

### `no configuration file provided: not found`
You are not in the project folder. Run:
```bash
cd C:\Users\<you>\Desktop\ClaudeProject\aac-backend-starter
docker compose up -d
```

### `docker-compose` is not recognized
Use the new syntax without the hyphen:
```bash
docker compose up -d    # correct
docker-compose up -d    # old — no longer available in Docker 29+
```

### `Connection to transport failed. Trying to reconnect...`
RabbitMQ is not running. Start Docker first:
```bash
docker compose up -d
docker compose ps       # verify aac_rabbitmq shows "Up"
```

### `Cannot connect to MongoDB`
Verify `DATABASE_URL` in your `.env` matches exactly:
```
DATABASE_URL=mongodb://root:password@localhost:27017/aac_db?authSource=admin
```

### Port 3000 already in use
Change the port in `.env`:
```env
API_GATEWAY_PORT=3001
```

### `nx: command not found`
Use `npx` prefix:
```bash
npx nx serve gateway
```

---

## Docker Commands Reference

```bash
docker compose up -d          # Start all containers in background
docker compose down           # Stop all containers
docker compose down -v        # Stop and delete all data volumes
docker compose ps             # Show running containers
docker compose logs rabbitmq  # View RabbitMQ logs
docker compose logs mongo     # View MongoDB logs
docker compose restart        # Restart all containers
```
