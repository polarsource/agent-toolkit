---
name: setup-polar
description: |
  Interactive onboarding wizard to set up Polar payment integration from scratch. Use this skill when: (1) User wants to "set up Polar" or "integrate Polar" in their project; (2) User is starting fresh with Polar and needs guided setup; (3) User asks "how do I get started with Polar"; (4) User wants to add payments/subscriptions/checkout to their app using Polar; (5) User needs help creating their first Polar product and checkout. This skill walks through MCP installation, authentication, product creation, and generates framework-specific integration code.
---

# Polar Setup Wizard

Interactive setup guide to get Polar payments working in your project.

## Start here: organization, environment and catalog

Ask these three questions before anything else, and wait for the answers.

**1. Do you already have a Polar organization?**

- **Yes.** Continue with Step 1. The user signs in and picks it in Step 4.
- **No.** Create it for them, so they don't have to sign up first. Polar supports the auth.md spec: you sign up on your own, create the organization and its products, and hand it over to the user with a claim. Follow [auth-sandbox.md](references/auth-sandbox.md) for sandbox or [auth-production.md](references/auth-production.md) for production. Ask what to call the organization, then create it with `POST /v1/organizations/` (a `name` and a `slug`); if the slug is taken, pick another and say which. Skip Steps 1, 2 and 4. In Step 5, create the product through the API with your access token, or in the config file if that is what the user chooses below. Start the claim before Step 6: the app's access token and the webhooks need it. Before the claim, the endpoints for customers, orders, subscriptions, customer sessions, webhooks and reading events answer `401 Unauthorized`, and `polar webhook listen` and `polar webhook trigger` say `Authentication rejected`. That is the missing claim, not a bad token: don't get a new token or sign in again. To start it, ask the user for the email address they will sign in to Polar with. Keep working on what doesn't need the claim while you poll for it, and once it succeeds use the access token it returns, because the one you had stops working. When you start the claim, put the full `verification_uri` and the `user_code` in your reply to the user, copied exactly. Tool and command output is often collapsed or hidden, so the link only reaches the user if you write it in your message, and they can't claim the organization without it. Until the claim succeeds the user can't open the organization in the dashboard (it shows a 404), so don't give them a dashboard link before then. Only if the user asks to create the organization themselves, send them to <https://sandbox.polar.sh/start> for sandbox or <https://polar.sh/start> for production, and continue with Step 1 once they have it.

**2. Sandbox or production?**

Suggest sandbox. It is a separate copy of Polar where checkout takes test cards, so you can make a test purchase and check the whole flow end to end (checkout, webhook, access) before real money is involved. Start in production only when the user asks for it; Step 9 covers going live.

**3. Dashboard or config file?**

There are two ways to manage products, prices and benefits, and the user chooses. Suggest the dashboard and offer the config file as the second option. If the project already has a `polar.config.ts` or `polar.config.json`, it uses a config file: don't ask.

- **Dashboard.** Products are created and edited in the Polar dashboard, or by you through the API. Product IDs never change. This is how every organization starts, and it is what the steps below follow.
- **Config file.** The catalog lives in a file in the repository. A pricing change is reviewed like any other code change, then drafted and published with the Polar CLI. Once it is turned on, products are edited in the file and no longer in the dashboard.

For a config file, use the `polar-config` skill in place of Step 5, and refer to products by their external ID from then on.

## Setup Flow

Follow these steps in order:

### Step 1: Check MCP Availability

First, check if the Polar MCP server is available by listing organizations: call `execute` with `GET /v1/organizations/`, or `organizations_list` where the server exposes one tool per operation.

**If MCP tools work:** Skip to Step 3.

**If MCP not available:** Continue to Step 2.

### Step 2: Install Polar MCP

**Polar plugin installed:** the plugin already configures the Polar server (`polar`, plus `polar-sandbox` where available). Ask the user to sign in to it, preferring `polar-sandbox`: in Claude Code with `/mcp`, in Codex with `codex mcp login <server>`, in Cursor or Antigravity from their MCP settings, in Gemini CLI with `/mcp auth <server>`, and in ChatGPT when prompted to connect. Then continue with the verification below.

