---
name: procurement-brief
description: Rank government award recipients and awarding organizations across published space-industry procurement records. Use when asked which suppliers won the most awards, how award values compare, or how procurement totals break down by source-reported amount basis.
---

# Procurement brief

Follow the citation and coverage guidance in [Polaris research](../polaris-research/SKILL.md).

1. Set the award-date window, jurisdiction, and topic. Resolve named suppliers or awarding bodies with `resolve_entities` and use the returned organization IDs when appropriate. Call `summarize_government_contract_awards` with `groupBy` set to `supplier` or `awarder`. Pick `orderBy` to match the question: award count, award value, obligations, or ceiling.
2. Use the cohort `awardCount` for the total and the returned groups for rankings. Each linked joint-award party receives one award count, so group counts can overlap. Joint-award values enter the cohort once and are excluded from organization monetary totals. State the published scope and how many ranked groups were shown.
3. Read `valuesByBasis` and report the number of awards with USD values (`awardsWithUsd`) when ranking or totaling amounts. Use the directory's USD conversion for cross-currency comparison, and preserve the difference among award value, obligations and ceilings. Obligations are cumulative on awards in the cohort. Obligation flows during a period require transaction-date evidence. Leave unavailable amounts unreported.
4. Use `search_government_contracts` to find cited examples when useful. Label each example's amount basis and link to the returned record or original evidence. Use [Subcontract chains](../polaris-subcontract-chains/SKILL.md) for reported subcontract relationships.

**Try it** · Who won the most published US launch-services awards since 2024? Show how many awards have published amounts and cite two examples.
