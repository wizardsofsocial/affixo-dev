# Affixo agent skills

Agent skills for installing [Affixo](https://affixo.dev) affiliate tracking into
a web app — written for coding agents (Claude Code, Cursor, Windsurf, Codex and
friends) doing the install unattended.

## Install

```bash
npx skills add wizardsofsocial/affixo-dev
```

Or add it as a Claude Code plugin marketplace:

```bash
/plugin marketplace add wizardsofsocial/affixo-dev
```

Then ask your agent to install Affixo tracking. It loads the skill and works
from there.

You still need your **workspace public key** (`pk_…`), which is in the Affixo
app under **Settings → Tracking & install**. The app's *Set up with AI* flow
generates a prompt with the key and your checkout type already filled in — that
is the shortest path.

## What's here

| Skill | What it covers |
| --- | --- |
| [`affixo-install-tracking`](skills/affixo-install-tracking/SKILL.md) | The tracking script, the signup and sale events, per-checkout-surface attribution, and how to verify the install actually fired. |
| [`affixo-mcp`](skills/affixo-mcp/SKILL.md) | Connecting the Affixo MCP connector, reading a program, and setting commission rules — including why no tool can move money. |

Per-checkout-surface detail lives in
[`references/`](skills/affixo-install-tracking/references): server-created
Checkout Sessions, Payment Links, Buy Buttons, Pricing Tables, and GoHighLevel
funnels, plus Google Tag Manager for sites where you cannot edit the HTML.

## The two things that go wrong

Both are silent, which is why the skill leads with them.

1. **`amount` is in major units — dollars, not cents.** A $99 order sent as
   `9900` records a $9,900 sale and pays a commission roughly 100× too large.
   Most payment APIs hand you cents.
2. **The sale event alone does not credit an affiliate.** Stripe's webhook can
   only attribute a purchase if the *checkout* carries the Affixo visitor id,
   and the mechanism differs per checkout surface. Miss it and the sale is
   recorded, the dashboard shows revenue, and nobody is ever paid — with no
   error anywhere.

## Contributing

These skills are executable instruction: an agent follows them literally into a
merchant's payment code. Changes should be specific, testable, and honest about
failure modes rather than reassuring.

MIT licensed.
