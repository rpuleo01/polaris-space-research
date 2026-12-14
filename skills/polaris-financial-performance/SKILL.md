---
name: polaris-financial-performance
description: Analyze annual company financial results, revenue growth, profitability and peer comparisons using reported figures and filing provenance.
---

# Financial performance

Apply the shared answer standard in [Polaris research](../polaris-research/SKILL.md).

Resolve each named organization before `compare_organization_financials`. Specify the requested years; omit metric initially if its canonical code is unclear. Select from available metric codes, then retrieve the relevant observations. Paginate when the requested periods or peers exceed a page.

State fiscal year, currency and metric. Calculate growth as (new minus old) divided by old only when the baseline is nonzero and the periods, currency and consolidation scope match. Calculate margins only with a compatible numerator and revenue denominator. Report EPS per share. Do not add observations across filings or treat a parent and subsidiary as independent consolidated revenue.

Equal duplicate values have already collapsed. A conflicting-values result has no preferred estimate: give the alternatives with the relevant filing context and omit arithmetic that depends on choosing one. Missing financials do not imply no business activity. Answer the supported part of a comparison and identify the missing peer, year or measure briefly.

Cite the returned organization records and identify filing/accession context when useful. Filing identifiers are provenance locators, not permission to invent a document URL. Combine with [Organization assessment](../polaris-organization-assessment/SKILL.md) for business interpretation; financial outcomes alone do not establish technical capability or future investment returns.

For business-unit or geographic breakdowns, load [Financial segments](../polaris-financial-segments/SKILL.md) and use its period/dimension workflow rather than inferring a segment from a consolidated total.

For consolidated periods use `get_interim_financials` per orgId and fiscalYear with quarter, half_year or nine_months. Check actual start and end dates and accession numbers. Compare discrete quarters separately from cumulative periods. Include only matching currencies and definitions.
