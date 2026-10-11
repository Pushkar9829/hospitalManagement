# Hospital Management System

Multi-tenant SaaS hospital management system for India.

- **Stack:** React + Tailwind (web), Node.js + Express + MongoDB (API), all JavaScript.
- **Hosting:** the web app on Vercel (`web/`), the API on Render (`api/`). Each folder is its own
  npm project and deploys on its own.

| Where                  | What                                                                                     |
| ---------------------- | ---------------------------------------------------------------------------------------- |
| `api/`                 | REST API, Socket.IO and the background worker ([README](api/README.md))                  |
| `api/packages/shared`  | Zod schemas, permissions, catalogue of screens and roles (the source copy)               |
| `api/docs/`            | Specification, module deep dives, UI/UX design, implementation plan                      |
| `web/`                 | Hospital staff web app (React, Tailwind)                                                 |
| `web/packages/ui`      | Tailwind design tokens and the component library                                         |
| `web/packages/i18n`    | English and Hindi translations                                                           |
| `web/packages/shared`  | Copy of `api/packages/shared`; refresh with `npm run sync:shared` in `web/`              |

## Local development

Needs MongoDB as a replica set (transactions) and Redis. The API reads `api/.env`
(copy `api/.env.example`).

```bash
cd api && npm install && npm run seed:dev && npm run dev     # API (PORT in .env)
cd web && npm install && npm run dev                         # web, proxies /api to HMS_API_URL
```

Open http://demo.localhost:5173 and sign in as `superadmin` (or `doctor`, `nurse`, `cashier` …)
with the password the seed prints.

## Checks (CI runs the same)

```bash
cd api && npm run format:check && npm run lint && npm test && npm run test:int
cd web && npm run format:check && npm run lint && npm test && npm run build
cd api && npm run catalog   # regenerate screens and role panels from docs/ui-design
```

## Deploying

- **API on Render:** New > Blueprint, Blueprint path `api/render.yaml` (web service plus a
  Key Value store for Redis). Enter `MONGODB_URI`, `JWT_PRIVATE_KEY`, `JWT_PUBLIC_KEY` and
  `DATA_ENCRYPTION_KEY` when asked. Files are kept in MongoDB (`STORAGE_DRIVER=mongo`) and the
  background jobs run inside the API (`RUN_WORKER=true`).
- **Web on Vercel:** import the repository with Root Directory `web`. `web/vercel.json`
  forwards `/api` and `/socket.io` to the Render service; change the address there if Render
  names the service differently.
- The MongoDB database needs a replica set (Atlas works) with room for about 170 collections.
