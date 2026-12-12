# FullStack backend

NestJS + Prisma + PostgreSQL API with JWT authentication.

- **Live API:** https://fullstack-backend-is7q.onrender.com (docs at `/docs`)
- **Frontend:** https://github.com/PramakantKodamsingh/fullstack-frontend

## Getting started

You need **Git** and **Docker Desktop**. To run the backend outside Docker (option A below), you also need **Node.js 20** and pnpm (`corepack enable` installs the right version).

```bash
git clone git@github.com:PramakantKodamsingh/fullstack-backend.git
cd fullstack-backend
cp .env.example .env
```

In `.env`, set `JWT_SECRET` to a random value:

```bash
node -e "console.log(require('crypto').randomBytes(48).toString('hex'))"
```

Then pick one way to run it.

### A. Database in Docker, backend on your machine (fastest reloads)

```bash
docker compose up -d                 # PostgreSQL on localhost:5433
pnpm install
pnpm exec prisma generate
pnpm exec prisma migrate deploy
pnpm start:dev                       # http://localhost:3001
```

### B. Everything in Docker (only Docker needed)

```bash
docker compose --profile dev up      # http://localhost:3001, reloads when you save a file
```

The first start installs packages inside the container and takes a few minutes.

### C. The production image (what gets deployed)

```bash
docker compose --profile prod up --build    # http://localhost:3006
```

Check it works: `http://localhost:3001/health` (or `:3006`) returns `{"status":"ok","database":"connected"}`. API docs are at `/docs`.

## Tests

The database from `docker compose up -d` must be running for e2e tests.

```bash
pnpm test          # unit tests, no database needed
pnpm test:e2e      # end-to-end tests against the fullstack_test database (wiped between tests)
pnpm test:cov      # unit tests with a coverage report
pnpm lint
```

## Database

| Command | Does |
|---|---|
| `pnpm exec prisma migrate dev --name <change>` | create a migration after editing `prisma/schema.prisma` |
| `pnpm exec prisma migrate deploy` | apply pending migrations |
| `docker compose down` | stop the containers (data is kept) |
| `docker compose down -v` | stop them and **delete all local data** |

Connect with a database tool at `localhost:5433`, user `postgres`, password `root`, database `fullstack_dev`.

## Environment variables

| Variable | Used for |
|---|---|
| `DATABASE_URL` | PostgreSQL connection |
| `JWT_SECRET` | signing login tokens |
| `PORT` | port the API listens on (default 3001) |
| `FRONTEND_URL` | the browser origin allowed to call the API (CORS) |
| `PUBLIC_API_URL` | the API's public address, shown in Swagger (optional) |

## Deployment

Pull requests run lint, unit and e2e tests and a build in GitHub Actions. Merging into `main` deploys to Render, which runs migrations on start against the Neon database.
