---
name: polaris-government-budgets
description: Compare government space budgets, agency funding, linked program allocations, commitments, appropriations, revisions, requests and execution.
---

# Government budgets and funding

Apply the shared answer standard in [Polaris research](../polaris-research/SKILL.md). Use only tools available in this connection. State any material evidence gap.

Use `get_space_budget` by country and fiscal year. Lead with the supported amount, year, currency, stage and scope. Check availableYears before substituting a year and label any substitution. Keep verifiedEnactedHeadlineLines separate from executionHeadline. State scope_label and material exclusions. A headline ID identifies an aggregate. Use budget_line_ids to trace its contributors. Never rank a row unless ranking_eligible is true and the compared bases match. Require yoy_eligible and matching prior contributors for headline changes. Retrieve each year of a trend and keep the institutional perimeter constant. Explain available components when a national total is missing. Never invent zero.

A reviewed annual comparison may cover a specific subset of the exploratory input. Identify its exact contributors, scope and exclusions. Avoid claiming whole-government coverage. The review is pinned to the full exploratory input, including omitted lines. If that input changes, withhold the comparison until re-reviewed. Do not drop unqualified lines automatically to create a total. The profile may still expose underlying lines and different measures while the full total is held. Preserve multi-year envelopes, annual tranches, commitments and payments separately.

For program attribution use `get_program_funding` with countryIso2, yearStart and yearEnd, up to eleven years per call. Resolve programId with `find_space_programs` for named programs. Follow nextOffset. Cite the link and observation. Only observations contains qualified figures. Label reportedObservations as research-only evidence, retain their stage, and exclude them from totals and growth. A missing observation means the amount is unavailable. Deduplicate budget_line_id across programs and sources. Never divide a shared line equally without a documented allocation. Keep native currency, payment and commitment bases, accounting scope, stage and parent hierarchy intact.

Compare only compatible coverage, measure and component series. Use current typed accounting_basis, period_kind, stage and yoy_comparison_key. Historical scope_key, comparison_key and review_accounting_basis provide context only. Report coverage changes and reconciliation adjustments separately. Never add parent totals to breakdowns or treat multi-year envelopes as annual expenditure. For genuine growth require a stated deflator, base year and comparable inputs. Use the country assessment only for context.
