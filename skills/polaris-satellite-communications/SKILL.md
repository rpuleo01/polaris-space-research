---
name: polaris-satellite-communications
description: Investigate satellite service markets, user speeds, latency, subscribers, network capacity, spectrum and orbital positions.
---

# Satellite communications intelligence

Apply the shared answer standard in [Polaris research](../polaris-research/SKILL.md). Use only tools available in this connection. State any material evidence gap.

For service availability use `get_satcom_service_evidence` with metric `coverage` and countryIso2 for the market, constellationId for a network, or both. The country filter selects named markets, so regional statements can be absent. Distinguish a footprint, an announced rollout and a commercial offer. Give the provider, geography, service conditions and effective date. Do not promise an address qualifies or rank claims marked ineligible.

For a network, use its constellationId and one metric per call. Compare `operating_speed` with `advertised_rate` only as observed versus advertised, and preserve direction, geography, peak period, statistic, units and bounds. For `latency`, check what the interval measures. For `subscribers`, `operational_satellites` or `design_capacity`, retain the definition and observation period. A dated count may differ from today's fleet. Follow nextOffset and cite the underlying sources. Rank only ready observations with matching nonempty comparison_group_key and compatible conditions. Never add repeated snapshots.

Use `find_satcom_systems_by_frequency` for a reported band or frequency interval in MHz. Narrow by link role and evidence type. Separate user, gateway, inter-satellite and control links. Regulatory filings, tests and reported operation support different conclusions. Group repeated ranges by system before counting. A partial frequency overlap does not establish interoperability.

For GEO position questions call `get_satcom_positions` with spacecraftId, constellationId or a short spacecraft name. Keep longitude in degrees east, drift in degrees east per day and the observation timestamp. Follow nextOffset. Compare observations on compatible dates and account for wraparound at 180 degrees. Cite the original source_url. Missing observations cannot rule out service.

Do not infer authorized spectrum, coverage, throughput, customer rights or continued service from position alone. Use [Markets](../polaris-products-markets/SKILL.md) for supplier discovery and National capabilities (`polaris-national-capabilities`) for national access.
