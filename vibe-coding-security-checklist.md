# Vibe coding security checklist

[Русская версия](ru/vibe-coding-security-checklist.md) · [All guides](README.md)

Before a vibe-coded app accepts users, check four things: who can read the data, where the secrets are, whether the server checks permissions, and whether the data can be restored. The first part needs no programming knowledge.

Test only an app you own or have permission to test.

## Checks the owner can do

Create two ordinary test accounts, A and B.

- [ ] Signed out, open a link to an internal page. The app asks you to sign in.
- [ ] As A, create a record and copy its link. As B, open the link. B sees no data.
- [ ] As B, change the number or identifier in the address bar. Other people's records stay closed.
- [ ] As B, open the admin page address directly. Access is refused.
- [ ] Open a private uploaded file in a private browser window. It does not load.
- [ ] Request a password reset for an unknown address. The reply does not reveal whether the account exists.
- [ ] Cancel a test payment. Paid access does not appear.

If any check fails, close public access to that feature until it is fixed.

## Checks for the code and the database

### Access

- [ ] The server checks the user and the record owner on every request. Hiding a button is not a check.
- [ ] Row level security is enabled on every exposed Supabase table: [how to check](supabase-rls-disabled.md).
- [ ] Roles and prices are read from the server, never accepted from the browser.
- [ ] File storage has its own access rules.

### Secrets

- [ ] Secret keys are absent from the browser code, the repository and its history: [what to do if one leaked](leaked-api-key.md).
- [ ] Development and production use different keys.
- [ ] Spending limits are set for AI, email and SMS providers.

### Input and abuse

- [ ] Database queries use parameters instead of joined strings.
- [ ] User text is escaped before it appears on a page.
- [ ] Sign-in, password reset and paid AI calls have rate limits.
- [ ] Webhooks verify the sender's signature.

### Operation

- [ ] Dependencies are checked for known vulnerabilities.
- [ ] Errors reach a person, and logs contain no passwords or keys.
- [ ] A backup was restored into a separate database at least once.

## Prompt for a first review

```text
Review this repository for access control defects. Do not change files.
For every server route and database table, build a table:
route or table | who may access it | where this is enforced (file and line) | gap.
Mark anything you could not verify as "unverified".
```

The output is a list for checking. A model can miss a defect or report one that does not exist, so each line needs confirmation in the code or by a test.

## Why passing a visual check is not enough

In February 2026 The Register described a researcher's report on one Lovable-hosted app: [16 vulnerabilities and data of more than 18,000 people exposed](https://www.theregister.com/2026/02/27/lovable_app_vulnerabilities). One defect was an inverted access check that blocked signed-in users and admitted anonymous ones. The screens can look normal with such a defect, which is why the two-account test matters.

## When to order a professional review

Get an independent review before launch if the app handles payments, health or identity data, files of other companies, or has an admin role. Ask for findings with steps to reproduce, severity and a repeat check after the fixes. Regulated data also requires legal advice for your country.

void0 reviews and completes such projects: [dedicated team from $2,100 per month](https://void0.dev/en/ai-engineer). A formal penetration test or certification should come from a specialized security company.
