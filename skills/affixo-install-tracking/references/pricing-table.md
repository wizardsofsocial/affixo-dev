# STEP 4 — Stripe Pricing Table

Use this for the `<stripe-pricing-table>` web component.

Identical mechanism to the Buy Button: set the `client-reference-id`
**attribute** on the element.

```js
const el = document.querySelector('stripe-pricing-table');
const visitorId = window.Affixo?.getVisitorId();
if (el && visitorId) el.setAttribute('client-reference-id', visitorId);
```

**Every plan in the table inherits it**, so one assignment covers the whole
table — you do not need per-plan wiring.

## Timing

As with the Buy Button, the attribute must be set before a shopper picks a
plan. Both scripts load `async`, so poll for the visitor id rather than
assuming it exists on first paint:

```js
function attachAffixo() {
  const el = document.querySelector('stripe-pricing-table');
  const id = window.Affixo?.getVisitorId();
  if (!el) return;
  if (id) { el.setAttribute('client-reference-id', id); return; }
  setTimeout(attachAffixo, 200);
}
attachAffixo();
```

## Subscriptions

Pricing tables usually sell subscriptions. `client_reference_id` attributes the
first payment; Affixo reconciles renewals from the resulting subscription. If
the merchant later moves to server-created sessions, switch to
`subscription_data.metadata` — see [checkout-sessions.md](checkout-sessions.md).
