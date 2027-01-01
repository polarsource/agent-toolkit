---
name: polar-config
description: |
  Manage a Polar catalog as code with a billing config file (polar.config.ts or polar.config.json) and the "polar config" commands of the Polar CLI. Use this skill whenever the user wants to: (1) create or edit a Polar billing config; (2) add or change meters, benefits, products or prices in it; (3) write the config from their app's pricing; (4) check what would change, save it to the draft or publish it with polar config validate, draft or publish; (5) fix an issue those commands report; (6) retire a meter, benefit or product with deprecated and polar config prune; (7) generate the config's names for application code with polar config types. To run these commands from CI, use the polar-config-ci skill.
---

# Polar billing config

A billing config is one file that declares an organization's meters, benefits and products. The Polar CLI compares the file with what is on Polar, then drafts and publishes the difference, so a pricing change is reviewed like any other code change.

| File | For |
| --- | --- |
| `polar.config.ts` | JavaScript and TypeScript projects |
| `polar.config.json` | Every other project: Python, Go, Ruby, PHP and so on |

A Python project uses the JSON file, plus a generated file of names for its code (Step 5).

The other way to manage a catalog is the dashboard, which every organization uses until config is turned on. Use this skill when the project has a config file or the user asks to manage the catalog in code. Don't move an organization to a config file on your own: mention it when it fits and let the user choose.

## Who decides what

You do the engineering: write the file, run the commands, fix what they report. The user decides the business.

- Never invent a product, a price, a currency, a billing interval or a benefit. Take them from the app (the pricing page, plan constants, existing checkout code) or from the user. If the app shows no pricing, ask.
- Pass `--json` to every `polar` command you run, and read its fields, not its text. Each step below lists them. Tell the user the result in your own words, with amounts as money: `price_amount: 2500` is $25.00, and a metered `unit_amount` is in cents too.
- `validate` changes nothing. Run it as often as you need.
- `init`, `draft`, `publish` and `disable` change the organization. Run each only after the user has said yes to what it will do.
- A user who asked for the change and told you to go ahead without them has already said yes to what they asked for. Run the commands, then report what each one did. Still stop for anything they did not ask for, such as a removal or a price change `validate` reports that was not in the request.
- Work in sandbox until the user asks for production.

## Step 1: Find the config

Look for `polar.config.ts` or `polar.config.json` in the project. If there is one, go to Step 2.

If there is none, `init` writes it from the organization's existing meters, benefits and products. Tell the user what it does and wait for a yes:

- It turns on config for the organization. From then on products and benefits are edited in the file, not in the dashboard. `disable` undoes this, but only until a second catalog version is published.
- Existing meters, benefits and products without an external ID get one. The config refers to them by that ID from then on.
- The existing products and benefits are published as the first catalog version, `v1`, unless one is already live. Nothing a customer sees changes. `validate` then shows `live` as `v1`, and a `publish` right after `init` returns `published: false` because there is no draft yet.

The commands in this skill need the Polar CLI: `npm install -g @polar-sh/cli`.

```bash
polar auth whoami --json
polar config init --json
```

`whoami` returns the active `organization`, with its `slug` and `environment`, and the signed-in `environments`. When the account has several organizations, run `polar auth org <slug>` once to make one active for every command; `--org <slug>` overrides it for a single command. The config file does not record which organization it belongs to, so before `draft` or `publish` check that `whoami` shows the right one, and ask the user when you cannot tell.

If the CLI is not signed in, and the user has not already told you in `setup-polar`, ask whether they have a Polar organization:

