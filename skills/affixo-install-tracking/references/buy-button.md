# STEP 4 — Stripe Buy Button

Use this for the `<stripe-buy-button>` web component.

Set the `client-reference-id` **attribute**; there is no query parameter to
append and no server call to amend.

```html
<stripe-buy-button
  buy-button-id="buy_btn_XXXX"
  publishable-key="pk_live_XXXX"
></stripe-buy-button>
```

```js
const el = document.querySelector('stripe-buy-button');
const visitorId = window.Affixo?.getVisitorId();
if (el && visitorId) el.setAttribute('client-reference-id', visitorId);
```

## Set it before the shopper can click

The attribute is read when the button opens checkout, so it has to be present
by then. Both scripts are `async`, so do not assume ordering — wait for the
visitor id rather than running once on `DOMContentLoaded`:

```js
function attachAffixo() {
  const el = document.querySelector('stripe-buy-button');
  const id = window.Affixo?.getVisitorId();
  if (!el) return;
  if (id) { el.setAttribute('client-reference-id', id); return; }
  setTimeout(attachAffixo, 200);          // the script is still loading
}
attachAffixo();
```

In React, do this in an effect against a ref rather than as a JSX prop — React
does not reliably pass unknown attributes through to custom elements.

```tsx
const ref = useRef<HTMLElement>(null);
useEffect(() => {
  const id = window.Affixo?.getVisitorId();
  if (id) ref.current?.setAttribute('client-reference-id', id);
}, []);
```

## Verify

Open the button, and confirm the resulting Stripe Checkout URL carries your
visitor id as `client_reference_id`. If it does not, the attribute was set too
late or on the wrong element.
