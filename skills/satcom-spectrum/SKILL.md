---
name: satcom-spectrum
description: Find and compare sourced satellite communications frequencies and link roles. Use when looking for operators with documented bands, user and gateway links, frequency-range overlap, or distinctions between reported, regulatory, and test evidence.
---

# Satcom spectrum

Follow the citation and coverage guidance in [Polaris research](../polaris-research/SKILL.md).

1. Call `find_satcom_systems_by_frequency` with the population the user requested. Use `target: system` for constellation or system comparisons and `target: spacecraft` for individual satellites. Set `band`, `role`, or `lowerMhz` and `upperMhz` as appropriate. A frequency-range match means overlap. Pass operator countries as ISO two-letter codes in `countryIso2` and verify footprint separately when asked.
2. Use `evidence: any` for an initial picture or filter by `reported`, `regulatory`, or `test`. Inspect the cited evidence and preserve whether it is a report, filing, coordination record, authorization, or test. State actual use only when the source supports it. Give direction, role, frequency range, and conditions where documented.
3. Follow result pages when needed for the requested coverage. Count each system or spacecraft once in its population, even if multiple filings or role records match. Keep system and spacecraft counts distinct. Report the source type, date, and link alongside each material result.

For broader fleet and operator context, use [Spacecraft and missions](../polaris-spacecraft-missions/SKILL.md).

**Try it** · Which European-operated systems have documented Ka-band user links? Distinguish reports, filings, and authorizations.
