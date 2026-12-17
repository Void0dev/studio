# Observability for a small app: the minimum you need

[Русская версия](ru/observability-for-small-apps.md) · [All guides](README.md)

Many small products learn about failures from customers. To avoid that, you need five things: an external uptime check, error tracking, searchable logs, a few business checks and an alert that reaches a person. A dashboard can wait.

## Monitoring and observability

Monitoring answers questions you prepared in advance: is the site up, how many errors are there. Observability lets you investigate a question you did not expect: why did this customer's order fail yesterday at 14:05? For that, the app has to record what it did, for whom and in which version.

## Do you have the problem?

Pick one real customer action from yesterday and try to answer without adding new code:

- [ ] Did it succeed, and how long did it take?
- [ ] Which version of the app handled it?
- [ ] If it failed, what was the exact error?
- [ ] How many other customers had the same error?
- [ ] Who was notified, and when?

If the answers are missing, the app is blind regardless of how many charts it has.

## Why AI-built apps miss this

A request such as "add payments" describes successful behavior. Nobody asks for records of failures, so they are missing from the result. Typical traces in the code:

- `catch` writes to the console or returns an empty list, and the user sees "no data";
- the server answers 200 while the operation failed;
- logs have no user, request or version;
- logs live inside the container and disappear after a release;
- a background job stopped a week ago and nobody knows.

## The minimum, in order of value

| Step | What to set up | Question it answers |
| --- | --- | --- |
| 1 | External check of the site and `/healthz` every minute | Is it available to customers? |
| 2 | Error tracking in the browser and on the server | What breaks, for how many people, since which version? |
| 3 | [Structured logs](structured-logging-error-tracking.md) kept outside the container | What happened to this request? |
| 4 | A signal from every scheduled job after it succeeds | Did the backup and the invoices run? |
| 5 | Two or three business checks | Are orders and payments still coming in? |
| 6 | Traces between services | Where was the time spent? |

Step 6 can wait until you have several services or unexplained slowness. The external check must run outside your server: a monitor on the same machine goes down with it.

## Which alerts to create

Alert a person only when customers are affected and somebody can act.

| Alert | Starting threshold |
| --- | --- |
| Site unavailable | 2–3 failed checks in a row |
| Error share | Above 2% of requests for 5 minutes |
| Slow responses | 95th percentile above 2 seconds for 10 minutes |
| No successful payments | Longer than your usual longest gap |
| Scheduled job missing | No signal by the expected time |
| Disk | Above 80% |

These are starting values, not standards. With few requests, count errors instead of percentages. After two weeks, remove or change every alert that nobody acted on.

Google's SRE book recommends starting with [latency, traffic, errors and saturation](https://sre.google/sre-book/monitoring-distributed-systems/). The table covers three of them; add traffic as a chart.

## Which tools

For most small teams, one hosted error tracker, one uptime service and the logs of the hosting platform are enough. Coolify can [notify about deployments and server problems](https://coolify.io/docs/core/notifications/overview) and [forward logs](https://coolify.io/docs/core/observability/log-drains/overview) to an external service. Running Grafana, Loki, Tempo and Prometheus yourself gives more control and adds four systems that also need updates and storage.

## Prove that it works

- [ ] Trigger a test error in production. It appears in the tracker with the correct version.
- [ ] Stop the app in a test environment. The alert arrives on a phone.
- [ ] Skip one scheduled job. You learn about it.
- [ ] Find one customer action in the logs by its request ID.

An alert that was never tested may not exist.

## Prompt for your agent

```text
Review this repository for failures that nobody would notice.
Do not change files. Find: catch blocks that hide errors, responses with
status 200 after a failure, background jobs without a completion signal,
external calls without a timeout, log lines without a request ID.
For each: file and line, what the user sees, what the owner would see,
the smallest fix. Sort by harm to customers.
```

## When to get help

You can set up steps 1 and 2 yourself in a day. Get an engineer if failures are reported by customers more than once a month, if a failure costs money, or if several services depend on each other. void0 provides a [dedicated team from $2,100 per month](https://void0.dev/en/ai-engineer). If the product includes AI agents, continue with [AI agent observability](ai-agent-observability.md).
