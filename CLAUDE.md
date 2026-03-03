# Agent B - Spatial Intelligence Platform

## Overview

Agent B is a three-tier web application for spatial intelligence, consisting of a React SPA frontend, an Express/TypeScript API backend, and a PostgreSQL database.

## Tech Stack

| Layer     | Technology                                      |
|-----------|-------------------------------------------------|
| Backend   | Node.js 20, Express, TypeScript, Prisma ORM     |
| Database  | PostgreSQL 16 (AWS RDS in production)           |
| Frontend  | React 18, TypeScript, Vite, TailwindCSS         |
| Auth      | JWT with refresh tokens                         |
| Storage   | Local `uploads/` directory (S3-ready)           |

## Architecture

Three-tier: **React SPA → Express API → PostgreSQL**

### Backend Modules

- `auth` — JWT authentication and refresh token management
- `projects` — Project management
- `sceneState` — Single source of truth for scene data
- `smartFill` — Smart content filling
- `aiDirector` — AI director logic
- `products` — Product catalog
- `boundingBoxes` — Spatial bounding box management
- `cameras` — Camera management (read-only, never modifies scene state)
- `lineage` — Lineage node tracking
- `quotations` — Quotation management
- `uploads` — File upload handling

### Core Invariants

- **Scene State** is the single source of truth — all reads and writes flow through it
- **Lineage nodes** are append-only — never delete a lineage node
- **Edit deltas** are append-only — undo operations create a reverse delta rather than removing the original
- **Camera changes** never modify scene state — cameras are read-only with respect to scene state

## Development Commands

```bash
# Backend
cd backend && npm run dev

# Frontend
cd frontend && npm run dev

# Database migrations
npx prisma migrate dev

# Database seeding
npx tsx prisma/seed.ts
```

## API Conventions

- **All primary keys** use UUIDs
- **Success response shape:**
  ```json
  { "success": true, "data": {}, "message": "..." }
  ```
- **Error response shape:**
  ```json
  { "success": false, "error": "...", "statusCode": 400 }
  ```
- **Every endpoint** must have Zod validation on request inputs

## UI / Style Conventions

- **Theme:** Dark mode only
  - Background: `#0f0f1a`
  - Accent: `#6c5ce7`
- **Font:** DM Sans
- **Component library:** TailwindCSS utility classes

## Key Rules for AI Assistants

1. Never delete lineage nodes — always append.
2. Never write to scene state from camera-related code paths.
3. Edit deltas are immutable after creation — implement undo as a new reverse delta.
4. Every new API endpoint must include Zod schema validation.
5. All new database entities must use UUID primary keys.
6. API responses must conform to the standard `{ success, data, message }` or `{ success, error, statusCode }` shape.
7. Keep backend modules isolated — cross-module imports should go through well-defined interfaces, not direct internal imports.
