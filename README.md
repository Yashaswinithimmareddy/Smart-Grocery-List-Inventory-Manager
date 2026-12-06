# Smart Grocery List & Inventory Manager

A modular, full-stack **Smart Grocery List & Inventory Manager** featuring a responsive Next.js PWA frontend, a NestJS + Prisma + PostgreSQL REST API, BullMQ + Redis scheduled digest jobs, and a FastAPI microservice for receipt OCR and barcode lookup.

![Smart Grocery App Output Preview](docs/output-preview.jpg)

## Architecture & Repository Layout

```text
├── apps/
│   ├── web/        # Next.js 15 + React 19 + Tailwind CSS + PWA (Service Worker + IndexedDB offline cache)
│   ├── api/        # NestJS REST API + Prisma ORM + JWT Auth + BullMQ Worker
│   └── ingest/     # FastAPI microservice (/ocr/receipt, /barcode/{code})
└── infra/
    └── docker-compose.yml  # Postgres 16, Redis 7, Ingest, API, Web
```

## Core Features

- **Auth & Shared Households (`/auth`, `/households`)**: JWT authentication (`bcryptjs` password hashing), multi-member household sharing, and owner role invites.
- **Inventory & Per-Lot Expiry (`/inventory`)**: Track multiple purchase lots per item with individual `expiryAt` dates, partial consumption (`consumedQty`), and expiry heat badges (expired, <=3 days, fresh, no expiry).
- **Smart Grocery Lists (`/list`)**: Checkable shopping lists, preferred store aisle grouping, offline IndexedDB fallback cache, and one-click restock suggestions from low stock or expiring items.
- **Recipes (`/recipes`)**: Store recipes with Markdown preparation steps and push missing ingredients straight to the household grocery list.
- **Price Tracker (`/prices`)**: Record store prices, view the last 5 price points per item with trend arrows (`↑` / `↓` / `→`), and configure preferred store aisles.
- **Receipt OCR & Barcode Lookup (`/import`, `/ocr/receipt`, `/barcode/{code}`)**: Upload receipts (`.txt` parsed directly; image/PDF stubbed via FastAPI) to automatically create inventory lots and price history entries.
- **Scheduled Jobs (`/jobs`)**: BullMQ daily 7:00 AM digest (`0 7 * * *`) computing expiry alerts, low-stock notices, and consumption totals, persisted to `Notification`.

## Quick Start (Docker Compose)

```bash
cp .env.example .env
docker compose -f infra/docker-compose.yml up --build
```

- **Web PWA**: http://localhost:3000
- **NestJS API**: http://localhost:3001/health
- **FastAPI Ingest Docs**: http://localhost:8000/docs

To seed sample demo data (`demo@pantry.local` / `password123`):

```bash
npm run prisma:seed
```

## Local Development (Without Docker)

### 1. Database & Redis
Ensure PostgreSQL and Redis are running locally, then copy `.env.example` to `.env` and `apps/api/.env`.

### 2. NestJS API (`apps/api`)
```bash
cd apps/api
npm install
npx prisma generate
npx prisma db push
npm run prisma:seed
npm run start:dev
```

### 3. FastAPI Ingest Service (`apps/ingest`)
```bash
cd apps/ingest
pip install -r requirements.txt
uvicorn app:app --reload --port 8000
```

### 4. Next.js PWA (`apps/web`)
```bash
cd apps/web
npm install
npm run dev
```

## Running Tests

- **API Jest + Supertest tests**:
  ```bash
  cd apps/api
  npm test
  ```
- **FastAPI Pytest**:
  ```bash
  cd apps/ingest
  pytest
  ```
- **Playwright E2E** (from `apps/web`):
  ```bash
  cd apps/web
  npx playwright test
  ```
