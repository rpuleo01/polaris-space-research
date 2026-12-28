---
name: polaris-contracts-procurement
description: Find government contract awards, suppliers, awarding agencies and procurement relationships in the space industry, with correct interpretation of award values and spending.
---

# Contracts and procurement

For prime-to-subcontractor chains, combine [Subcontract chains](../polaris-subcontract-chains/SKILL.md) with `search_space_subcontracts`. Prime award totals and subcontract amounts are overlapping views of reported work.

Apply the shared answer standard in [Polaris research](../polaris-research/SKILL.md).

Resolve named suppliers or awarding organizations, then call `search_government_contracts`. Filter jurisdiction, dates and topic when relevant. The supported tool covers published awards; subcontract chains and complete commercial sales are outside this tool.

Answer with customer, supplier, purpose, award date and value when available. Retain the currency and value basis. Distinguish an award or ceiling from obligations, cash outlays, company revenue and remaining backlog. Do not sum a returned page into total government spending or infer an empty order book from no matching awards.

For US federal contracts, the same award can appear in both the System for Award Management (SAM) and USAspending. Use the canonical award ID and agency context before combining records. Modifications, subcontract reports and duplicate source listings do not establish additional prime awards. Keep unresolved identities separate.

Use hierarchy research for a corporate group request, but do not silently attribute every subsidiary’s contracts to the parent. Inspect exact supplier relationships and avoid double counting an award with multiple parties.

Cite the individual award and available public procurement source. For award amendments or apparent duplicates, establish the scope before comparison. If an aggregate is requested and cannot be calculated over the complete award cohort, explain the specific limitation briefly and provide the supported award list.

## Award concentration

Use `summarize_government_contract_awards` when available to rank the whole filtered set. Resolve the awarding organization and set award dates explicitly. Show missing values and joint awards separately. Do not mix ceilings, obligations and face value. Use the matching award IDs with [Subcontract chains](../polaris-subcontract-chains/SKILL.md) for downstream suppliers.

For concentration, use the same eligible monetary denominator and supplier scope throughout. Disclose missing values and joint awards. A top page alone cannot establish total market size.