Otherwise, set it up with the Polar CLI. Install it with `npm install -g @polar-sh/cli`, then run:

```bash
polar agent setup --json
```

It installs the Polar plugin, with the MCP server and these skills, for Claude Code, Codex and Cursor. Run from inside one of them, it sets up only that agent and asks nothing. `steps` lists what it did, each with an `outcome` (`installed`, `updated`, `unchanged` or `failed`). `polar agent setup --status --json` shows what is set up without changing anything.

For any other agent, connect the MCP server by following the [Polar MCP guide](https://polar.sh/docs/integrate/mcp).

The user then signs in, preferring `polar-sandbox` where it is available: in Claude Code after a restart with `/mcp`, in Codex with `codex mcp login <server>`, and in Cursor from its MCP settings. The sandbox server signs in at sandbox.polar.sh and the production server at polar.sh.

Once authenticated, verify MCP works by listing organizations.

### Step 3: Gather Project Context

Ask the user:

1. **Framework**: What framework are you using?
   - Next.js (App Router), Express, Hono, Astro, SvelteKit, Remix, TanStack Start, Nuxt, Fastify, Cloudflare Workers, or another TypeScript/JavaScript framework
   - Python: there's no integration skill; follow the [Python SDK docs](https://polar.sh/docs/integrate/sdk/python)

2. **Product type**: What are you selling?
   - Subscription (recurring)
   - One-time purchase
   - Both

From here on, work in the environment chosen at the start: use the `polar-sandbox` server's tools for sandbox and the `polar` server's tools for production. With an organization you created yourself, keep calling the API with your access token instead. If only `polar` is available (as in ChatGPT), create sandbox products in the sandbox dashboard or with the Polar CLI instead.

### Step 4: Choose the Organization

List the organizations with MCP. If there are several, ask which one to use. Note its `id`, `slug` and `default_presentment_currency`. Signing in to the MCP server already asks a user without an organization to create one; without MCP, they can create one at:
- Sandbox: https://sandbox.polar.sh/start
- Production: https://polar.sh/start

### Step 5: Create First Product

If the user chose a config file at the start, or the project has a `polar.config.ts` or `polar.config.json`, the catalog is managed in that file and Polar rejects products created any other way. Add the product with the `polar-config` skill instead, and pass its external ID, not a product ID, on to Step 6.

Otherwise, create the product with MCP (`POST /v1/products/`). The price must be in the organization's `default_presentment_currency`, and the billing interval is fixed per product. Example for a monthly subscription:

```json
{
  "organization_id": "<organization id from Step 4>",
  "name": "Pro Plan",
  "recurring_interval": "month",
  "prices": [{ "amount_type": "fixed", "price_amount": 2900, "price_currency": "<default_presentment_currency>" }]
}
```

Omit `recurring_interval` for a one-time purchase. "Both", or monthly and yearly billing, means separate products. Show the user the server, organization, name, price, currency and interval, and create the product once they confirm.

Store the returned product ID for checkout integration.

### Step 6: Generate Integration Code

Hand off to the `polar-integration` skill to generate the Checkout, Customer Portal, and Webhooks endpoints for the framework selected in Step 3. Step 7 says when the Webhooks endpoint can be left out. That skill has the canonical, framework-agnostic recipes plus per-framework variations.

Before invoking it, make sure the user has these environment variables ready (use whatever loader their framework provides):

```bash
POLAR_ACCESS_TOKEN=          # organization access token, created below
POLAR_WEBHOOK_SECRET=        # created in Step 7
POLAR_ENVIRONMENT=sandbox    # omit or set to "production" when going live
```

The quickest way to create the access token is the Polar CLI. Install it with `npm install -g @polar-sh/cli`, then ask the user to run:

```bash
polar auth login --sandbox
token=$(polar auth token --scope checkouts:write --scope customer_sessions:write) && echo "POLAR_ACCESS_TOKEN=$token" >> .env
```

`polar auth token` opens the token page in a browser with those scopes preselected, waits for the user to create the token, and prints it, so this saves it to `.env` without showing it. Add `--scope events:write` when the app sends usage events, `--scope customer_meters:read` when it reads a customer's balance and `--scope benefits:read` when it checks benefit grants.

If you created the organization yourself, do this after the claim and run it yourself, with your access token in place of a login: `POLAR_ACCESS_TOKEN=<access token> POLAR_ENVIRONMENT=sandbox polar auth token --scope ...`. Give the user the link it prints to approve in their browser. The token belongs to the active organization and its environment: `polar auth whoami --json` shows which one that is, and `polar auth org` changes it.

Without the CLI, create the token in the sandbox or production dashboard: Settings → Access Tokens → Create token.

Pass along the product ID from Step 5, or the product's external ID with a config file, so checkout links can be tested in Step 8.

### Step 7: Set Up Webhooks

Not every app needs webhooks. They keep the app's own copy of billing state in sync: a plan column, access flags, credits stored in its database. An app that reads the customer's subscriptions, benefits or meter balance from Polar whenever it needs them has nothing to sync: leave out the Webhooks endpoint in Step 6, skip this step and the webhook check in Step 8, and tell the user why.

Start the dev server, then follow `polar-testing` ("Local Webhook Testing") to forward webhooks to it with the Polar CLI. It needs no tunnel and no dashboard endpoint:

If you created the organization yourself and the user has not claimed it yet, the CLI commands below refuse your token. Test the handler with a payload you sign yourself, as `polar-testing` describes, and do these steps and the webhook check in Step 8 after the claim.

1. If you skipped it in Step 6, install the CLI and ask the user to run `polar auth login --sandbox`, which opens a browser.
2. Save the local signing secret to `.env` with `polar webhook listen --print-secret`, then restart the dev server.
3. Start `polar webhook listen <port>/<webhook-path>` in the background, using the path from the route generated in Step 6. Pass `--org <id from Step 4>` if the account has several organizations.
4. Run `polar webhook trigger order.paid --json`. Success is exit 0 with a 2xx `delivery.status`. On a failure it exits with status 1, and `delivery.body` or `delivery.failure` says why; fix the handler and repeat. If there is no `delivery`, check the `listen` output.

When deploying, create a webhook endpoint for the public URL in the dashboard (Settings → Webhooks) or with MCP (`url`, `format: "raw"` and the `events` the handler from Step 6 handles: `order.paid`, `subscription.active`, `subscription.canceled`, `subscription.uncanceled` and `subscription.revoked`). Use that endpoint's secret as `POLAR_WEBHOOK_SECRET` in the deployed environment. Polar shows the secret only when the endpoint is created or its secret is reset, not on the endpoint page later: in the dashboard, the user clicks **Copy Secret** before clicking **Done**. The MCP response contains the secret, so tell the user to copy it from there rather than repeating it. If it is lost, **Reset Secret** on the endpoint page issues a new one and the old one stops working.

### Step 8: Test the Integration

1. Visit the checkout URL with the product ID from Step 5, or the external ID with a config file (path and query shape come from the route generated in Step 6).
2. Complete checkout using test card `4242 4242 4242 4242` and an email address on a real domain. Polar rejects `@example.com` and other addresses that can't receive mail.
3. Verify that `polar webhook listen` shows `order.paid` with a 2xx status from the handler.
4. Check the success page displays correctly.

### Step 9: Next Steps

Once basic setup works, suggest:

1. **Link to your auth** - Pass `external_customer_id` from the logged-in user when creating checkouts.
2. **Add benefits** - License keys, file downloads, Discord roles.
3. **Go production** - Production is separate from sandbox: set up the organization at polar.sh, re-create the product (it gets a new ID; with a config file, draft and publish the same file there instead, and the external IDs stay the same), create a production access token and webhook endpoint, and set `POLAR_ENVIRONMENT=production`. Then submit the organization for review in the dashboard; checkouts are blocked until it can accept payments.
