# Leaked API key: what to do first

[Русская версия](ru/leaked-api-key.md) · [All guides](README.md)

Revoke or replace the leaked key at the provider first, then check usage, then clean the code. Deleting the key from a file or a Git commit does not disable it.

## The first hour

1. **Identify the key.** Which service, which permissions, production or test.
2. **Create a replacement and update the server.** If the key is being abused right now, revoke it first and accept the downtime.
3. **Revoke the old key** in the provider's dashboard and confirm that it no longer works.
4. **Check usage** from the earliest moment the key could have been visible: charges, new users, exports, sent messages.
5. **Set a spending limit** and contact the provider's support if you see charges that are not yours.
6. **Look for other secrets** that were in the same file or chat. Replace them too.

## Is this key supposed to be public?

| Key | In the browser |
| --- | --- |
| Stripe `pk_...` | Allowed |
| Stripe `sk_...`, `rk_...` | Never |
| Stripe webhook secret `whsec_...` | Never |
| Supabase `sb_publishable_...` or legacy `anon` | Allowed, with [RLS configured](supabase-rls-disabled.md) |
| Supabase `sb_secret_...` or legacy `service_role` | Never |
| OpenAI, Anthropic and other AI provider keys | Never |
| Database connection string | Never |

Legacy Supabase keys are long strings starting with `eyJ`, and `anon` and `service_role` look alike. Compare the key with the one shown in the Supabase dashboard.

## Find where it leaked

Use a fragment of the key, such as the first 12 characters, so the full value does not stay in the terminal history.

```bash
git log --all --oneline -S "FIRST_12_CHARACTERS"
```

Then search the files that are sent to the browser. Replace `dist` with your build folder; for Next.js it is `.next/static`.

```bash
grep -rlE "sk_live_|rk_live_|whsec_|sb_secret_|postgres(ql)?://" dist
```

An empty result covers only these patterns. Services with other key formats need their own search.

## Why it happens in vibe-coded apps

The agent calls a paid service directly from the page because it is the shortest working route. Variables starting with `VITE_` or `NEXT_PUBLIC_` are built into browser code, so a secret with such a name becomes public even if `.env` was never committed.

The fix is a server function: the browser calls your server, the server checks the user and the limit, and only the server holds the key. Use this prompt:

```text
Find every call to a third-party service made from browser code.
Move calls that use a secret into server functions. Each function must check
the signed-in user and apply a rate limit. Never return the secret or log it.
List the environment variables that must be renamed and replaced.
```

## Should you rewrite Git history?

Usually not once the key is revoked: GitHub's documentation says that [rewriting is generally unnecessary after a secret is revoked or rotated](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/removing-sensitive-data-from-a-repository). It may still be needed when the history contains personal data.

## When to get help

Bring in an engineer if the key gave access to customer data, if you cannot tell what was done with it, or if replacing it breaks the app. Next, go through the [security checklist](vibe-coding-security-checklist.md). void0 can take over the app with a [dedicated team](https://void0.dev/en/ai-engineer); revoke the key yourself before contacting anyone.
