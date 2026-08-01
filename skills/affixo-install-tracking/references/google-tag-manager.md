# Installing via Google Tag Manager

Use this when the merchant has no access to the site's HTML, or their team
manages all third-party tags through GTM.

## The tag

New tag → **Custom HTML**:

```html
<script async src="https://go.affixo.dev/sa.js?w=PUBLIC_KEY"></script>
```

Trigger: **All Pages**. Publish the container.

The referral click is captured by the script itself, so no GTM triggers,
variables or dataLayer wiring are needed for STEP 1.

## GTM does NOT solve STEP 2, 3 or 4

This is the trap. GTM can inject the script, but the signup and sale events are
calls your application makes at the moment those things happen:

```js
window.Affixo?.track('signup', { email: USER_EMAIL });
```

A GTM tag firing on a "thank you" page URL can *look* like it works, but it
cannot see the real order total, the buyer's email, or a stable order id — so
it either sends placeholders or nothing. If you go that route, you get sales
recorded with wrong amounts, which is worse than no sales recorded.

Likewise, checkout attribution (STEP 4) happens inside the checkout call, not in
a tag. See the reference for the merchant's checkout surface.

**So:** GTM is a fine way to deliver STEP 1 when you cannot edit the HTML. STEPS
2–4 still need application code. Tell the merchant this plainly rather than
letting them believe the GTM tag finished the job.

## Consent tools

If the site runs a consent manager (Cookiebot, OneTrust, Osano, or GTM's own
consent mode) the tag may be held back until the visitor accepts. That is
correct behaviour, and it means:

- Referral clicks from visitors who decline are not captured, so those sales are
  unattributed. Expect the program's attributed share to be lower than raw
  traffic suggests.
- If the merchant categorises the tag, Affixo tracking is closest to
  **analytics/statistics** — it identifies a returning visitor to credit a
  referrer. It is not advertising, and it does not build cross-site profiles.

Do not silently move the tag ahead of the consent gate to improve the numbers.
That is the merchant's compliance decision, not yours — raise it and let them
choose.

## Verify

GTM Preview mode confirms the tag fires, but not that Affixo received anything.
Verify in the Affixo app instead: **Settings → Tracking & install** should show
a live hit from the real domain after you publish and visit the site.
