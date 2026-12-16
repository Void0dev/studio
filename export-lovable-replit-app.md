# How to export and migrate an app from Lovable or Replit

[Русская версия](ru/export-lovable-replit-app.md) · [All guides](README.md)

Moving an app means moving six things: code, database, user accounts, files, secrets and external connections. Exporting the code gives you only the first. Run the new copy in parallel and switch the domain last.

## Do you need to move?

| Reason | Smaller step that may be enough |
| --- | --- |
| You want to own the code | Connect the project to your own GitHub repository |
| A developer has to work on it | Give repository access and a separate test environment |
| You need your own domain | Connect it on the current platform |
| Hosting no longer suits you | Move only the website and keep the backend |
| You need control over data location or cost | Plan a full move |

## What has to move

- [ ] **Code:** the full repository with the list of dependencies.
- [ ] **Database:** structure, data, functions and access rules.
- [ ] **User accounts:** including the way people sign in. Passwords may not be transferable.
- [ ] **Files:** uploads are usually stored outside the database.
- [ ] **Secrets:** create new ones for the new environment.
- [ ] **Connections:** payment webhooks, email domain, sign-in redirect addresses, scheduled jobs, AI services.
- [ ] **Domain:** DNS records and certificates.

## Platform notes

**Lovable.** Code can be synced to your own repository. The website can be hosted elsewhere while the built-in backend stays. For the backend, Lovable's documentation names managed or self-hosted Supabase as the supported destinations and warns that [moving PostgreSQL alone does not move authentication, storage, realtime or Edge Functions](https://docs.lovable.dev/tips-tricks/self-hosting).

**Replit.** Move the code through Git. Development and production use [different databases](https://docs.replit.com/cloud-services/storage-and-databases/production-databases), so make sure you export the production one. Look for Replit-specific sign-in, storage and AI services in the code: they need replacements.

**Other builders.** Before starting, find the answer to one question in the documentation: how do I export the data and the user accounts, not only the code?

## Order of work

1. List the services the app uses. The prompt below helps.
2. Run the code on a computer outside the platform.
3. Create the new environment with new secrets.
4. Copy the data and check row counts, files and access rules.
5. Test sign-in, the main action, payment and email with test accounts.
6. Announce a short maintenance window and stop writes in the old app.
7. Copy the final data, switch the webhooks and the domain.
8. Keep the old app unavailable for writing but ready for a return for at least two weeks.

A return after new customers have written data needs a plan for that data as well. Decide it before step 7.

```text
List everything in this repository that depends on the current platform:
sign-in, database, file storage, server functions, scheduled jobs, AI calls,
environment variables and webhooks. For each item give the file, its purpose
and what must replace it outside the platform. Do not change files.
```

## When to get help

A site without accounts and payments can often be moved by its owner. Get an engineer if the app has active subscribers, user passwords, private files or cannot be stopped for a few hours.

void0 can plan and run the move within a [dedicated team from $2,100 per month](https://void0.dev/en/ai-engineer). Collect the facts in the [handover document](developer-handover-template.md), and check the new environment with the [security checklist](vibe-coding-security-checklist.md).
