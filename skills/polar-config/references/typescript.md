# TypeScript config (`polar.config.ts`)

Each section is a function that receives its helpers and returns the entries by key. Amounts are in the currency's major unit: `usd(29)` is $29.00. Every price in a product must list the same currencies.

```ts
import { defineConfig, eq, eur, perThousand, usd } from '@polar-sh/config'

export default defineConfig({
  meters: ({ meter }) => ({
    api_calls: meter('API calls').where(eq('name', 'api_call')).count(),
    tokens: meter('Output tokens')
      .where(eq('name', 'completion'))
      .unit('token')
      .sum('output_tokens'),
  }),
  benefits: ({ flag, credits }) => ({
    priority_support: flag('Priority support'),
    included_calls: credits('Included API calls').meter('api_calls').units(1000),
  }),
  products: ({ product, free, fixed, meter }) => ({
    free: product('Free').prices(free()).recurring('monthly'),
    pro: product('Pro')
      .prices(
        fixed().amount(usd(29), eur(27)),
        meter('api_calls')
          .flat()
          .amount(perThousand(usd(2)), perThousand(eur(1.9))),
      )
      .recurring('monthly')
      .grants(['priority_support', 'included_calls']),
  }),
})
```

- **Meters** filter events with `eq`, `ne`, `gt`, `gte`, `lt`, `lte`, `like`, `notLike`, `and`, `or`, then aggregate with `.count()`, or `.sum`, `.avg`, `.min`, `.max` or `.unique` of a property. `eq('name', 'api_call')` matches the event name. A config with an `events` section (a schema per event) selects events with `.on(events.api_call)` instead; follow whichever the file uses.
- **Benefits** are `flag(name)`, a feature the app checks, or `credits(name).meter(key).units(n)`, usage included before a metered price charges. Add `.rollover()` to carry unused credits over.
- **Products** take `.prices(...)`, then `.recurring('monthly')`, `.recurring('yearly')`, `.recurring(3, 'months')` or `.once()`, and optionally `.grants([...])`, `.trial(14, 'days')` and `.description(text)`.
- **Meter cycle.** A recurring product bills usage once per billing period. For a shorter cycle, such as monthly usage on a yearly plan, add `.meterCycle('monthly')` or `.meterCycle(3, 'months')`: usage is invoiced, meters reset and credits are granted on that cycle. It must divide the billing period evenly.
- **Metadata.** `.metadata({ plan: 'pro', monthly_images: 500 })` on a meter, benefit or product stores values the app reads back from the API as `metadata`: up to 50 strings, numbers or booleans. Call it once per entry.
- **Prices** are `free()`, `fixed()`, `seats()`, `units()` and `meter(key)`. Tiered prices use `.graduated(...)` or `.volume(...)` with `tier()`. A product takes at most one fixed or free price, one seat-based or unit-based price, and one price per meter; anything else is a type error.

The package is fully typed. For anything not shown here, read its type declarations in `node_modules` rather than guessing: a wrong helper or an unknown meter or benefit key is a type error.
