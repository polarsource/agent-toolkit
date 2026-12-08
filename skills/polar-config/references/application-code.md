# Names for application code

Application code refers to the config by external ID: the product to sell, the benefit to check, the meter to read, the event to send. A typo in one of those strings fails silently at run time.

With a JSON config, generate them:

```bash
polar config types --json
```

It writes one file (`file`, with `status` `written` or `unchanged`) next to the config with the external IDs and event names as constants and types. For a Python project that is `polar_types.py`:

```python
from polar_types import Benefits, Events, Meters, Products

Products.pro          # "pro"
Events.api_call       # "api_call", from the meters' filters
```

- The language comes from the project (`pyproject.toml`, `requirements.txt`, `setup.py` or `Pipfile` means Python). Pass `--language py` when it cannot tell. Python is the only language so far; in another language, use the external IDs as plain strings.
- `--out src/myapp/polar_types.py` puts the file elsewhere. It never replaces a file it did not write.
- Run it again after every change to the config, and commit the file. `polar config types --check` writes nothing and fails when the file is missing or out of date; add it to CI, with the same `--out` if you used one.
- Never edit the generated file.

The API takes external IDs, and returns them, only from version 2027-01. Import the client from `polar.v2027_01` in Python or `@polar-sh/sdk/2027-01` in TypeScript, and pass the generated names where you have them, such as `external_products=[Products.pro]`.

- **Without an SDK**, send the header `Polar-Version: 2027-01` with every request. Without it the API answers in its current version, which has no external IDs. The OpenAPI spec for this version is at <https://polar.sh/docs/openapi/2027-01.openapi.json>.
- **Webhooks** have their own API version, set on the endpoint. Create the endpoint with 2027-01, or its payloads carry no external IDs.

## Never store a Polar ID for something in the config

Products, benefits, meters and custom fields are versioned: each published change gives one a new Polar ID; its external ID (a custom field's slug) stays the same. A stored Polar ID goes stale: a checkout with an old product ID fails with "Product is no longer sold", and an old benefit or meter ID won't match what new customers get.

Never keep one in the app's code, config or env file (no `POLAR_PRODUCT_ID`) or paste in the new ID after a publish. Pass the external ID; Polar resolves it to the version on sale:

| The app wants to | Pass |
| --- | --- |
| Sell a product | `external_products` to `checkouts.create` |
| Change a subscription's plan | `external_product_id` to `subscriptions.update` |
| Start a free plan or a trial without a checkout | `external_product_id` and `external_customer_id` to `subscriptions.create`, in `@polar-sh/sdk` 1.4.0 or later. The customer must already exist |
| Check or grant a customer's benefit | `external_benefit_id` to `benefitGrants.list` or `benefitGrants.create` |
| Read or credit a customer's meter | `external_meter_id` to `customerMeters.list` or `customerMeters.credits` |
| Filter subscriptions, orders, checkouts or metrics by product | `external_product_id` |
| Fetch the product, benefit or meter itself, such as the prices on a pricing page | `external_id` and `catalog_status: "live"` to `products.list`, `benefits.list` or `meters.list` |

```ts
import { createPolar } from "@polar-sh/sdk/2027-01";

const polar = createPolar({ accessToken: process.env.POLAR_ACCESS_TOKEN! });
const { items } = await polar.products.list({ external_id: "pro", catalog_status: "live" });
const pro = items[0]; // the version on sale, or undefined when "pro" is not live
```

In Python: `polar.products.list(external_id=Products.pro, catalog_status="live").items`. The token needs a read scope, such as `products:read`.

Keep `catalog_status: "live"`: without it the list also returns retired and drafted versions, even with `is_archived: false`.

- **Compare external IDs on what Polar returns.** Subscriptions, orders and grants keep the version bought, so their Polar IDs may be old: check a plan with `subscription.product.external_id`. Customer state has `external_product_id` on `active_subscriptions`, `external_benefit_id` on `granted_benefits` and `external_meter_id` on `active_meters`.
- **Custom fields.** `custom_field_data` is keyed by slug, which never changes.
- **Checkout links.** Prefer a checkout session per purchase. For a link, keep only its URL, which publish points at the new version. Creating one takes product IDs only, so fetch the current one first.
