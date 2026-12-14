---
name: polaris-government-programs
description: Research national space programs, country roles, capability timelines, operational access, future milestones and agency or program budgets, including funding stages.
---

# Government programs and budgets

Apply the shared answer standard in [Polaris research](../polaris-research/SKILL.md).

For named programs and milestones start with [Space program intelligence](../polaris-space-programs/SKILL.md). For access, roles, history and future targets start with [National capabilities and timelines](../polaris-national-capabilities/SKILL.md). For funding use [Government budgets and funding](../polaris-government-budgets/SKILL.md). Omit budget commentary on capability-only requests. The assessment fallback below applies when the specialized tools are unavailable or policy context is needed.

## Programs, capability history and plans

For assessment context use `get_government_space_programs` with countryIso2 for a dated country assessment. Use a short keyword for query and retry without it if necessary. The programs array contains selected assessment findings. programCount counts matching findings, including repeated programs. The tool returns at most 50 and has no program offset. Check programsTruncated. The rows array and totalCount describe budget results. fiscalYear selects budget data only. Never infer an inventory, historical status or national absence from this response.

For named programs, role comparisons, dates, roadmaps or incomplete findings, check the current Polaris country citation and the [program directory](https://www.polarisintelligence.co/programs) when browsing is available and permitted. Filter by country and program, follow the canonical program link and inspect the relevant sources. Use the country capability view for the attributed provider and the program history for the subject's milestones. Prefer reviewed corrections and retain the dates of older assessments. Programs and assessments are outside the supported entity types for `get_evidence`. Cite only records actually inspected. If limited to connector data, give supported findings and state the specific gap. Omit funding commentary unless asked.

### What the country can do

For each function identify the program that delivers it, the country's role and the relevant period. Separate national or joint operation, service access and tasking rights. Hosting, research, manufacturing and partner participation alone establish only those contributions. Leave unconfirmed roles unresolved. A payload can use a launch service without providing it. Distinguish image acquisition from processing. Count unique programs within each role and disclose overlaps across roles.

### When it was available

Separate dated activities from continuing availability. Check the exact country, program, capability and role. Respect documented periods, reviewed estimates and evidence of cessation or replacement. A quiet year inside a supported period can still have access. A single demonstration establishes that occurrence only. Outside the supported interval, report uncertainty. Keep unclassified history as context. Group duplicate reports of a milestone and cite the supporting evidence.

### What is planned

Separate announcements, approvals, contracts, demonstrations and operational delivery. Distinguish the announcement date from the target window and the actual event. Preserve date precision and mark estimates. Group one milestone spanning several capabilities or years once. Separate upcoming, elapsed but unconfirmed and undated targets. Check later evidence before calling a plan completed, delayed or cancelled. Exclude superseded claims from current conclusions.

## Funding

Use `get_space_budget` for funding questions, with country and fiscal year when supplied. Check availableYears and clearly label any substitute year. Where available, distinguish verifiedEnactedHeadlineLines from executionHeadline. Require direct support before attributing a line to a specific program. An agency allocation or similarly named budget line alone cannot establish that program's cost.

For budget questions, lead with the figures that can be established. State fiscal year, currency, funding stage and what each figure covers. A useful partial answer can give agency allocations, program envelopes or requested amounts, followed by one sentence about the missing national total or requested-year figure. Do not stop at “no data” when supported numbers exist. Paginate or narrow by the relevant agency/program when needed.

Use the returned source interpretation to explain the measure. AE commitments and CP payment appropriations or budgetary liquidations are separate measures; preserve country-specific terminology. Liquidations alone do not certify cash disbursement. Keep multi-year envelopes separate from annual appropriations, and actual expenditure separate from requests and plans. Do not add parent totals and their components, duplicate economic/program breakdowns, or different accounting perimeters. Only the verified headline lines support a reconciled enacted national total; other figures remain useful with their own scope. Keep any conflicting figures explicit until their basis is established.

Cite the relevant line sources and any assessment actually used. If only a portion can be established, answer that portion in a short sentence and state the missing business fact. Keep budget reconciliation mechanics out of the normal answer.

## Budget trends

Retrieve each requested fiscal year separately. Compare reconciled headline values with matching scope, phase, currency and institutional perimeter. Keep actual, enacted, revised and requested figures separate. Identify changes in departmental coverage. For real growth require a consistent price index and base year or explicitly constant-price observations. Where unavailable report nominal changes by country, with no real-growth ranking.
