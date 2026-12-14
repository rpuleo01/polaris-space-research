---
name: polaris-national-capabilities
description: Trace what a country operated, could access or helped build by year. Compare national roles, documented availability and future program milestones.
---

# National capabilities and timelines

Apply the shared answer standard in [Polaris research](../polaris-research/SKILL.md). Use only tools available in this connection. State any material evidence gap.

Use `get_national_capabilities` with countryIso2. Start with history to identify the exact capabilityKey. Use that key as capability for comparisons. A partial label may include several functions. Filter by programId only after resolving the program. Use roles to count distinct programs by role. A program can appear under more than one role.

For a specific year, use availability and year, then history with the same filters to distinguish dated events, status, plans and continuity. A quiet year can fall inside an evidenced operating period. Cite the reviewed rationale and review date separately from direct observations. An isolated demonstration or assumed continuation is insufficient to assert ongoing access. Missing evidence leaves the status unknown.

Use `compare_national_capabilities` with two to four country codes, the same year and the same capability. Compare accessPrograms alongside the evidence basis and examples. Retrieve the individual country pages when examples are insufficient. Distinguish national_operation, shared_operation, service_access and tasking_access from hosting, industrial_contribution and research_contribution. Preserve unknown roles. Do not add overlapping reviewed and documented totals or convert evidence density into national rankings.

For a roadmap omit year and use view roadmap. Present upcoming, elapsed and undated targets separately. Preserve date precision and distinguish contracted work from expectations. A past target needs later evidence before declaring completion or delay. Count a milestone covering several capabilities once. Attribute each function to its actual provider, preserving linked payload history as context. Follow nextOffset and cite the dated country or original evidence.
