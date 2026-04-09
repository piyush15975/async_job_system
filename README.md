# Distributed Async Job Processing System

A production-style background processing system built with Node.js, Redis, PostgreSQL, and TypeScript. It separates HTTP request handling from long-running work using a queue and worker model, with retry logic, crash recovery, and dead-letter queue support.

## Why This Project

Synchronous APIs are not ideal for expensive tasks like report generation, notifications, or batch processing. This project demonstrates how to:

- accept jobs quickly through an API
- process them asynchronously with workers
- recover safely from worker crashes
- retry transient failures with exponential backoff
- isolate permanent failures in a dead-letter queue

## System Architecture

```text
Client
   -> API Service (Express)
         -> PostgreSQL (persist job state)
         -> Redis List (queue)
               -> Worker Service
                     -> executes job
                     -> updates status/progress
                     -> retries or dead-letters when needed
```

## Job Lifecycle

```text
PENDING -> PROCESSING -> COMPLETED
                      |
                      v
                   FAILED -> RETRYING -> DEAD
```

## Core Features

- Asynchronous job submission and processing
- Persistent job state in PostgreSQL
- Redis-backed queue consumption using blocking pop
- Exponential backoff retries with bounded attempts
- Dead-letter queue flow for non-recoverable jobs
- Stuck job recovery on worker startup
- Separate API and worker processes for independent scaling

## Tech Stack

- Backend: Node.js, TypeScript, Express
- Queue: Redis (ioredis)
- Database: PostgreSQL (pg)
- Frontend: React, Vite, Tailwind CSS

## Repository Structure

```text
Backend/
   src/
      controllers/    # API handlers
      routes/         # endpoint definitions
      db/             # PostgreSQL and Redis clients + schema init
      worker/         # background worker implementation
      middleware/     # error middleware
      utils/          # shared helpers
      app.ts          # express app setup
      index.ts        # API entrypoint
      worker.ts       # worker process entrypoint
Frontend/
   src/
      components/     # dashboard UI
      services/       # API client
.env               # runtime configuration
```

## API Endpoints

| Method | Endpoint | Purpose |
| --- | --- | --- |
| POST | /api/v1/jobs | Submit a job |
| GET | /api/v1/jobs | List all active jobs |
| GET | /api/v1/jobs/stats | Queue and processing metrics |
| GET | /api/v1/jobs/:id | Get single job details |
| POST | /api/v1/jobs/:id/retry | Retry a dead/failed job |
| GET | /api/v1/jobs/dead | List dead-letter jobs |

## Environment Variables

Configure values in the root .env file.

```env
# App
PORT=3000
NODE_ENV=development

# PostgreSQL (choose one approach)
DATABASE_URL=
DB_HOST=localhost
DB_PORT=5432
DB_NAME=job_queue
DB_USER=postgres
DB_PASSWORD=postgres

# Redis (choose one approach)
REDIS_URL=
REDIS_HOST=127.0.0.1
REDIS_PORT=6379
```

Notes:

- If DATABASE_URL is set, DB_HOST/DB_PORT/DB_NAME/DB_USER/DB_PASSWORD are ignored.
- If REDIS_URL is set, REDIS_HOST/REDIS_PORT are ignored.

## Local Development

Prerequisites:

- Node.js 18+
- PostgreSQL running locally or hosted
- Redis running locally or hosted

### 1) Install dependencies

```bash
cd Backend
npm install

cd ../Frontend
npm install
```

### 2) Configure environment

Create and update the root .env file with your PostgreSQL and Redis connection values.

### 3) Run backend API

```bash
cd Backend
npm run dev:api
```

### 4) Run worker

In a second terminal:

```bash
cd Backend
npm run dev:worker
```

### 5) Run frontend

In a third terminal:

```bash
cd Frontend
npm run dev
```

## Production Commands

```bash
cd Backend
npm run build
npm run start:api
```

In a separate process:

```bash
cd Backend
npm run start:worker
```

## Scaling Notes

- Run multiple worker instances to increase throughput.
- Queue consumption is coordinated through Redis blocking operations.
- The system is designed for at-least-once processing semantics.

## Future Improvements

- multiple job types and typed payload validation
- priority queues and scheduled jobs
- richer monitoring and alerting
- admin actions for DLQ triage and replay

