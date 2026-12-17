# Coolify and GitHub Actions: a minimal CI/CD setup

[Русская версия](ru/coolify-github-actions-deploy.md) · [All guides](README.md)

GitHub Actions checks the code, then asks Coolify to deploy it. Coolify builds the app, waits for the health check and switches traffic. The workflow finishes successfully only when the new version answers.

The example uses Node.js and PostgreSQL. The order is the same for other stacks.

## How a release goes

1. A change is merged into `main`.
2. CI creates an empty database, applies all migrations, runs the tests and the build.
3. CI calls the Coolify deploy webhook.
4. Coolify builds the image and starts a new container next to the old one.
5. The new container applies migrations and starts the app.
6. The health check passes, Coolify moves traffic and stops the old container.
7. CI sees the new commit in `/healthz`.

## 1. Prepare Coolify

- Create an application from your Git repository with a Dockerfile, Nixpacks or Railpack.
- Turn off deployment on push. CI will start deployments after the checks.
- Set the health check path to `/healthz`. The image needs `curl` or `wget` for it.
- Set the start command to `node migrate.mjs && exec node server.mjs`, with your own server file. In a Dockerfile use `CMD ["sh", "-c", "node migrate.mjs && exec node server.mjs"]`.
- Create an API token with the Deploy permission only, and copy the deploy webhook URL.
- Schedule database backups and store a copy outside the server.

In GitHub, add `COOLIFY_WEBHOOK` and `COOLIFY_TOKEN` as secrets. The file `migrate.mjs` is in the [migrations guide](database-migrations-ai-agents.md).

## 2. Add the workflow

Save as `.github/workflows/deploy.yml` and replace the app address.

```yaml
name: Check and deploy

on:
  pull_request:
  push:
    branches: [main]

permissions:
  contents: read

jobs:
  check:
    runs-on: ubuntu-latest
    services:
      postgres:
        image: postgres:16
        env:
          POSTGRES_PASSWORD: test
        ports: ['5432:5432']
        options: >-
          --health-cmd pg_isready
          --health-interval 5s
          --health-retries 10
    env:
      DATABASE_URL: postgres://postgres:test@localhost:5432/postgres
    steps:
      - uses: actions/checkout@v7
      - uses: actions/setup-node@v7
        with:
          node-version: 24
          cache: npm
      - run: npm ci
      - run: node migrate.mjs
      - run: npm test
      - run: npm run build

  deploy:
    needs: check
    if: github.event_name == 'push'
    runs-on: ubuntu-latest
    environment: production
    concurrency:
      group: production
      cancel-in-progress: false
    steps:
      - name: Ask Coolify to deploy
        env:
          COOLIFY_WEBHOOK: ${{ secrets.COOLIFY_WEBHOOK }}
          COOLIFY_TOKEN: ${{ secrets.COOLIFY_TOKEN }}
        run: |
          curl --fail --request POST "$COOLIFY_WEBHOOK" \
            --header "Authorization: Bearer $COOLIFY_TOKEN"
      - name: Wait until the new version answers
        env:
          APP_URL: https://app.example.com
        run: |
          for attempt in $(seq 1 60); do
            if curl -fsS -m 5 "$APP_URL/healthz" | grep -q "$GITHUB_SHA"; then
              echo "Version $GITHUB_SHA is live"
              exit 0
            fi
            sleep 10
          done
          echo "Version $GITHUB_SHA did not go live in 10 minutes"
          exit 1
```

Coolify deploys the latest commit of the branch. If two changes are merged in quick succession, the check for the first one may fail because the second is already live. Protect `main` so that only checked changes reach it.

## 3. Report the running version

Coolify gives the running container the commit hash in `SOURCE_COMMIT`. The app returns it in the health check. This server also logs requests and stops without dropping them:

```js
import http from 'node:http'
import { randomUUID } from 'node:crypto'
import pg from 'pg'
import { log, requestContext } from './logger.mjs'

const db = new pg.Pool({
  connectionString: process.env.DATABASE_URL,
  connectionTimeoutMillis: 2000,
})
db.on('error', (error) => log('error', 'db.pool_failed', { error }))

async function handle(req, res) {
  if (req.url === '/healthz') {
    await db.query('select 1')
    res.end(JSON.stringify({ ok: true, release: process.env.SOURCE_COMMIT }))
    return
  }
  // your routes go here
  res.statusCode = 404
  res.end('Not found')
}

const server = http.createServer((req, res) => {
  const requestId = randomUUID()
  const started = performance.now()
  res.setHeader('x-request-id', requestId)
  requestContext.run({ requestId }, async () => {
    try {
      await handle(req, res)
    } catch (error) {
      log('error', 'request.failed', { error })
      if (!res.headersSent) res.statusCode = 500
      res.end(JSON.stringify({ error: 'Internal error', requestId }))
    }
    log('info', 'request.finished', {
      method: req.method,
      path: req.url.split('?')[0],
      status: res.statusCode,
      ms: Math.round(performance.now() - started),
    })
  })
})

server.listen(process.env.PORT ?? 3000)

process.on('SIGTERM', () => {
  log('info', 'server.stopping')
  server.close(async () => {
    await db.end()
    process.exit(0)
  })
})
```

The `logger.mjs` file is in the [logging guide](structured-logging-error-tracking.md). A health check that always returns 200 proves only that the process exists. This one also checks the database, so a database outage takes the app out of rotation. If your app can work without the database, remove that query.

## Traps

| Trap | Result | Fix |
| --- | --- | --- |
| Migrations in Coolify's pre-deployment command | It [runs in the old container](https://coolify.io/docs/applications/configuration/general), where the new migration files do not exist yet | Run migrations when the new container starts |
| No health check | Coolify treats a started container as ready | Configure `/healthz` |
| Port published on the host, or a fixed container name | [The old container stops first](https://coolify.io/docs/applications/deployments/rolling-updates), so there is downtime | Route through the Coolify proxy |
| Docker Compose application | Rolling updates are not supported | Use a single-container application, or accept a short downtime |
| Rollback after a migration | [Rollback does not reverse the database](https://coolify.io/docs/applications/deployments/rollbacks) | Keep every migration compatible with the previous version |

Even with a rolling update, Coolify does not guarantee zero downtime: the app has to stop gracefully and both versions must work at the same time.

## Test it before you need it

- [ ] Open a pull request with a failing test. The deploy job does not run.
- [ ] Release a version that fails to start, on a test environment. The old version keeps answering.
- [ ] Roll back to the previous image in Coolify and note how long it takes.
- [ ] Restore a database backup into a separate database.

## When to get help

Get an engineer if the release includes several dependent services, downtime costs money, or you have inherited a server nobody understands. void0 builds and maintains such pipelines within a [dedicated team from $2,100 per month](https://void0.dev/en/ai-engineer). For the reasons behind this setup, see [why deploy scripts fail](ai-agent-deploy-scripts.md).