- **They have one.** They run `polar auth login --sandbox`, which opens a browser.
- **An earlier session created it and it is not claimed yet.** Look in the project for the credentials that session saved: a file holding an `identity_assertion` and a `claim_token`. Get an access token from the assertion (Step 3 of [auth-sandbox.md](references/auth-sandbox.md) or [auth-production.md](references/auth-production.md)) and carry on with it. Don't sign up again: a new identity can't reach the first one's organization.
- **They don't.** Create it yourself, so they don't have to sign up first. Polar supports the auth.md spec: follow [auth-sandbox.md](references/auth-sandbox.md) for sandbox or [auth-production.md](references/auth-production.md) for production, sign up on your own, ask what to call the organization and create it with `POST /v1/organizations/` (a `name` and a `slug`). Then run this skill's commands with your access token: `POLAR_ACCESS_TOKEN=<access token> POLAR_ENVIRONMENT=sandbox polar config init --json`. The token lasts one hour: when a command says it was rejected, get a new one from the same `identity_assertion`, don't run `polar auth login`. A `401 Unauthorized` on customers, orders, subscriptions, customer sessions, webhooks or reading events is different: those endpoints are closed until the claim, and a new token doesn't open them. Save the `identity_assertion` and the `claim_token` in a file in the project that git ignores, and tell the user where it is: a later session needs them to carry on, and the claim needs the token. Once the catalog is in place, hand the organization over with a claim: ask for the email address the user will sign in with, and put the full `verification_uri` and the `user_code` in your reply, copied exactly. After the claim, use the access token it returns; the old one stops working. Until the claim succeeds the user can't open the organization in the dashboard, so don't give them a dashboard link before then. Only if they ask to create it themselves, send them to <https://sandbox.polar.sh/start>, then they run `polar auth login --sandbox`.

`init` picks the format from the nearest project file: TypeScript with a `package.json`, JSON with a `pyproject.toml` or with neither. Pass `--format ts` or `--format json` to choose. For TypeScript it also installs the package the config imports.

When the config file is already there, `init` never overwrites it. For an organization with no catalog and config still off, it turns config on and saves the file to the draft (`status` is `kept`). When config is already on, it fails with "already exists". Don't work around it: the file is the config, go to Step 2. When config is off and the organization already has a catalog, it fails with "already exists" too: ask the user before you move the file aside, run `init` to import that catalog into a new file and bring the old file's changes over.

Read the result:

| `status` | What to do |
| --- | --- |
| `written` | The file is at `file`. Tell the user what `imported` counts and list everything in `skipped`: those resources stay on Polar as they are and are not in the file. For a new organization the sections are empty; Step 2 shows what goes in them. |
| `external_ids_required` | Nothing was written. Show the user the suggested IDs in `external_ids`. Run `polar config init --json --confirm` to accept them all, or pass `--external-id <id>=<external ID>` for each one they want to name. |

## Step 2: Edit the file

Three rules hold in both formats:

- **The external ID is the identity.** It is the key in TypeScript and the `external_id` field in JSON, and it is how Polar matches an entry to an existing resource. Changing it removes the old resource and creates a new one, so never rename one. To change what customers see, change the name.
- **External IDs** start with a letter or digit and contain only letters, digits, `.`, `_`, `:` and `-`. Prefer snake_case: it stays a valid name in generated code.
- **A section you leave out is left alone. A products section you include is the whole catalog:** an entry missing from a section you include is left out of the next catalog version, and `"products": []` takes every product off sale. `validate` lists these as `removed`, with `reason: "missing"`. Nothing is deleted on Polar and customers keep what they have, but treat every removal `validate` reports as something the user must have asked for. The same holds inside `settings`: see Settings below.

One limit also holds in both: a credits benefit covers one meter. For an allowance shared by several meters, such as 500 images a month whether standard or HD, count the allowance in the app and send only the usage beyond it as events.

### The file's format

Read the reference for the format the project uses before you edit, and only that one:

- **`polar.config.ts`:** [typescript.md](references/typescript.md). The helpers each section receives, a full example, and what meters, benefits, products and prices take.
- **`polar.config.json`:** [json.md](references/json.md). The `$schema` line, a full example, how money is written, and the rules for each section.

### Settings

