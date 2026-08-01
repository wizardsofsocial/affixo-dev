---
name: affixo-mcp
description: "Connect and use the Affixo MCP server to read and configure an affiliate program from an AI client. Load this skill when asked to connect Affixo to Claude, Cursor or another MCP client, or when a task involves inspecting campaigns, commissions, promoters, referrals or products in Affixo, setting commission rates (including per-product or per-billing-interval rates), or triaging flagged affiliates. Also load it when someone asks the agent to 'pay' or 'send' an affiliate — that is deliberately impossible through this server, and the answer is to say so rather than to hunt for a tool."
license: MIT
metadata:
  author: affixo
  version: "1.0.0"
  organization: Affixo
  date: August 2026
  abstract: Connecting to the Affixo remote MCP connector and working with its read and configure tools. Covers the OAuth connect flow, the read/write access split, and the deliberate absence of any money-moving tool.
---

# Affixo MCP

Affixo exposes an affiliate program as a **remote MCP connector**. One URL, an
OAuth sign-in, no API key to copy or store.

## Connect

Add this as a custom / remote MCP server:

```
https://go.affixo.dev/mcp
```

- **Claude:** Settings → Connectors → Add custom connector → paste the URL → Add.
- **Claude Code:** `claude mcp add --transport http affixo https://go.affixo.dev/mcp`
- **Cursor:** Settings → MCP → Add new MCP server → choose the URL / remote
  option → paste → save.

Then click **Connect**. Affixo opens in the browser; sign in and choose:

- the **workspace** the connection may see, and
- **read only** or **read & write**.

You must be an admin of that workspace. The token is issued behind the scenes
and never shown — revoke by deleting its key in the app under
**Settings → Developer → API keys**.

Do not paste an `sa_live_` key into a config file. If you find instructions
telling you to clone a repo and run a local server, they are out of date.

## What it can do

**Read:** campaigns and their attribution model, per-campaign performance,
pending commissions, promoter search, recent referrals, AI risk assessments for
fraud triage, products, the reward library, and the current commission rule.

**Configure (read & write only):** create and update campaigns, set commission
rules, remove them, set per-product commissions, set the uncataloged-products
policy, and invite an affiliate by email.

## Commission rules — precedence matters

One campaign carries several rules. Setting a "rate" without knowing which kind
you set is how a program ends up paying the wrong number:

1. **Product rule** — a rate for specific `product_ids`.
2. **Interval rule** — a rate for a billing cadence (`one_time`, `month`, `year`).
3. **Catch-all** — the campaign's default.

First match wins, in that order. Nothing matches → nothing is paid.

Products come from the merchant's catalogue (Stripe-synced or manual), so read
the product list before setting per-product rates rather than guessing ids.

## It cannot move money — by design

There is no payout tool, no transfer, no "pay this affiliate". This is a
deliberate boundary, not a gap to work around.

If asked to pay someone, say plainly that the connector cannot move money and
that payouts are done by a human in the Affixo app. Do not look for an
alternative route, and do not offer to call the REST API to do it instead.

## Before changing anything

Configuration changes affect what real partners get paid. Read the current
state first, state what you are about to change and what it will mean in money
terms, and let the human confirm. Your client's own per-tool approval prompt is
the last gate — do not design around it.
