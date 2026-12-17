# Coolify и GitHub Actions: минимальная настройка CI/CD

[English version](../coolify-github-actions-deploy.md) · [Все руководства](README.md)

GitHub Actions проверяет код и просит Coolify его выложить. Coolify собирает приложение, ждёт проверку состояния и переключает трафик. Конвейер завершается успешно, только когда отвечает новая версия.

В примере Node.js и PostgreSQL. Для других технологий порядок тот же.

## Как проходит релиз

1. Изменение попадает в `main`.
2. CI создаёт пустую базу, применяет все миграции, запускает тесты и сборку.
3. CI вызывает вебхук деплоя Coolify.
4. Coolify собирает образ и запускает новый контейнер рядом со старым.
5. Новый контейнер применяет миграции и запускает приложение.
6. Проверка состояния проходит, Coolify переводит трафик и останавливает старый контейнер.
7. CI видит новый коммит в `/healthz`.

## 1. Подготовьте Coolify

- Создайте приложение из репозитория Git с Dockerfile, Nixpacks или Railpack.
- Отключите деплой при пуше. Его будет запускать CI после проверок.
- Укажите путь проверки состояния `/healthz`. Для неё в образе нужен `curl` или `wget`.
- Задайте команду запуска `node migrate.mjs && exec node server.mjs`, подставив свой файл сервера. В Dockerfile: `CMD ["sh", "-c", "node migrate.mjs && exec node server.mjs"]`.
- Создайте API-токен только с правом Deploy и скопируйте адрес вебхука деплоя.
- Настройте расписание резервных копий базы и храните копию вне сервера.

В GitHub добавьте секреты `COOLIFY_WEBHOOK` и `COOLIFY_TOKEN`. Файл `migrate.mjs` есть в [руководстве по миграциям](database-migrations-ai-agents.md).

## 2. Добавьте конвейер

Сохраните как `.github/workflows/deploy.yml` и замените адрес приложения.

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

Coolify выкладывает последний коммит ветки. Если два изменения влиты почти одновременно, проверка первого может упасть, потому что уже работает второе. Защитите `main`, чтобы туда попадали только проверенные изменения.

## 3. Сообщайте работающую версию

Coolify передаёт контейнеру хеш коммита в `SOURCE_COMMIT`. Приложение возвращает его в проверке состояния. Этот сервер также пишет логи запросов и останавливается, не обрывая их:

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

Файл `logger.mjs` есть в [руководстве по логам](structured-logging-error-tracking.md). Проверка, которая всегда отвечает 200, доказывает только то, что процесс существует. Эта проверяет и базу, поэтому при отказе базы приложение выводится из-под трафика. Если ваше приложение умеет работать без базы, уберите этот запрос.

## Ловушки

| Ловушка | Результат | Исправление |
| --- | --- | --- |
| Миграции в команде pre-deployment Coolify | Она [выполняется в старом контейнере](https://coolify.io/docs/applications/configuration/general), где новых файлов миграций ещё нет | Запускайте миграции при старте нового контейнера |
| Нет проверки состояния | Coolify считает запущенный контейнер готовым | Настройте `/healthz` |
| Порт открыт на хосте или задано постоянное имя контейнера | [Старый контейнер останавливается первым](https://coolify.io/docs/applications/deployments/rolling-updates), возникает простой | Направляйте трафик через прокси Coolify |
| Приложение на Docker Compose | Плавное обновление не поддерживается | Приложение из одного контейнера или короткий простой |
| Откат после миграции | [Откат не возвращает базу](https://coolify.io/docs/applications/deployments/rollbacks) | Каждая миграция совместима с прошлой версией |

Даже при плавном обновлении Coolify не гарантирует нулевой простой: приложение должно корректно останавливаться, а обе версии — работать одновременно.

## Проверьте до того, как понадобится

- [ ] Откройте pull request с падающим тестом. Деплой не запускается.
- [ ] На тестовой среде выпустите версию, которая не стартует. Старая продолжает отвечать.
- [ ] Откатитесь на прошлый образ в Coolify и запишите, сколько это заняло.
- [ ] Восстановите копию базы в отдельную базу.

## Когда нужна помощь

Инженер нужен, если релиз включает несколько зависимых сервисов, простой стоит денег или вам достался сервер, в котором никто не разбирается. void0 настраивает и сопровождает такие конвейеры в формате [выделенной команды от $2 100 в месяц](https://void0.dev/ru/ai-engineer). О причинах такой схемы — в руководстве [о скриптах деплоя](ai-agent-deploy-scripts.md).