`settings` holds organization-wide settings in four groups: `payments` (the default `currency`, and `tax`: `location`, `inclusive` or `exclusive`), `subscriptions`, `customerPortal` and `customerNotifications`. Keys are camelCase in TypeScript (`allowMultipleSubscriptions`) and snake_case in JSON (`allow_multiple_subscriptions`). Settings take effect on `publish`.

- **A file with `settings` describes every setting.** One it leaves out goes back to its default, and `validate` shows that reset as a change. A file with no `settings` section leaves the organization's settings alone.
- **`init` and `reset` write only the settings that differ from their default**, and an empty `settings` when none do. So a short or empty section is correct: never delete the section or a line in it to tidy up, and never add a setting the user did not ask for.

For the settings in each group, read the package's types in TypeScript; in JSON, read the schema at the file's `$schema` URL.

## Step 3: Validate, fix, show

```bash
polar config validate --json
```

- `entries` lists each resource by `section` and `id`, with an `action` of `created`, `updated`, `unchanged` or `removed`, and for a change the `diff` of each `field`, `before` and `after`.
- `issues` lists problems with a `severity` (`error` or `warning`), a `code`, the `path` of the entry (`meters.tokens.name`), a `message` and the `location` in the file.
- `live` is the live catalog, as `id` and `name` (its version), or `null`.
- `draft` is the unpublished draft, or `null`: `drift` lists changes in the file that the draft lacks (`null` when the file has errors), `conflicts` changes the draft has that the file lacks (Step 4).

Fix every issue with severity `error` in the file and validate again. Show every warning to the user and act on it. "No events with this name have been received yet" is expected until the app sends that event; check the event name for a typo, then move on. `new_version_id` means publishing gives an existing product, benefit or meter a new Polar ID: its `message` names the current ID and the external ID to use instead (Step 5).

If `validate` reports a change to something you did not touch, the file is out of date with Polar. Stop and show the user instead of drafting over it.

Then tell the user in plain words what would be created, updated and removed, with the old and new value of every price that changes.

When an existing product, benefit or meter is updated, publishing gives it a new Polar ID. Before you show the plan, search the app for its current ID: an env variable such as `POLAR_PRODUCT_ID`, or the ID itself in code or `.env` files. If the app uses one, say in the plan that publishing will break that code, and include switching it to the external ID (Step 5) as part of the change, so the user's yes covers both.

## Step 4: Draft, then publish

Ask before each command, unless the user already said yes to this change and told you not to wait for them (Who decides what). `--confirm` skips the CLI's own question, which a shell without a terminal cannot answer, so the user's yes to you is the confirmation.

```bash
polar config draft --confirm --json
polar config publish --confirm --json
```

Their output says what happened; no need to validate again to confirm:

- `draft` saves the file to the draft catalog; nothing a customer sees changes yet. `status` is `applied`, `rejected` (the file has errors, in `issues`) or `conflict` (below). With `applied`, `entries` are as in `validate`, `issues` holds any warnings and `draft` is the draft catalog as `id` and `name`.
- `publish` makes the draft live: new checkouts sell it. Existing customers stay on the version they bought. `published` is `true` when the draft went live, `false` when there was none. `live` is the live catalog, whose `name` is its version (`v1`, `v2`, ...), and `draft` is now `null`. There is no `status` or `version`.

`draft` stops with `"status": "conflict"` when the draft on Polar has changes the local file lacks, such as a teammate's change drafted from a copy of the file they have not committed. Carrying on would throw those away. `conflicts` lists them like `entries`: `action` is what the draft did, and `diff` goes from the file's value (`before`) to the draft's (`after`). Don't pick a way out yourself: show the user that list and ask which of these they want.

- `polar config draft --force --confirm --json` makes the draft on Polar match the local file and discards the other changes.
- `polar config reset --confirm --json` rewrites the local file to match Polar: the draft when there is one, the live catalog otherwise (`source`). It replaces the whole file, so comments and anything not on Polar are lost.

