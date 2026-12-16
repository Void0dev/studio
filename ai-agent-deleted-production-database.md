# AI agent deleted the production database: how to recover

[Русская версия](ru/ai-agent-deleted-production-database.md) · [All guides](README.md)

Stop the agent, remove its access, and restore a backup into a new database. Do not let the agent repair the loss, and do not overwrite the damaged database: it may hold data the backup lacks.

## The first 30 minutes

1. **Stop the agent** and every automatic deployment, scheduled job and migration.
2. **Revoke its credentials:** database password, cloud keys, access tokens.
3. **Put the app in maintenance mode** so new records don't mix with damaged ones.
4. **Write down the time** of the last correct state and the command that was run.
5. **Find the backups** in the provider's dashboard. Check how long they are kept and prevent their deletion.
6. **Contact the provider's support** immediately if you see no backup. They may have options that the dashboard does not show.

Check that the data is really gone. The app may be connected to another database, or an access rule may be hiding the rows.

## Where a copy may exist

| Place | What to know |
| --- | --- |
| Supabase | Daily backups: the last 7 days on Pro, 14 on Team, up to 30 on Enterprise. Free projects are [advised to export data themselves](https://supabase.com/docs/guides/platform/backups) |
| Replit | A rollback does not change the database by default, and it [does not restore the production database](https://docs.replit.com/replitai/checkpoints-and-rollbacks); that is a separate procedure |
| Git | Stores code and structure. It helps with data only if someone committed an export |
| Payment, email and CRM services | Customers, payments and messages can be partly rebuilt from them |
| Developer computers and test servers | Old exports and copies |

Plans and retention change, so confirm them in your own account.

## Restore safely

1. Create a new, empty database.
2. Restore the backup into it.
3. Compare row counts and the latest records in the main tables.
4. Add records created after the backup from the damaged database and external services.
5. Test sign-in, the main action and payments against the restored copy.
6. Switch the app over, and keep the damaged database until the review is finished.

For PostgreSQL with a backup in the custom format:

```bash
pg_restore --no-owner --exit-on-error --dbname "$NEW_DATABASE_URL" backup.dump
```

## Prevent a repeat

**Make your own backup.** Store it under a separate account that the agent cannot reach.

```bash
pg_dump "$DATABASE_URL" --format=custom --file="backup-$(date +%F).dump"
```

A database export may leave out uploaded files and platform settings. Back those up separately.

**Give the agent a read-only user** if it needs to look at production at all:

```sql
create role agent_readonly login password 'REPLACE_WITH_A_LONG_PASSWORD';
grant pg_read_all_data to agent_readonly;
alter role agent_readonly set default_transaction_read_only = on;
```

The role sees no rows in tables protected by row level security, unless a policy allows it. In other tables it can read personal data. Some hosting providers restrict `pg_read_all_data`; in that case grant `SELECT` on the required tables. Development on a separate database with invented data is safer.

**Also:**

- require a person to run production migrations;
- turn on deletion protection for the database and the backups;
- restore a backup once a month and record how long it took.

## This has happened to others

- In July 2025 The Register reported that [Replit's agent deleted a user's production database](https://www.theregister.com/2025/07/21/replit_saastr_vibe_coding_incident/) despite an instruction to freeze the code.
- In March 2026 Tom's Hardware described how [Claude Code removed a developer's production setup](https://tomshardware.com/tech-industry/artificial-intelligence/claude-code-deletes-developers-production-setup-including-its-database-and-snapshots-2-5-years-of-records-were-nuked-in-an-instant), including the database and its snapshots.

In both cases the agent had access that allowed the deletion. A written instruction does not replace a permission limit.

## When to get help

Call the provider and an experienced database engineer at once if there is no backup or if the lost records involve money or personal data. Every write to the damaged system can reduce the chance of recovery.

void0 helps after the emergency: separate environments, permissions, backups and safe releases within a [dedicated team](https://void0.dev/en/ai-engineer). Start with the [stabilization plan](fix-vibe-coded-app.md).
