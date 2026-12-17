# Structured logging and error tracking: what to record

[Русская версия](ru/structured-logging-error-tracking.md) · [All guides](README.md)

Write each log entry as one JSON object with an event name, request ID, version and result. Report unexpected errors to a tracker, and never hide them in an empty `catch`. With that you can follow one customer's request and see which release broke it.

## The main mistake: hiding the failure

```js
// The customer sees an empty list. Nobody learns that the database is down.
async function getOrders(userId) {
  try {
    return await db.orders.findMany({ where: { userId } })
  } catch (error) {
    console.log('error', error)
    return []
  }
}
```

An empty list and a failed query are different results. Let the error reach one common handler, which records it, answers 500 and gives the customer a request ID. Catch an error earlier only when the code can do something useful: retry, use another source or explain the problem.

## A small logger

It works in Node.js without additional packages. In a larger project use a ready library such as `pino` with the same fields.

```js
import { AsyncLocalStorage } from 'node:async_hooks'

export const requestContext = new AsyncLocalStorage()
const SECRET = /^(password|token|secret|authorization|cookie|api_?key)$/i

export function log(level, event, { error, ...fields } = {}) {
  const entry = {
    time: new Date().toISOString(),
    level,
    event,
    release: process.env.SOURCE_COMMIT ?? 'unknown',
    ...requestContext.getStore(),
    ...fields,
  }
  if (error) {
    entry.error = { name: error.name, message: error.message, stack: error.stack }
  }
  console.log(
    JSON.stringify(entry, (key, value) => (SECRET.test(key) ? '[redacted]' : value)),
  )
}
```

Use it like this:

```js
log('info', 'order.paid', { orderId, amount })
log('error', 'payment.failed', { orderId, error })
```

The request ID is added automatically to everything that happens inside the request. The [example server](coolify-github-actions-deploy.md) shows how to create it. Redaction works by field name and does not find a password inside a text message, so do not log whole requests.

## What to record

| Field | Why |
| --- | --- |
| `time`, `level`, `event` | Search and counting. Keep event names constant |
| `requestId` | Connects all entries of one request |
| `release` | Shows which version started the errors |
| `userId` | Shows who is affected. Use an internal ID, not an email |
| `ms`, `status` | Shows slow and failed operations |
| `error.name`, `error.stack` | Leads to the line of code |

Record the start and result of payments, access changes, external calls and background jobs. Do not record passwords, keys, card data, complete request bodies or documents.

## Levels

| Level | Meaning | Who reacts |
| --- | --- | --- |
| `error` | An operation failed and needs attention | A person |
| `warn` | The app coped, for example after a retry | Review weekly |
| `info` | A business event or finished request | Nobody |
| `debug` | Development details | Off in production |

A wrong password is `info`: it is expected. If expected events are written as errors, real errors are lost among them.

## Error tracking

Logs keep the sequence of events. A tracker such as Sentry, or its open-source alternatives, groups identical errors, counts affected users and shows the first version with the error.

- [ ] Both the browser and the server are connected.
- [ ] Each error carries the version, the same commit hash as in the logs.
- [ ] Source maps are uploaded, so the stack shows your code. They are not public.
- [ ] Personal data is not sent by default.
- [ ] A new type of error creates a notification; every repeat does not.
- [ ] Background jobs and webhooks are covered, along with pages.

## Keep the logs

Container logs can disappear when the container is replaced. Send them to separate storage, set a retention period and a size limit, and restrict access. Logs with user IDs are personal data in many countries, so include them in your privacy rules.

## Prompt for your agent

```text
Introduce structured logging with our logger. Work on one module at a time.
1. List the catch blocks and say for each: handle, pass on, or remove.
2. Add events for the start and result of payments, access changes,
   external calls and background jobs.
3. Do not log passwords, tokens, emails or whole request bodies.
4. Add a test: a failed database call returns 500, not an empty result,
   and writes one error entry with a request ID.
```

## When to get help

Get an engineer if errors appear in several services at once, if personal data has already reached the logs, or if nobody can reproduce a failure. void0 provides a [dedicated team from $2,100 per month](https://void0.dev/en/ai-engineer). The overall plan is in [observability for a small app](observability-for-small-apps.md).
