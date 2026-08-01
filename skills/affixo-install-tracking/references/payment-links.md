# STEP 4 — Stripe Payment Links

Use this when checkout is a hosted `buy.stripe.com` URL.

You cannot set metadata on a Payment Link from the client, but you can append
`client_reference_id`, which Stripe passes through to the webhook.

```js
function goToCheckout() {
  const visitorId = window.Affixo?.getVisitorId();
  const url = new URL('https://buy.stripe.com/XXXXXXXX');
  if (visitorId) url.searchParams.set('client_reference_id', visitorId);
  window.location.href = url.toString();
}
```

```html
<button onclick="goToCheckout()">Buy now</button>
```

## Do it at click time, not at render

The tracking script is `async`. If you build the href when the page first
paints, a visitor who clicks quickly — or lands from a referral link that is
still resolving — gets a URL with no id, and the sale is unattributed. Building
it inside the click handler costs nothing and cannot race.

## If the link is a plain `<a href>` in markup

Rewrite it on click rather than hardcoding the parameter:

```html
<a href="https://buy.stripe.com/XXXXXXXX" data-affixo-link>Buy now</a>
```

```js
document.querySelectorAll('[data-affixo-link]').forEach((a) => {
  a.addEventListener('click', (e) => {
    const id = window.Affixo?.getVisitorId();
    if (!id) return;                       // let the plain link through
    e.preventDefault();
    const url = new URL(a.href);
    url.searchParams.set('client_reference_id', id);
    window.location.href = url.toString();
  });
});
```

Note the `if (!id) return` — never block a purchase because tracking is not
ready. An unattributed sale is far better than a lost one.
