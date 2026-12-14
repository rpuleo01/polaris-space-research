---
name: polaris-satellite-communications
description: Investigate satcom frequency assignments, link roles, regulatory evidence, spacecraft positions and dated orbital drift.
---

# Satellite communications intelligence

Apply the shared answer standard in [Polaris research](../polaris-research/SKILL.md). Use only tools available in this connection. State any material evidence gap.

Use `find_satcom_systems_by_frequency` for a reported band or frequency interval in MHz. Narrow by link role and evidence type. Separate user, gateway, inter-satellite and control links. Regulatory filings, tests and reported operation support different conclusions. Group repeated ranges by system before counting. A partial frequency overlap does not establish interoperability.

For GEO position questions call `get_satcom_positions` with spacecraftId, constellationId or a short spacecraft name. Keep longitude in degrees east, drift in degrees east per day and the observation timestamp. Follow nextOffset. Compare observations on compatible dates and account for wraparound at 180 degrees. Cite the original source_url. Missing observations cannot rule out service.

Do not infer authorized spectrum, coverage, throughput, customer rights or continued service from position alone. Use [Markets](../polaris-products-markets/SKILL.md) for supplier discovery and [National capabilities](../polaris-national-capabilities/SKILL.md) for national access.
