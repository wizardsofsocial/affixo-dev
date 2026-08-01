# GoHighLevel funnels and order forms

GoHighLevel is not a code install. There is **one tag**, no per-page code, and
no STEP 4 — payment happens inside HighLevel and reconciles by email.

## The tag

```html
<script async src="https://go.affixo.dev/sa.highlevel.js?w=PUBLIC_KEY"></script>
```

Note this is `sa.highlevel.js`, **not** `sa.js`.

## Where to paste it

Pick one:

- **Per funnel or site:** Sites → Funnels (or Websites) → your funnel →
  Settings → **Head Tracking Code**. Repeat for each funnel that should track
  referrals.
- **Account-wide:** the sub-account's Settings → Business Profile / Website →
  tracking code (head). One paste covers every funnel and order form.

Head placement is preferred; the Footer Tracking Code box also works.

## Why there is no STEP 4

The tag captures the referral click **and** auto-binds the buyer's email and
name from HighLevel opt-in and order forms at submit. The merchant's later
Stripe charge then reconciles to the referring affiliate **by email**. Nothing
to wire into checkout — but the workspace's Stripe account must be connected in
Affixo, or there is no charge to reconcile against.

## Verify

1. In Affixo: Settings → Tracking → **Integration testing**, enter a funnel page
   URL, run the test. It opens the page through a test referral link.
2. On the order form, type a test email and continue past the email step —
   submitting step 1 of a two-step form is enough.
3. Confirm the **click** and **lead** checks go green. The **sale** check
   confirms later from the Stripe charge; it is not part of the on-page test.

If the click or lead never lands, the tag is not loading on that page — re-check
the placement above.

## Known limitation — worth telling the merchant

A HighLevel form embedded on a **non**-HighLevel page via a cross-origin
`<iframe>` cannot be reached from the outer page: the script only sees forms on
the page it runs on. The outer page's tag still captures the referral click, but
email capture needs the tag inside the page hosting the form.
