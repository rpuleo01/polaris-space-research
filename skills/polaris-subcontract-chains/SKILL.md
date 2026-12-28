---
name: polaris-subcontract-chains
description: Trace reported government customer to prime contractor to subcontractor relationships, identify suppliers and explain subcontract values without double counting prime awards or inferring ownership.
---

# Subcontract chains

Apply the shared answer standard in [Polaris research](../polaris-research/SKILL.md).

Resolve named organizations and use `search_space_subcontracts` with prime, subcontractor, awarding organization or a known prime award ID. For an external award number or PIID, first call `search_government_contracts`, then pass the returned Polaris award UUID as `primeAwardId`. Use [Contracts and procurement](../polaris-contracts-procurement/SKILL.md) for award discovery. Try an established alternative spelling of a technical term if a narrow text search returns nothing; an empty keyword result is not absence of a supplier relationship.

For US federal subcontracts check the parent award, subcontract identifier, reporting period and revision before counting an additional award. A later version may update the same reported action. Keep unresolved parent links out of attributed totals.

Present government customer, prime and subcontractor as different roles. Report date, currency, amount, work description and available parent-award context. Several reports can concern the same relationship or modifications. Record counts are not necessarily counts of independent contracts, and a supplier may itself be a prime elsewhere.

Use returned primeAwards context when available: it provides the public parent amount, value basis and reported outlay separately from subcontract reports. An obligated amount is not an award ceiling; outlays are another measure. Do not omit these available figures merely because a separate text search did not find the parent.

Do not add prime and subcontract amounts as total program spending or company revenue. Keep a partial page distinct from the full filtered result; paginate for complete supplier lists. An unpublished parent remains unavailable even if its subcontract is public; use the returned collection/source citation rather than inventing a prime detail page. A contract chain is not an ownership tree or a complete supply-chain map.

## Shared suppliers

For each resolved prime or awarding agency retrieve all relevant subcontract pages. Join on the returned prime award ID, verify public awards and collapse duplicate subcontract identifiers. Group by canonical supplier, showing distinct primes and linked examples. Count a joint award once at cohort level. Show a reported relationship separately from measured revenue exposure. Missing subcontract reports cannot establish exclusivity or independence.

Trace each reported hop by award and party ID. Separate amendments, repeat suppliers and unique awards. Stop at the last evidenced tier and mark any missing prime link.
