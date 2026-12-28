---
name: price-comparison
description: Compare published launch rates, sourced launch-service prices, and reviewed spacecraft costs. Use when benchmarking dedicated launches or rideshare, interpreting price per kilogram, or comparing spacecraft unit costs with documented scope and currency.
---

# Price comparison

Follow the citation and coverage guidance in [Polaris research](../polaris-research/SKILL.md).

1. Call `compare_launch_prices_and_spacecraft_costs` separately for each relevant `kind`: `launch_list_price` for published offers, `launch_service` for launch-service price evidence, and `spacecraft_cost` for reviewed spacecraft costs. Use `serviceTypes` only with `launch_list_price`. Filter by `priceBasis` when the user asks for a per-launch, per-kilogram, or per-unit figure.
2. Give the original amount and currency, the price basis, vehicle or spacecraft configuration, what the price covers, and the source. Show the effective date if given and label the publication date separately. If an amount is inflation-adjusted, give the reference year. Keep reported amounts, ranges, and estimates identifiable.
3. Compare like scopes directly. For a rideshare offer, show minimum package size and price separately from any marginal rate. Calculate a scenario price only when the record supports the calculation, and state the payload mass and assumptions. For a spacecraft cost, preserve which units or scope the source prices, such as recurring production, a single unit, or a combined program and development figure.
4. Give a short practical reading of the comparable observations. If an effective date or included service is missing, mark it as unreported. Link to the original evidence or returned price record for each observation.

For a specific launcher use its variant ID as subjectId. When isFamilyFallback is true, label the amount as a family rate beside the figure. A shared rate can appear under several applicable variants. Count each pricingId once across searches. Never present it as a separate quote for each configuration.

**Try it** · Compare published rideshare and dedicated launch rates, including original currency, date, and what each rate covers.
