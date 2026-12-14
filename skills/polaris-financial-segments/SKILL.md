---
name: polaris-financial-segments
description: Analyze business-unit and geographic financial breakdowns, segment revenue contributions and changes across comparable annual, quarterly or year-to-date periods.
---

# Financial segments

Apply the shared answer standard in [Polaris research](../polaris-research/SKILL.md).

Resolve the organization, then call `get_financial_segments` with dimension, metric, years and reporting period. Defaults are annual business-unit revenue and pure segment scope. Paginate to establish a complete breakdown. Use [Financial performance](../polaris-financial-performance/SKILL.md) for a consolidated denominator or overall company result.

Match currency, units, fiscal year and actual reporting period dates before calculating changes or contribution shares. A fiscal-year label alone does not align quarter-end dates. Annual results, a discrete quarter and year-to-date observations are not additive alternatives. Preserve filing provenance and avoid summing repeated observations of the same segment-period-dimension.

Mixed breakdowns are opt-in. A segment crossed with products, customers or geography is a component of that segment; never add the intersection back to its parent. Do not assume differently named segments are stable across reorganizations or restatements. Geographic reporting can mean customer location, destination or assets depending on the filing; do not relabel it as customer nationality without evidence.

Give the supported amounts and explain any residual or reconciliation gap briefly. Missing or eliminated categories are not zero by default. Cite the returned organization/filing context and clearly label your arithmetic.

Reconcile to `get_interim_financials` for matching consolidated periods when available. Map six_months to half_year. Preserve eliminations and any remaining gap. Avoid mixing geographic and business-unit totals.
