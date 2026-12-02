# Migration plan

Write this plan before changing anything. Do not change code, create resources, cancel subscriptions or start a switch until the user has reviewed and approved it.

Current Polar documentation and the installed SDK types override this file and what you remember about Polar. If you cannot verify an API detail, label it unverified and ask. Never invent IDs, URLs, fields, event names or capabilities.

## 1. Discover the current integration

Inspect the repository and report:

- Framework, language, package manager, apps and deployment boundaries, including desktop apps, plugins or CLIs that ship to customers
- Authentication, and the immutable ID of the billable customer: a user, an account, a workspace or a team
- Whether billing belongs to a person, a team or both
- The old provider's checkout, portal, customer, subscription, product, price, webhook, scheduled-job and access code
- Database tables that store the old provider's IDs or billing state
- Webhook verification, deduplication, retries and dead-letter behavior
- How the application grants and revokes access
- Which system owns refunds, disputes, cancellations, invoices and support
- Trials, discounts, quantities, multiple items, manual invoices, metered prices, pauses, non-card payment methods or Connect accounts

For Lemon Squeezy, also report:

- Every place that calls its license API (`activate`, `validate`, `deactivate`): where it runs, what it stores (the key, the `instance_id`), how it caches results and how it behaves offline or when the API is down
- How the application delivers files and links to buyers
- Which shipped app versions are still in use and how fast customers update

Search for the provider's SDK calls, environment variables, webhook event names, provider IDs and access checks. Ask only what the repository cannot answer. Settle these before proposing changes:

1. What immutable internal ID represents the billable customer?
2. Can one customer have several customers or subscriptions at the old provider?
3. Must access continue while either system bills the subscription?
4. Which subscriptions should stay on the old provider?
5. Is this the Polar sandbox or production?

## 2. Identity and metadata

The application's immutable billable-customer ID is the Polar customer `external_id`, passed as `external_customer_id` on every new checkout. Don't use the old provider's customer ID unless it already is the application's canonical ID. Never overwrite an `external_id` that is set.

For new checkouts:

- Use checkout `metadata` only for values that belong on the resulting order or subscription.
- Use `customer_metadata` only for values that belong on the customer.
- Prefer stable keys such as `app_account_id`, `migration_batch_id` and `source_system`.
- Keep the canonical relationships in the application's database. Metadata is context, not the primary store.

## 3. Maps to keep

Adapt these to the existing database instead of adding duplicate tables.

**Customers**

- Canonical application customer ID
- Old provider's customer ID
- Polar customer ID and external ID
- When the mapping was verified

**Catalog**

- Canonical internal plan or SKU
- Old provider's product and price IDs (Lemon Squeezy: variant), paired with the Polar product and price IDs the import created
- Interval, currency and amount, used to verify the pairing
- When the mapping was verified

Imported products don't expose the old provider's IDs. Ask the user for the pairing when the code doesn't have it, and never join catalogs by name alone.

**Subscriptions**

- Canonical internal subscription or entitlement ID
- Old provider's and Polar's subscription IDs
- Polar subscription metadata: `provider` (`stripe` or `lemon_squeezy`) and `provider_subscription_id`
- The system that charges the subscription next
- Current period boundaries, migration result, last verification and last error

**Webhook receipts**

- Provider and environment
- The `webhook-id` header, under a unique constraint
- Event type and object ID
- Received, processed and failed timestamps
- Attempt count and last error

## 4. Webhooks

Pick the smallest set of Polar events that fits how the application grants access:

- `customer.state_changed` for a consolidated view of subscriptions and benefits
- `order.paid` for fulfillment after a successful payment
- `order.refunded` when refunds change access
- `subscription.updated` as a catch-all, or narrower lifecycle events when the transitions matter
- `benefit_grant.created`, `benefit_grant.updated` and `benefit_grant.revoked` only when Polar benefits drive access directly

Never treat `checkout.created` or `order.created` as proof of payment. Don't grant the same entitlement from several events unless one idempotent operation owns the decision.

Every handler needs signature verification, `webhook-id` deduplication, idempotency per object, out-of-order handling, retries, dead-letter behavior, safe logging and a way to reconcile through the API.

## 5. Coexistence and the switch

Record which system charges each subscription next. Never infer it from which IDs are set.

Before the switch:

- New customers buy on Polar.
- Existing subscriptions keep billing on the old provider.
- Access accepts a valid entitlement from either provider.
- Cancel, pause, resume and plan changes go to the system that currently bills the subscription.

During the switch:

- Make no plan change, cancellation, pause or resume on a subscription that is switching.
- Use Polar's migration page, under **Settings → Migrations**.
- Don't record Polar as the system that charges next from intent alone. `subscription.migrated` is the signal: match its `provider_subscription_id` to the source subscription, then reconcile with the Subscriptions API.
- Check that the application references the Polar product and price the import created.
- Compare status and current period boundaries before recording Polar as the system that charges next.
- Subscriptions that were skipped or failed keep billing on the old provider.

After the switch:

- Reconcile counts and IDs across the application, the old provider and Polar.
- Check that no moved subscription can still renew on the old provider.
- Check that every Polar subscription maps to one customer and one entitlement.
- Check paid periods, trial ends and that each subscription has a payment method.

## 6. Cleanup gates

Don't delete the old provider's code because the first batch moved. Require all of these first:

- No new checkouts on the old provider
- Exactly one billing system recorded per subscription
- No moved subscription still renewable on the old provider
- Both providers' webhooks understood for as long as both bill
- Scheduled jobs routed to the right billing system or retired
- Support able to find transactions from either era
- Past refunds and disputes still routed to the old provider
- The old provider's history kept for accounting
- Credentials revoked only after the final reconciliation

For Lemon Squeezy, also require that license key checks are answered by Polar for the shipped app versions that matter.

## 7. What the plan contains

Return:

1. Current architecture, with file paths
2. Unknowns and blockers
3. Identity and catalog maps
4. Metadata contract
5. Endpoint plan: verified reference, scope, call site and purpose for each call
6. Webhook plan: local transition, idempotency key and recovery for each event
7. Phased implementation with the gates for the switch and for cleanup
8. Schema changes, backfills, uniqueness constraints and rollback
9. Testing: automated, sandbox, reconciliation and failure cases
10. Risks: double billing, duplicate or lost access, conflicts, missing cards, stale events and premature cleanup

For Lemon Squeezy, add the design of the license key check, with every call site it replaces, and test the fallback in both directions.

Label every recommendation as **Observed** in this repository, **Documented** in current Polar docs or SDK types, or **Proposed**.

End with the smallest safe slice to implement first. Wait for approval before editing code or changing billing state.
