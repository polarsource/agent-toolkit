# JSON config (`polar.config.json`)

The file is one object. From CLI 3.6.0, `init` starts it with a `$schema` line that names its API version: keep it, and add it to a file without one. Each section is a list, and each entry carries its `external_id`. Entries refer to each other by external ID: a benefit names its `meter`, a product lists its `benefits`.

The first key is about the file, not the catalog, and `init` writes it. `$schema` is the address of the file's JSON Schema:

- Editors use it to autocomplete fields and flag mistakes.
- Its `version` is the Polar API version the file is written for. The CLI sends it as the `Polar-Version` header, so the file keeps meaning the same when Polar's current API version changes.

Keep the line, and add it to a file that has none. Change the version only when the user asks to move the file to a newer API version.

```json
{
  "$schema": "https://api.polar.sh/v1/config/schema?version=2027-01",
  "meters": [
    {
      "external_id": "api_calls",
      "name": "API calls",
      "filter": { "conjunction": "and", "clauses": [{ "property": "name", "operator": "eq", "value": "api_call" }] },
      "aggregation": { "func": "count" }
    }
  ],
  "benefits": [
    {
      "external_id": "priority_support",
      "description": "Priority support",
      "type": "feature_flag"
    },
    {
      "external_id": "included_calls",
      "description": "1,000 API calls a month",
      "type": "meter_credit",
      "properties": { "meter": "api_calls", "units": 1000, "rollover": false }
    }
  ],
  "products": [
    {
      "external_id": "free",
      "name": "Free",
      "recurring_interval": "month",
      "prices": [{ "amount_type": "fixed", "price_currency": "usd", "price_amount": 0 }],
      "benefits": []
    },
    {
      "external_id": "pro",
      "name": "Pro",
      "recurring_interval": "month",
      "prices": [
        { "amount_type": "fixed", "price_currency": "usd", "price_amount": 2900 },
        { "amount_type": "metered_unit", "price_currency": "usd", "meter": "api_calls", "unit_amount": "0.2" }
      ],
      "benefits": ["priority_support", "included_calls"]
    }
  ]
}
```

**Money is in cents, and this is where JSON configs go wrong.** There are no helpers like `usd(29)`, so check every amount twice, and read each one back against what the user said.

| Field | Written as | Example |
| --- | --- | --- |
| `price_amount` on a fixed price | Whole cents, a number. `0` is free. | `2900` is $29.00 |
| `unit_amount` on a metered or tiered price | Cents per unit, a string, fractions allowed | `"0.2"` is $0.002 per call, so $2 per 1,000 |
| `cap_amount` | Whole cents, a number | `10000` caps the charge at $100.00 |

- **Meters.** In a filter clause, the `property` `name` is the event name; any other property is read from the event's metadata.
- **Products.** Leave `recurring_interval` out for a one-time purchase. It can't change once the product exists, and a metered price needs a recurring product.
- **Meter cycle.** A recurring product bills usage once per billing period. For a shorter cycle, such as monthly usage on a yearly plan, set `"meter_interval": "month"` on the product (`day`, `week`, `month` or `year`, with an optional `meter_interval_count`): usage is invoiced, meters reset and credits are granted on that cycle. It must divide the billing period evenly.
- **Metadata.** `"metadata": { "plan": "pro", "monthly_images": 500 }` on a meter, benefit or product stores values the app reads back from the API as `metadata`: up to 50 strings, numbers or booleans.
- **Prices.** A free plan is a fixed price of `0`. A tier's `bound` is the last unit it covers, and the last tier has none.
- **Several currencies.** Add one price object per currency. Every currency must have the same set of price types.

Unknown keys, comments and trailing commas are rejected. For anything not shown here, read the schema at the file's `$schema` URL rather than guessing: it lists every field, its type and the values it accepts. Then run `validate`, which also checks what the schema cannot, such as a price naming a meter that does not exist. When the organization already has resources, the entries `init` wrote are the most reliable examples.

If `validate` reports `$schema` as an extra input, the CLI is older than this key: run `polar update` and validate again.
