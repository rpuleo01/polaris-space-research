---
name: polaris-products-markets
description: Find space companies, market participants, suppliers and products by geography, market segment or capability, including satcom companies in Belgium.
---

# Products and markets

Apply the shared answer standard in [Polaris research](../polaris-research/SKILL.md).

1. Translate the request into a country and a market or capability. Use `list_research_domains` for market keys: satellite connectivity maps to `satellite_communications_connectivity`; remote sensing maps to `earth_observation_remote_sensing`. A broad “satcom companies” landscape also includes communications hardware, RF suppliers and ground/network software. Check `ground_segment_user_equipment` and `space_hardware_manufacturing_supply_chain` for relevant adjacent suppliers, then use their actual activities to decide inclusion. A general electronics manufacturer is not automatically a satcom provider. When the user specifically asks for connectivity providers, keep that narrower scope.
2. Call `find_space_companies` with country and market. Country means the organization’s registered country, not proof of a local facility or service territory. Use the company’s profile to explain what it actually does.
3. Include consortia only when relevant and label them separately. A service provider or reseller is not automatically a satellite fleet operator. Check whether shortlist names are brands, former trading names or independent businesses using available company evidence. Present verified trading-name relationships together; this does not change legal identities or underlying records. Never merge names on similarity alone. If evidence cannot settle a relationship, avoid a definitive count of independent companies.
4. For offerings, call `find_space_products`; resolve a named provider first. Compare product role, application and supported performance. Use `get_evidence` before asserting exact throughput, resolution, flight heritage or availability.
5. Paginate for an exhaustive shortlist. If a capability is not covered by classifications, use product discovery and describe what the returned offerings establish.

Answer with company, role and relevant offering, plus citations. For “Who are the satcom companies in Belgium?”, lead with the matching names and describe their connectivity role. Do not narrate classification joins or database coverage.

For market size or revenue share, counts of companies or products are not a financial market estimate. Identify the required metric and use supported financial evidence or explain the specific missing business input.

For frequency research use `find_satcom_systems_by_frequency` when available. Distinguish a regulatory filing from a test or operating service. Group overlapping frequency records by system before counting networks. Preserve link role, frequency units and source dates.

For link roles, operating evidence and observed GEO positions use [Satellite communications intelligence](../polaris-satellite-communications/SKILL.md). Compare product specifications only with matching units, test conditions and versions. Keep ranges and unverified limits visible.
