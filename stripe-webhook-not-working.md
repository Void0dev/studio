# Stripe webhook not working: customer paid but has no access

[Русская версия](ru/stripe-webhook-not-working.md) · [All guides](README.md)

When a payment succeeds and the customer gets no access, open the event deliveries in Stripe first. The response code shows whether the notification failed to arrive, was rejected by your app, or was accepted and handled incorrectly.

## Help the customer first

Confirm the payment in Stripe, grant access manually and write down the customer, payment and time. Do not ask the customer to pay again.

## Read the delivery result

In the Stripe dashboard, open your webhook endpoint and find the delivery for that payment.

| Result | Likely cause | What to do |
| --- | --- | --- |
| No event | Wrong account or mode, or the event type is not selected | Compare live and test settings, check the selected events |
| 3xx | The address redirects, for example to `www` or a sign-in page | Enter the final address |
| 400 | Signature check failed | Check the secret and the raw body |
| 401 or 403 | Sign-in or bot protection blocks Stripe | Exclude this route from sign-in, keep the signature check |
| 404 or 405 | Wrong path, or the route does not accept POST | Fix the route |
| 5xx or timeout | The handler crashes or works too long | Read the server log for that time |
| 2xx, no access | The event was accepted and not applied | Check user matching and the database write |

## Frequent causes in AI-written code

- **Access is granted on the "thank you" page.** Stripe warns that [customers are not guaranteed to reach that page](https://docs.stripe.com/checkout/fulfillment). Access should be granted by the webhook.
- **The body is parsed before the signature check.** Stripe needs the [raw request body](https://docs.stripe.com/webhooks).
- **The wrong signing secret is used.** Test, live and the local Stripe CLI each have their own.
- **The customer is matched by email.** People pay with a different address. Pass your user ID when creating the checkout session and store the Stripe customer ID.
- **The database silently rejects the write.** Check the result of every write and return an error if it failed.
- **Only the first payment is handled.** Renewal, failed payment and cancellation need handling too.

## Reproduce it locally

With the Stripe CLI installed, use test mode:

```bash
stripe listen --forward-to localhost:3000/api/webhook
```

In a second terminal:

```bash
stripe trigger checkout.session.completed
```

Use the signing secret printed by `stripe listen` for this local run. A triggered event has sample data, so also complete one real test checkout to verify user matching.

## What a reliable handler does

1. Verifies the signature on the raw body.
2. Ignores an event that was already processed. The same event can arrive more than once.
3. Checks the payment status, since some payment methods confirm later.
4. Finds the user by a stored ID.
5. Saves the event and the access change in one database transaction.
6. Returns 2xx after the event is safely saved, and moves slow work such as emails elsewhere.

Events can arrive out of order. For subscriptions, read the current state from Stripe instead of relying on the order.

```sql
create table processed_stripe_events (
  event_id text primary key,
  processed_at timestamptz not null default now()
);

-- Run in the same transaction as the access change.
-- No returned row means the event was already processed.
insert into processed_stripe_events (event_id)
values ('evt_example')
on conflict (event_id) do nothing
returning event_id;
```

## Recover missed payments

In live mode Stripe retries failed deliveries for up to three days. Events can be retrieved through the API for 30 days. After the fix, resend the failed events, then compare paid customers in Stripe with active customers in your database. The comparison also finds cases where the app returned 2xx and did nothing.

## When to get help

Payments deserve an engineer if customers were charged twice, if access and payments differ for more than a few people, or if nobody can explain the handler. void0 does this work within a [dedicated team from $2,100 per month](https://void0.dev/en/ai-engineer). For the rest of the app, see [how to stabilize it](fix-vibe-coded-app.md).
