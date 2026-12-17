# Database migrations with AI agents: use files, not direct changes

[Русская версия](ru/database-migrations-ai-agents.md) · [All guides](README.md)

Every change to a production database should be a migration file in Git, created with your ORM's migration tool, read by a person and applied by the release process. An agent that changes the database directly leaves no history, and the test and production databases drift apart.

## What agents do instead

| Action | Consequence |
| --- | --- |
| Run `ALTER TABLE` in production by hand | Nobody can reproduce the database |
| Use `drizzle-kit push` or `prisma db push` on production | No migration file to review or repeat |
| Edit a migration that was already applied | Databases with the same history have different structures |
| Rename a field and accept the generated SQL | The old column, with its data, may be dropped |
| Create tables when the app starts (`CREATE TABLE IF NOT EXISTS`) | Existing tables never receive new columns |

Direct `push` is useful for a prototype with disposable data. Drizzle's documentation also says that some teams use it in production. With real customer data we recommend files, because a person can read the change before it happens.

## Which commands to use

| Tool | During development | In production |
| --- | --- | --- |
| Drizzle | `drizzle-kit generate` | `drizzle-kit migrate` or the script below |
| Prisma | `prisma migrate dev` | `prisma migrate deploy` |
| Django | `makemigrations` | `migrate` |
| Rails | `rails generate migration` | `rails db:migrate` |

Never run `prisma migrate dev` against production: it is a development command and can ask to reset the database.

The ORM is a convenience. What matters is an ordered set of files and a table that records which were applied. Tools without an ORM, such as Flyway, provide the same.

## A migration script for Drizzle

It applies new files before the app starts, and only one container does so at a time. If a migration fails, the script exits with an error and the app does not start.

```js
import { drizzle } from 'drizzle-orm/node-postgres'
import { migrate } from 'drizzle-orm/node-postgres/migrator'
import pg from 'pg'

const client = new pg.Client({ connectionString: process.env.DATABASE_URL })
await client.connect()
try {
  // One migration process at a time, even if two containers start together
  await client.query('select pg_advisory_lock(727001)')
  await client.query("set lock_timeout = '5s'")
  await migrate(drizzle(client), { migrationsFolder: './drizzle' })
  console.log('migrations: up to date')
} finally {
  await client.end()
}
```

It needs the `drizzle-orm` and `pg` packages and the `drizzle` folder in the image. `lock_timeout` stops a migration that waits too long for a busy table, so it does not block all requests behind it.

## Change the structure without breaking the app

During a release the old and new versions work at the same time. A change therefore takes several releases. Example: `name` becomes `full_name`.

1. **Add.** Create the new column. The code writes to both columns and reads the old one.
2. **Copy.** Fill the new column for old rows. Split large tables into batches.
3. **Switch.** The code reads the new column and still writes to both.
4. **Remove.** When no running version uses the old column, stop writing to it, then drop it in a later release.

```sql
-- Release 1: add the new column, keep the old one
alter table customers add column full_name text;

-- Release 1, after the deploy: copy the data
update customers set full_name = name where full_name is null;
```

After step 1 you can return to the previous version of the app without touching the database.

## Read every migration before merging

- [ ] Is there a `DROP`, `TRUNCATE`, `DELETE` or a change of column type?
- [ ] Will the previous version of the app work after it?
- [ ] Does a new required column have a default value?
- [ ] How many rows does it touch, and was it tried on a copy of that size?
- [ ] Is a large index created with `CONCURRENTLY`, outside a transaction?
- [ ] Is there a fresh backup that has been restored at least once?

## If the database was already changed by hand

1. Make a backup.
2. Read the real structure with `drizzle-kit pull` or `prisma db pull`.
3. Compare it with the schema in the code.
4. Create the first migration from the real structure and mark it as applied in production without running it. For Prisma this is `prisma migrate resolve --applied`.
5. Rehearse all steps on a restored copy.

## Rules for the agent

```text
- Change the database only through new migration files.
- Never edit a migration that has been merged.
- Never run push, reset or manual SQL against a shared database.
- For a rename or removal, propose separate releases: add, copy, switch, remove.
- Show the generated SQL and explain what happens to existing data.
- You have no production credentials. Do not ask for them.
```

## When to get help

Get an engineer if production and code no longer match, if a table is too large to change quickly, or if the database contains payments. If data is already lost, start with the [recovery guide](ai-agent-deleted-production-database.md). void0 provides an [engineer with CTO supervision](https://void0.dev/en/ai-engineer), from $2,100 per month. Next step: [connect migrations to the release](coolify-github-actions-deploy.md).
