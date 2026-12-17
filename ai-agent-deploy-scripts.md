# Why AI agents write bad deploy scripts, and what to use instead

[Русская версия](ru/ai-agent-deploy-scripts.md) · [All guides](README.md)

Asked to "deploy this", a coding agent often writes a `deploy.sh` that connects to the server over SSH and restarts the app. It works in the demo and leaves you without tests before release, a health check, a version history or a way back. The minimum replacement is a standard platform such as Coolify, a CI pipeline, and versioned database migrations.

We found no reliable statistics on how often this happens. The cause is easy to see: the agent has a terminal and SSH access, and a script is the shortest way to finish the task it was given.

## What the script usually looks like

This is an example of the problem. Do not use it.

```bash
ssh root@server "cd /app && git pull && npm install && npm run build \
  && npx drizzle-kit push --force && pm2 restart app"
```

| Line | What goes wrong |
| --- | --- |
| `ssh root@server` | The laptop and the agent hold full access to the server |
| `git pull` | Whatever is on the branch goes live, tested or not |
| `npm install` on the server | Installed versions can differ from the tested ones |
| `npm run build` on the server | The build competes with the live app for memory |
| `push --force` | The database changes without a reviewed file or confirmation |
| `pm2 restart` | Requests can fail, and nothing checks that the new version works |
| The whole script | If the connection drops halfway, the state is unknown |

The next agent session does not know the history of these decisions, so it adds another script for the next problem.

## Check your project in five minutes

- [ ] Can you say which commit is in production right now?
- [ ] Do failing tests stop a release?
- [ ] Can a person without your laptop release and roll back?
- [ ] Does the old version keep working if the new one fails to start?
- [ ] Is every database change stored as a file in Git?
- [ ] Is the agent unable to reach production directly?

Two or more "no" answers mean that the next release is a risk you cannot measure.

## The minimum standard

| Part | Job | Example |
| --- | --- | --- |
| Git | The only source of a release | Protected `main` branch |
| CI | Runs migrations on an empty database, tests and the build | GitHub Actions |
| Platform | Builds, checks health, switches versions, keeps old ones | Coolify, or a managed platform |
| Migrations | Change the database in recorded steps | Drizzle, Prisma, Django, Rails |
| Health check | Confirms that the new version can serve requests | `/healthz` |

Setup instructions: [Coolify with GitHub Actions](coolify-github-actions-deploy.md) and [database migrations](database-migrations-ai-agents.md).

## Coolify or a managed platform

Coolify is open source and runs on your own server. That also makes you responsible for updating the server and Coolify itself: the project regularly publishes [security advisories](https://github.com/coollabsio/coolify/security/advisories), including critical ones. Install updates and do not leave the admin panel open to everyone.

If nobody will maintain a server, choose a managed platform such as Vercel, Railway or Render. It costs more as you grow and removes most of that work. Kubernetes is unnecessary for a typical first product.

## When a script is fine

Scripts are a normal part of a pipeline. A script is acceptable when it is stored in Git, runs in CI, stops on the first error, can be repeated safely and verifies the result. The problem is a private script that replaces the whole release process.

## Prompt for your agent

```text
Do not write a deploy script and do not connect to the server over SSH.
Describe how this project is released now: every script, manual step,
secret and database command, with file names.
Then propose a move to CI plus our hosting platform. Requirements:
tests before release, health check, rollback to the previous version,
migrations as files in Git, no production credentials for the agent.
Do not change files until I approve the plan.
```

## When to get help

A new app without users can be moved by its owner. Get an engineer if the app has paying customers, if the production database was changed by hand, or if several services are released together. void0 sets this up within a [dedicated team from $2,100 per month](https://void0.dev/en/ai-engineer).
