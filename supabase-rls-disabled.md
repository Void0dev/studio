# Supabase RLS disabled: how to check and fix it

[Русская версия](ru/supabase-rls-disabled.md) · [All guides](README.md)

If row level security (RLS) is disabled on a table exposed through the Supabase API, anyone with the public key may be able to read or change it, depending on the table grants. The public key is visible in the browser by design, so the protection is in RLS and grants.

## 1. Find tables without RLS

Run in the SQL Editor. The query only reads system tables.

```sql
select c.relname as table_name,
       c.relrowsecurity as rls_enabled,
       count(p.polname) as policies
from pg_class c
join pg_namespace n on n.oid = c.relnamespace
left join pg_policy p on p.polrelid = c.oid
where n.nspname = 'public' and c.relkind in ('r', 'p')
group by c.relname, c.relrowsecurity
order by c.relrowsecurity, c.relname;
```

| Result | Meaning |
| --- | --- |
| `rls_enabled` is false | Grants alone decide who has access. Check this table first |
| true, 0 policies | Public API roles get no rows. The app may look empty |
| true, 1 or more policies | Read the policies: they may still allow everything |

If your API exposes schemas other than `public`, repeat the query for them. Supabase's built-in security advisor also reports tables with RLS problems.

## 2. Find policies that allow everyone

```sql
select tablename, policyname, cmd, roles, qual, with_check
from pg_policies
where schemaname = 'public'
  and (qual = 'true' or with_check = 'true');
```

A `true` condition is acceptable for public data such as a product catalog. For orders, messages or profiles it means no restriction within the listed roles.

## 3. Close the table

This example is for a table `orders` with an owner in `user_id`. Try it on a copy of the project first: enabling RLS without suitable policies hides the data from the app.

```sql
begin;

alter table public.orders enable row level security;

create policy "Users read own orders"
on public.orders for select
to authenticated
using ((select auth.uid()) = user_id);

create policy "Users create own orders"
on public.orders for insert
to authenticated
with check ((select auth.uid()) = user_id);

commit;
```

Updates and deletes stay closed until you add policies for them. Policies are combined with "or", so an old permissive policy must be removed, or it will keep the table open. If users may edit a row, protect fields such as price, role and payment status separately.

## 4. Verify from outside

```bash
curl "https://YOUR_PROJECT.supabase.co/rest/v1/orders?select=*&limit=1" \
  -H "apikey: YOUR_PUBLISHABLE_KEY"
```

For a private table that contains rows, the expected answer is `[]` or a permission error. Returned data means anonymous access is open. Then sign in as two users and confirm that neither can read, change or delete the other's rows.

## What RLS does not cover

- **Secret keys.** A secret or `service_role` key bypasses RLS and belongs only on the server.
- **Views.** By default they can bypass the RLS of the tables underneath. On Postgres 15 and later, use `security_invoker = true`.
- **Functions.** `security definer` functions run with their owner's rights and need their own checks.
- **Files.** Storage uses separate policies.

Reference: [Supabase documentation on RLS](https://supabase.com/docs/guides/database/postgres/row-level-security).

## If the data was already open

Close access, save the logs, and find out which tables were exposed and since when. Personal data may create a duty to notify users or a regulator, with short deadlines in some countries; ask a lawyer early.

Team workspaces, shared records and admin roles need more than the example above. If nobody on the team can verify those rules, void0 provides an [engineer with CTO supervision](https://void0.dev/en/ai-engineer), from $2,100 per month. Continue with the [security checklist](vibe-coding-security-checklist.md).
