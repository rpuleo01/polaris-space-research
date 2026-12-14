---
name: polaris-government-budgets
description: Compare government space budgets, agency funding, linked program allocations, commitments, appropriations, revisions, requests and execution.
---

# Government budgets and funding

Apply the shared answer standard in [Polaris research](../polaris-research/SKILL.md). Use only tools available in this connection. State any material evidence gap.

Use `get_space_budget` by country and fiscal year. Lead with the supported amount, year, currency, stage and scope. Check availableYears before substituting a year and label any substitution. Keep verifiedEnactedHeadlineLines separate from executionHeadline. Retrieve each year of a trend and keep the institutional perimeter constant. Explain available components when a national total is missing. Never invent zero.

For program attribution use `get_program_funding` with countryIso2, yearStart and yearEnd, up to eleven years per call. Resolve programId with `find_space_programs` for named programs. Follow nextOffset. Cite the link and observation. A missing observation means the amount is unavailable. Deduplicate budget_line_id across programs and sources. Never divide a shared line equally without a documented allocation. Keep native currency, payment and commitment bases, accounting scope, stage and parent hierarchy intact.

Compare only compatible scope_key, comparison_key, measure and component series. Report coverage changes and reconciliation adjustments separately. Never add parent totals to breakdowns or treat multi-year envelopes as annual expenditure. For genuine growth require a stated deflator, base year and comparable inputs. Use the country assessment only for context.
