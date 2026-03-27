# Workspace

## Overview

pnpm workspace monorepo using TypeScript. Each package manages its own dependencies.
This workspace contains the **Ration Shop Transparency System** — a full-stack government ration shop management application.

## Stack

- **Monorepo tool**: pnpm workspaces
- **Node.js version**: 24
- **Package manager**: pnpm
- **TypeScript version**: 5.9
- **API framework**: Express 5
- **Database**: PostgreSQL + Drizzle ORM
- **Validation**: Zod (`zod/v4`), `drizzle-zod`
- **API codegen**: Orval (from OpenAPI spec)
- **Build**: esbuild (CJS bundle)
- **Frontend**: React + Vite + Tailwind CSS
- **Auth**: express-session (cookie-based sessions)

## Application: Ration Shop Transparency System

### Features
- **Admin Dashboard**: Stock data, distribution records, complaints, audit logs, fraud alerts, monthly reports, time slot management
- **Shop Owner Dashboard**: Update stock (Rice/Sugar/Wheat), record distributions, token management
- **Public Home**: Stock availability display, time slots, Tamil voice assistant (SpeechSynthesis)
- **Display Board**: Large-font TV-style public display, auto-refreshes every 5 seconds
- **Complaint System**: Public complaint submission, unique Complaint IDs, admin view
- **Token System**: Public token generation, shop owner can advance current token
- **Audit Log**: Tracks stock changes with old/new values
- **Fraud Detection**: Alerts when large stock reductions detected (>50kg threshold)
- **Monthly Reports**: Table showing total added, distributed, remaining per item

### Default Credentials
- **Admin**: username `admin` / password `admin123`
- **Shop Owner**: username `shop` / password `shop123`

### Sample Data
- Rice: 500kg total, 120kg distributed
- Sugar: 150kg total, 45kg distributed
- Wheat: 300kg total, 80kg distributed
- Time slots: Morning (9am-12pm), Afternoon (1pm-4pm), Evening (5pm-7pm)
- Current token: 5

## Structure

```text
artifacts-monorepo/
├── artifacts/
│   ├── api-server/         # Express API server (auth, stock, distribution, complaints, tokens, etc.)
│   └── ration-shop/        # React + Vite frontend (public home, display board, admin/shop dashboards)
├── lib/
│   ├── api-spec/           # OpenAPI spec + Orval codegen config
│   ├── api-client-react/   # Generated React Query hooks
│   ├── api-zod/            # Generated Zod schemas from OpenAPI
│   └── db/                 # Drizzle ORM schema + DB connection
│       └── src/schema/
│           ├── users.ts         # Admin and shop owner accounts
│           ├── stock.ts         # Rice/Sugar/Wheat stock items
│           ├── distributions.ts # Distribution records
│           ├── complaints.ts    # Complaint submissions
│           ├── tokens.ts        # Token numbers and status
│           ├── timeslots.ts     # Time slot assignments
│           └── audit.ts         # Audit logs and fraud alerts
```

## TypeScript & Composite Projects

Every package extends `tsconfig.base.json` which sets `composite: true`. The root `tsconfig.json` lists all packages as project references.

## Root Scripts

- `pnpm run build` — runs `typecheck` first, then recursively runs `build` in all packages that define it
- `pnpm run typecheck` — runs `tsc --build --emitDeclarationOnly` using project references

## Key API Routes

- `POST /api/auth/login` — login for admin or shop_owner
- `GET /api/stock` — public stock data
- `POST /api/stock/update` — shop owner updates stock
- `POST /api/distribution` — record distribution (auto-reduces stock)
- `POST /api/complaints` — public complaint submission
- `GET /api/complaints` — admin views complaints
- `GET/POST /api/tokens` — token system
- `POST /api/tokens/advance` — advance current token (shop owner)
- `GET/POST /api/timeslots` — time slot management
- `GET /api/audit` — admin audit logs
- `GET /api/reports/monthly` — monthly stock report
- `GET /api/alerts/fraud` — fraud detection alerts
