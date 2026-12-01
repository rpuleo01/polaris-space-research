---
name: polaris-spacecraft-missions
description: Analyze spacecraft fleets, constellation deployment plans, launch missions, provider backlogs and forecast demand while distinguishing operational history from future plans.
---

# Spacecraft, missions and forecasts

Apply the shared answer standard in [Polaris research](../polaris-research/SKILL.md).

Choose the question’s unit before calculating:
- Fleet ambition or constellation comparison: `rank_constellations`, choosing planned total, active or launched. Filter operator country and mission type. Planned total is not the number still to launch.
- Provider backlog: resolve the launch provider, then `get_launch_backlog`. This matches the provider across customers, rather than spacecraft operated by the provider.
- Historical launch activity or spacecraft: use the relevant catalog contract and `analyze_data_source` for the whole cohort.
- Future spacecraft or launch demand: use forecast sources and their reviewed measures; label modeled demand as an estimate.

One historical spacecraft record is one spacecraft. Sum forecast spacecraft quantities when rows represent groups. Count launch missions separately from payloads, spacecraft, launch slots and financial contract value. Alternative forecast scenarios must not be added together.

For “How many missions does Blue Origin have in its backlog?”, lead with the source-backed identified mission count and relevant years; list mission names and windows. Explain briefly that identified upcoming work is not its complete contractual order book. Keep additional tentative plans separate. Do not present speculative demand, internal development flights or completed missions as external customer contracts. A zero identified count is not proof that no contracts exist.

Cite contributing missions or constellation records and their available original sources. Use `get_evidence` for exact announcements. Avoid unwarranted precision in uncertain launch windows.
