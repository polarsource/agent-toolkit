# Changelog

## 0.3.11

- setup-polar: a webhook endpoint's signing secret is shown only when it is created or reset, so save it then

## 0.3.10

- The plugin icon is 1024×1024, the largest logo OpenAI accepts. It was 2391×2391.

## 0.3.9

- polar-integration: the customer session `member_id` note no longer says it needs `member_model_enabled`, and says it defaults to the owner member for team customers too.

## 0.3.8

- `polar-config` covers the meter cycle of a product (`.meterCycle(...)` in TypeScript, `meter_interval` in JSON) and metadata on meters, benefits and products.
- `setup-polar`, `polar-config` and `polar-testing` say what an organization that is not claimed yet cannot reach: customers, orders, subscriptions, customer sessions, webhooks and reading events answer `401 Unauthorized`, and `polar webhook listen` and `polar webhook trigger` wait for the claim. `polar-testing` says how to test a webhook handler before the claim with a payload you sign yourself.
- `polar-config` keeps the TypeScript format, the JSON format and the names for application code in reference files (`references/typescript.md`, `references/json.md`, `references/application-code.md`), so the skill loads in full in clients that cut off long skills.
- The bundled `auth.md` copies match the ones Polar serves again.

## 0.3.7

- `polar-config` uses `polar config types`, the new name of `polar config generate`, and no longer passes `--sandbox` to `polar config init`. Both need Polar CLI 3.6.0 or later.
- `polar-config` describes the `$schema` line of a JSON config and points to the JSON Schema for fields the skill does not list.
- `polar-config` lets an agent carry on without asking before each command when the user has already approved the change and said not to wait.
- `polar-config` says how to pick up an organization an earlier agent session created and that is not claimed yet, where to keep its credentials, and that the access token lasts one hour.
- `polar-config` says that `polar config init` publishes the existing catalog as `v1`, and what it does when the config file already exists.
- `polar-config` says that external IDs need API version 2027-01, on requests without an SDK (`Polar-Version` header) and on the webhook endpoint.
- `polar-config` says that a credits benefit covers one meter, and how to handle an allowance shared by several.
- `polar-config` says which email addresses a test checkout accepts.
- `setup-polar` lists the same webhook events for a deployed endpoint as the handler `polar-integration` writes.

## 0.3.6

- polar-config: customer state lists the external ID of each subscription, benefit grant and meter in API 2027-01, so no separate lookup is needed

## 0.3.5

- `setup-polar`, `polar-config`, `polar-integration` and `polar-testing` create the organization for a user who has none and hand it over with a claim, instead of offering sign-up as an equal choice. Sending the user to sign up is left for when they ask to do it themselves.
- `setup-polar` and `polar-config` no longer call the config file a beta. `setup-polar` still suggests the dashboard first.
- `polar-migration` starts with a migration plan the user approves before anything changes. A new reference, `references/migration-plan.md`, has the discovery checklist, the customer, catalog and subscription maps, the cleanup gates and what the plan must contain.
- `polar-migration` adds the details that were only in the docs prompts: the internal migration endpoints are off limits, webhooks are deduplicated on `webhook-id`, which events arrive during the import and for a subscription set to cancel, and for Lemon Squeezy when new sales move and how long to keep the license key fallback.

## 0.3.4

- `polar-config-ci` adds the `catalogs:read` scope to both CI tokens, and `catalogs:write` to the main branch token when a merge publishes. Only an owner or admin can create these tokens.
- `polar-config` says that `validate`, `draft` and `publish` need the `catalogs:read` scope and `publish` also `catalogs:write`, and to run `polar auth login` again when a login predates them.

## 0.3.3

- `polar-config` runs every `polar config` command with `--json` and documents the fields each one returns, so agents read the result instead of parsing terminal output. `polar-testing`, `polar-integration` and `setup-polar` do the same for `polar webhook trigger`.
- `polar-config` searches the app for stored Polar IDs before it shows a plan that changes a product, benefit or meter, because publishing gives the changed one a new ID.
- `polar-config` says to set the organization once with `polar auth org <slug>`, and to check `polar auth whoami` before `draft` or `publish`, since the config file does not record its organization.
- `polar-config` adds `subscriptions.create` to the calls that take external IDs, for starting a free plan or a trial without a checkout. It needs `@polar-sh/sdk` 1.4.0 or later.
- `setup-polar` says when webhooks can be skipped: an app that reads subscriptions, benefits and meter balances from Polar when it needs them has nothing to sync.

## 0.3.2

- `setup-polar` suggests managing the catalog in the dashboard and offers the config file as a beta option, instead of leaving the choice of a recommendation to the agent.
- `polar-config` says that config files are in early beta and does not recommend one over the dashboard.

## 0.3.1

- `polar-migration` covers Polar's assisted Lemon Squeezy migration, including the license key check to ship before switching, instead of saying Lemon Squeezy has no automated migration.
- `polar-migration`: Stripe Connect platforms can migrate the subscriptions on their own account, and a plan with one add-on can move.
- `polar-integration` gives the correct webhook retry rule: up to 10 delivery attempts per event, and the endpoint is disabled after 10 consecutive failed events.

## 0.3.0

- New `polar-config` skill: manages the catalog as code with a billing config file (`polar.config.ts` or `polar.config.json`) and the `polar config` commands of the Polar CLI. It writes and edits the file, validates it, saves it to a draft and publishes it.
- New `polar-config-ci` skill: sets up CI for a billing config, so every pull request shows what it would change and a merge drafts or publishes it.
- `setup-polar` asks whether the catalog is managed in the dashboard or in a config file, and hands off to `polar-config` for a config file.
- `polar-integration` and `polar-testing` sell and test by external ID in projects with a billing config, using API version `2027-01`.

## 0.2.4

- `setup-polar` and `polar-integration` now start a first-time setup by asking whether you have a Polar organization, want the agent to create one, or will create it yourself, and suggest starting in sandbox.
- `setup-polar` and the README set agents up with `polar agent setup` from the Polar CLI instead of connecting the MCP server by hand.
- `setup-polar` and `polar-testing` no longer use `@example.com` email addresses, which Polar rejects at checkout.
- `polar-integration` tells agents to put the claim link and code in their reply, so the user can claim an organization the agent created.
- `polar-migration`: Stripe migrations are open to every organization that is ready to sell, so the skill no longer says they are rolling out gradually.

## 0.2.3

- Tell agents without a Polar account to read https://polar.sh/auth.md to sign up on their own in `polar-integration`.

## 0.2.2

- Update the Polar logo used by the plugins.

## 0.2.1

- Point access token instructions at the dashboard's new Settings → Access Tokens page in `polar-integration`, `polar-testing` and `setup-polar`.
- Offer `polar auth token` as a way to create the access token in the same skills.

## 0.2.0

- Update the skills to `@polar-sh/sdk` 1.x
- Rewrite `polar-migration` around Polar's assisted Stripe migration

## 0.1.0

- First release: the Polar MCP servers (`polar` and `polar-sandbox`) and the `setup-polar`, `polar-integration`, `polar-testing` and `polar-migration` skills, for Claude Code, Codex, Cursor, Gemini CLI and Antigravity.
