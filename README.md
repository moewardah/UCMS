# UCMS: University Club Management System

A full-stack web app for running university clubs and their events, with separate dashboards for admins, club organizers and students.

## Features

- **Role-based access:** `ADMIN`, `ORGANIZER` and `STUDENT`, each with its own dashboard
- **Admins** create, manage and deactivate users
- **Organizers** create and manage clubs and their members
- **Students** browse clubs and see the clubs they belong to
- **Events** belong to a club and go through a `PENDING` → `PUBLISHED` / `REJECTED` review flow

## Architecture

An npm workspaces monorepo:

| Package | What it is |
| :-- | :-- |
| `client/` | React 19 + TypeScript SPA (Vite, Tailwind CSS v4, TanStack Query, React Router, React Hook Form) |
| `server/` | Express 5 REST API (TypeScript, Prisma ORM over PostgreSQL) |
| `shared/` | Zod schemas used by **both** the client (form validation) and the server (request validation), so the rules live in one place |

Some details worth noting:

- **Auth:** JWT stored in an `httpOnly`, `SameSite=lax` cookie, with bcrypt password hashing. The client never touches the token; `GET /api/me` is the single source of truth for the current user.
- **Route protection** runs in React Router *loaders* that share the TanStack Query cache with components, so guards and pages never disagree about who is logged in.
- **Server pipeline:** `validateSchema(zod)` → `requireAuth` → `requireRoles` / `requireClubManager` → controller. Controllers throw `AppError`, and one error middleware formats every response.
- **Feature folders** on both sides (`auth`, `users`, `clubs`, `me`).

## Run locally

Requires Node.js and a PostgreSQL database.

```bash
npm install

# server/.env
#   DATABASE_URL=postgresql://user:pass@localhost:5432/ucms
#   JWT_SECRET=change_me
# client/.env
#   VITE_API_URL=http://localhost:3003

cd server && npx prisma migrate dev && cd ..

npm run dev --workspace=server   # API on :3003
npm run dev --workspace=client   # app on :5003
```
