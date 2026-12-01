# LocalImpact Command Reference

Run commands from the repository root unless a section says otherwise.

On Windows PowerShell, use `pnpm.cmd` if PowerShell blocks the `pnpm.ps1` script because of the execution policy. In other terminals, replace `pnpm.cmd` with `pnpm`.

## First-Time Setup

Requirements: a supported Node.js version (`20.19+`, `22.13+`, or `24+`), pnpm 10, and Docker with Compose.

```powershell
corepack enable
pnpm.cmd install --frozen-lockfile
Copy-Item .env.example .env
```

Check that the root `.env` has a `DATABASE_URL` matching the PostgreSQL credentials and port in the development Compose file.

## Run the App Locally

Start the development PostgreSQL database and apply its migrations:

```powershell
docker compose up -d postgres
pnpm.cmd db:migrate:deploy
```

Start the app and open <http://localhost:3000>:

```powershell
pnpm.cmd dev
```

Stop the development database without deleting its stored data:

```powershell
docker compose stop postgres
```

To stop the Compose services while keeping their data volume:

```powershell
docker compose down
```

## Tests

Run all unit tests and the PostgreSQL integration test:

```powershell
pnpm.cmd test
```

The database integration test uses a disposable PostgreSQL Testcontainer. Docker must be running.

Run Playwright end-to-end browser tests:

```powershell
pnpm.cmd --filter @localimpact/web exec playwright install chromium
pnpm.cmd test:e2e
```

`test:e2e` builds the web app, starts its separate test database using `docker-compose.e2e.yml`, runs the browser tests, and removes that test database when finished.

Run a single workspace's unit tests:

```powershell
pnpm.cmd --filter @localimpact/domain test
pnpm.cmd --filter @localimpact/application test
pnpm.cmd --filter @localimpact/infra test
pnpm.cmd --filter @localimpact/ui test
pnpm.cmd --filter @localimpact/web test
```

Run only the database integration test:

```powershell
pnpm.cmd --filter @localimpact/db test
```

Run Playwright directly after the web app and its workspace dependencies have been built:

```powershell
pnpm.cmd --filter @localimpact/web test:e2e
```

If an E2E run is interrupted and leaves its test database running, remove only that test Compose environment:

```powershell
docker compose -f docker-compose.e2e.yml down --volumes --remove-orphans
```

## Build and Quality Checks

```powershell
pnpm.cmd build
pnpm.cmd lint
pnpm.cmd lint:eslint
pnpm.cmd typecheck
pnpm.cmd dependency:check
```

- `build` builds workspace packages and the web app.
- `lint` runs each workspace's ESLint checks.
- `lint:eslint` runs ESLint directly across the repository.
- `typecheck` type-checks the workspace packages and web app.
- `dependency:check` checks the architecture's package boundaries and circular dependencies.

## Database and Prisma

Use the database specified by `DATABASE_URL` in the root `.env`:

```powershell
pnpm.cmd db:migrate:status
pnpm.cmd db:migrate:deploy
pnpm.cmd --filter @localimpact/db db:validate
pnpm.cmd --filter @localimpact/db db:generate
```

- `db:migrate:status` reports which migrations have been applied.
- `db:migrate:deploy` applies pending migrations.
- `db:validate` validates the Prisma schema.
- `db:generate` generates the Prisma client from the schema.

## Docker Compose Deployment

Create a separate production environment file from the example, then edit it with unique production values. Do not commit the production file or publish its secrets.

```powershell
Copy-Item deploy.env.example .env.production
```

Set `POSTGRES_PASSWORD`, a matching password in `DATABASE_URL`, a random `BETTER_AUTH_SECRET` of at least 32 characters, and the public HTTPS `BETTER_AUTH_URL`. URL-encode special characters in the database URL password.

Build and start PostgreSQL, migrations, and the web app:

```powershell
docker compose --env-file .env.production -f docker-compose.prod.yml up --build -d
```

Inspect status and logs:

```powershell
docker compose --env-file .env.production -f docker-compose.prod.yml ps
docker compose --env-file .env.production -f docker-compose.prod.yml logs -f web
docker compose --env-file .env.production -f docker-compose.prod.yml logs migrate
```

Stop the stack while preserving the database and uploaded-file volumes:

```powershell
docker compose --env-file .env.production -f docker-compose.prod.yml down
```

**Data warning:** do not add `--volumes`/`-v` to the production `down` command unless you intentionally want to permanently delete the production database and uploaded files.

The Compose stack does not provide TLS, backups, email delivery, or external object storage. Put a TLS-terminating reverse proxy in front of the web service before exposing it publicly.

## Continuous Integration

GitHub Actions runs the repository checks for pull requests and pushes to `main`. The local equivalents are:

```powershell
pnpm.cmd install --frozen-lockfile
pnpm.cmd dependency:check
pnpm.cmd lint
pnpm.cmd typecheck
pnpm.cmd build
pnpm.cmd test
pnpm.cmd --filter @localimpact/web exec playwright install chromium
pnpm.cmd test:e2e
```
