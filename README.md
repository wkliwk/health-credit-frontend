# Health Credit Frontend

Web client for Health Credit, a private health-document sharing service. Users encrypt documents in the browser, upload them, and create expiring share links. Recipients open a link, enter the decryption password they were given, and view the documents.

Stack: React 18, TypeScript, Vite, MUI, React Router, PWA (`vite-plugin-pwa`), Web Crypto API. It talks to the Health Credit backend API (separate repository, `health-credit-backend`).

## No real health data in this repo

This repository is public. Do not commit real health data, real documents, real lab results, personal information, or secrets anywhere in it, including code, tests, fixtures, screenshots, issues, and pull requests. Use obviously fake values (for example `user@example.com`) and generated placeholder files when you need sample input.

## Local setup

Requirements: Node.js 20 (the `Dockerfile` uses `node:20-alpine`) and a running backend API.

### Option A: Node directly

```bash
cp .env.local.example .env.local   # then set your own local value
npm install
npm run dev
```

Vite serves the app on its default port (5173).

### Option B: Docker Compose

```bash
docker compose up --build
```

This builds the `dev` target of the `Dockerfile` and serves the app on port 5173 with the source mounted for live reload. `docker-compose.yml` sets `VITE_API_URL` for the container.

## Environment variables

Names are taken from `.env.example` and `.env.local.example`. Set values in your own environment; never commit them.

| Name | Purpose |
|------|---------|
| `VITE_API_URL` | Base URL of the backend API. Read at build time by Vite and used as the prefix for all `/api/...` requests. |

## Scripts

These are the scripts defined in `package.json`.

| Command | What it does |
|---------|--------------|
| `npm run dev` | Start the Vite dev server |
| `npm run build` | Type-check (`tsc -b`) and build for production |
| `npm run build:check` | Same as `build`; intended as a pre-push check |
| `npm run preview` | Serve the production build locally |
| `npm run lint` | ESLint (zero warnings allowed) |
| `npm run lint:fix` | ESLint with auto-fix |
| `npm run format` | Prettier on `src/` |

No test script is defined in `package.json`.

## Deploy

- `vercel.json` rewrites all routes to `/index.html` (single-page app), and `CLAUDE.md` states the app deploys to Vercel on push to `main`. Changes go through pull requests; do not deploy from a local machine.
- The `Dockerfile` also has a production target that builds the app (taking `VITE_API_URL` as a build argument) and serves it with nginx using `nginx.conf` (SPA fallback, long-lived caching for `/assets/`, no caching for `index.html`).

## Privacy note

What the code does, based on `src/`:

- Encryption: when a user uploads a document, the browser encrypts it before sending it (`src/services/crypto.ts`: AES-GCM with a key derived from a user-chosen password via PBKDF2). The salt and IV are sent to the backend alongside the encrypted file. The password is entered in the form and is not sent to the API by the upload code.
- Decryption: on a shared link, the recipient enters the password and the browser decrypts the document locally (`src/pages/SharedView.tsx`).
- Browser storage (`localStorage`): the auth token, an onboarding-seen flag, and an install-banner dismissal timestamp.
- Server-side storage, retention, logging, and backups are handled by the backend and hosting providers and are UNVERIFIED from this repository.
- Whether the backend and hosting enforce HTTPS and how long data is retained are UNVERIFIED from this repository.

## License

No license has been chosen yet. Until one is added, all rights are reserved by default. This is not an open-source project at this time.
