# Vibe-coded app is slow: how to find the cause

[Русская версия](ru/slow-vibe-coded-app.md) · [All guides](README.md)

An app that was fast in testing and slows down with real data most often loads too many rows, sends a separate query for each row, or lacks a database index. Measure first: a larger server will not fix a page that makes 200 queries.

## Find the slow part in ten minutes

Open the slow page, then the browser developer tools, the Network tab, and reload.

| What you see | Where to look |
| --- | --- |
| Dozens of similar requests | The page asks for each row separately |
| One request takes seconds | A database query or an external service |
| One response weighs megabytes | All rows or columns are loaded at once |
| Requests are fast, the page freezes | Browser code or very large lists |
| Only the first visit after a pause is slow | The server or database was asleep |
| Everything is slow at peak hours | Connection or plan limits |

## Check the database

The queries are for PostgreSQL, including Supabase. They only read statistics.

Queries that take the most total time, if the `pg_stat_statements` extension is enabled:

```sql
select calls,
       round(mean_exec_time::numeric, 1) as avg_ms,
       round(total_exec_time::numeric) as total_ms,
       left(query, 120) as query
from pg_stat_statements
order by total_exec_time desc
limit 10;
```

A fast query with a huge number of calls points to row-by-row loading. A slow query with few calls points to a missing index or too much data.

Tables that are often read in full:

```sql
select relname as table_name, seq_scan, idx_scan, n_live_tup as approx_rows
from pg_stat_user_tables
where n_live_tup > 10000
order by seq_scan desc
limit 10;
```

A full read is normal for small tables and for reports. It is suspicious on a large table that serves an ordinary page.

## Four common fixes

**1. Load pages, not everything.** Request 20–50 rows and only the columns shown on the screen.

**2. Replace row-by-row requests.** Load related records in one query with a join or a list of identifiers.

**3. Add an index for a real query.** For a list of one user's orders, newest first:

```sql
create index concurrently orders_user_created_idx
on public.orders (user_id, created_at desc);
```

`concurrently` avoids blocking writes and cannot run inside a transaction. If your SQL editor reports that error, run the command through `psql`. Each index slows down writes a little, so add them for measured queries.

**4. Move slow work out of the page.** Emails, reports and AI calls should run in the background and show progress.

## Prompt for the agent

```text
The page [address] is slow. Do not edit files yet.
1. List every database query and external request it makes, with counts.
2. Find queries inside loops, queries without a limit and unused columns.
3. Propose one change with the largest expected effect and how to measure it.
```

Measure the same page with the same data before and after. Keep the change if the number improved and the [main flow tests](fix-vibe-coded-app.md) pass.

## When to get help

A larger plan is reasonable when the queries are already efficient and the limits are still reached. Bring in an engineer if the page stays slow after these fixes, if results are sometimes wrong under load, or if the database structure has to change while customers use the app.

void0 takes such work in the [dedicated team](https://void0.dev/en/ai-engineer) format, from $2,100 per month. To prepare, collect the slow page, its measurements and the expected number of users in the [handover document](developer-handover-template.md).
