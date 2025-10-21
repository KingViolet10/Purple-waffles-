# Bryte — Website + Mobile App

Repository purpose
This repository will contain a monorepo for the Bryte company app and website:
- apps/web — Next.js + TypeScript website for marketing + web dashboard
- apps/mobile — Expo (React Native) + TypeScript mobile app
- packages/ui — shared React components and design tokens
- packages/backend — self-hosted Node.js + TypeScript backend (Express), PostgreSQL (Docker-ready)

Chosen initial stack (based on your answers)
- Web: Next.js + TypeScript + Tailwind CSS (for dashboard + future marketing pages)
- Mobile: Expo (React Native) + TypeScript (fast developer flow, single codebase for iOS/Android)
- Backend: Self-hosted Node.js + TypeScript (Express) + PostgreSQL (Docker)
- ORM: Prisma
- Monorepo: pnpm workspaces
- Auth: Email/password + Google + Apple (backend endpoints will handle social auth)
- CI/CD: GitHub Actions (build/test) + Render for initial deployment
- Containerization: Dockerfile + docker-compose for local dev

MVP features
- Auth: sign up / sign in (email + social) available from web & mobile
- Web dashboard: profile page and basic data listing
- Mobile app: same basic flows as web (profile + list)
- Shared UI: a small shared Button and Input component to ensure consistent design
- Backend: auth endpoints, user model, and a simple REST API for the dashboard data

Local development (once scaffolded)
1. Install pnpm and Node 18+:
   - npm i -g pnpm
2. Install dependencies:
   - pnpm install
3. Run the web app:
   - pnpm --filter @bryte/web dev
4. Run the mobile app:
   - pnpm --filter @bryte/mobile start
5. Run the backend:
   - pnpm --filter @bryte/backend dev
6. Optional: bring up local Postgres with docker-compose:
   - docker compose up -d

What I did in this commit
- Added initial monorepo scaffolding files: root package.json, README, .gitignore, docker-compose, minimal package stubs for apps and packages, backend starter with Dockerfile and Prisma schema, and a CI template.

Next steps
- Configure Render deployment (I will add a sample Render service file in the next PR)
- Add environment secret values for social auth (Google/Apple) and DB connection
- Implement auth endpoints and connect web + mobile to the backend