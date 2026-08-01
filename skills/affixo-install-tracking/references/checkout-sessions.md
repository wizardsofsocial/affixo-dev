# STEP 4 — server-created Checkout Sessions

Use this when your server calls `stripe.checkout.sessions.create`.

The visitor id lives in the browser; the session is created on the server. So
you have to carry it across.

## 1. Read it on the client, send it with the checkout request

```js
const visitorId = window.Affixo?.getVisitorId();

await fetch('/api/checkout', {
  method: 'POST',
  headers: { 'content-type': 'application/json' },
  body: JSON.stringify({ priceId, visitorId }),
});
```

Read it at click time, not at page render — the script is `async`, so on a fast
click it may not have resolved when the component first mounted.

## 2. Set it on the session, server-side

```js
const session = await stripe.checkout.sessions.create({
  mode: 'payment',
  line_items: [{ price: priceId, quantity: 1 }],
  success_url: `${origin}/thanks?session_id={CHECKOUT_SESSION_ID}`,
  cancel_url: `${origin}/pricing`,
  metadata: { sa_visitor_id: visitorId },
});
```

## 3. Subscriptions — copy it into `subscription_data.metadata` too

```js
const session = await stripe.checkout.sessions.create({
  mode: 'subscription',
  line_items: [{ price: priceId, quantity: 1 }],
  metadata: { sa_visitor_id: visitorId },
  subscription_data: {
    metadata: { sa_visitor_id: visitorId },   // ← renewals
  },
});
```

**Why both.** Session metadata attributes the *first* payment. Renewal invoices
are generated from the subscription, not the session, and carry only the
subscription's metadata. Omit this and a recurring program pays the affiliate
for month one and silently nothing after — which is the shape of bug that is
noticed months later, in a payout dispute.

## Common mistakes

- Reading `getVisitorId()` during SSR — it is browser-only and returns
  `undefined` on the server.
- Setting `client_reference_id` instead of `metadata.sa_visitor_id`. Both work
  for Affixo, but pick one and be consistent; `client_reference_id` is a single
  opaque string that other tools may also want.
- Sending the id but never reading it in the handler that builds the session.