`publish` needs the owner or admin role. If it says "You don't have permission to publish the catalog", tell the user an owner or admin has to publish.

`validate`, `draft` and `publish` read the organization's catalogs first, which needs the `catalogs:read` scope, and `publish` also needs `catalogs:write`. If a command fails because one of them is missing, the login predates these scopes: ask the user to run `polar auth login --sandbox --new-session` (or `--production`). Without `--new-session` the CLI keeps the saved session and its scopes. Signing in again can change the active organization, so check `polar auth whoami --json` afterwards. With an access token, the token needs that scope.

Between `draft` and `publish`, four things look wrong and are not:

- `validate` still lists the drafted changes in `entries`, because it compares the file with the live catalog. `draft.drift` is empty once the draft has them.
- `draft` run again reports the same entries as created or updated.
- A meter new in the draft counts no usage, and moves no customer's balance, until `publish`: publish before you test usage.
- Each `publish` makes a new catalog version (`v1`, `v2`, ...) and gives a changed product a new ID on Polar. The old one stays for its customers, which is why code uses external IDs (Step 5).

`publish` ships the draft, not the file. Before publishing, run `validate` and publish only when `draft.drift` is `[]`. If it lists changes, the file changed after the last `draft`: run `draft` again first. If the user took a change back after it was drafted, it shows up there too: say so and show them; do not publish over it.

When the user asks for production, a separate organization with its own catalog, have them run `polar auth login --production` and check `polar auth whoami --json`. Config is turned on for each organization separately, and `validate` and `draft` fail with "Config is not enabled" until it is, so run `polar config init --json` there first, with the same file in place (Step 1). Then repeat Steps 3 and 4 with the same file.

## Changing and retiring

| The user wants to | Do this |
| --- | --- |
| Rename what customers see | Change the name. Keep the key. |
| Change a price | Edit it, draft and publish. Existing subscribers keep their price. |
| Stop selling a product | Mark it deprecated, draft and publish. Don't delete the entry: a product with active subscriptions that is missing from the file is an error. |
| Change what a meter counts | Change the filter or aggregation, draft and publish. Keep the key: Polar creates a new version of the meter under the same external ID. The old version keeps counting for the customers who have it, and what they were billed doesn't change. |
| Clean up the file | Run `polar config prune --confirm --json`. It removes deprecated entries nothing uses any more and changes nothing on Polar. `entries` lists every deprecated one with its `customers_count` and `referenced_by`; `removed` says whether the file changed. |

Deprecate with `.deprecated()` in TypeScript and `"deprecated": true` in JSON. A deprecated entry stays for the customers who have it, and nothing new can use it. A live product cannot grant a deprecated benefit: take the benefit out of the product's list first.

## Step 5: Names for application code

Application code refers to the config by external ID, never by a Polar ID: each published change gives a product, benefit or meter a new Polar ID, and a stored one goes stale.

Before you write or change application code that calls Polar, read [application-code.md](references/application-code.md). It covers `polar config types`, which writes the external IDs and event names as constants for a JSON config, the API version that takes external IDs (2027-01), and what to pass for each call in place of a Polar ID.

## Step 6: Review and release from CI

Once the config is in the repository, CI can show every pricing change on its pull request and save or publish it when it merges. Set this up only when the user asks, with the `polar-config-ci` skill.

## After the catalog is live

To sell the products, hand off to `polar-integration` for the Checkout, Customer Portal and Webhooks endpoints, following "Projects with a billing config" in its Checkout recipe so the app sells by external ID, and to `polar-testing` to try them in sandbox. `polar-integration` is written for TypeScript; in another language, build the same endpoints from the SDK docs and the [API reference](https://polar.sh/docs/api-reference), with the external IDs from Step 5.

In a test checkout, use a customer email on a domain that can receive mail. Polar rejects `@example.com` and made-up domains.
