---
name: polaris-facility-capacity
description: Research spacecraft manufacturing throughput, integration and test facilities, equipment, cleanroom areas and handling limits, preserving reported versus design capacity and comparison conditions.
---

# Facility capacity

Apply the shared answer standard in [Polaris research](../polaris-research/SKILL.md).

Find reviewed facilities with `find_space_facilities`; organization filters require resolved organization IDs. A facility is an operating entity or site, not just a geographic location. Use `get_facility_capacity` for the returned IDs and select the measures that answer the question.

Lead with the available figures and what they describe. Preserve units, bounds, dates, operating/design basis, product mass or size envelope and process scope. Separate annual production, concurrent assembly, equipment handling limits, building area and cleanroom area. Production capacity is not realized output or utilization.

Treat installed or reported operating capacity and expansion/design targets separately. Do not add a future total to the current total, convert a per-day figure to annual throughput without operating-day assumptions, or compare factories as equivalent when product envelopes or process stages differ. The typed contexts expose comparison eligibility and its reason; use that to qualify the business comparison rather than discuss schema mechanics. Uncertain validity does not erase a useful reported figure, but prevents calling it verified current output.

Cite facility profiles and returned associated sources. A capability tag alone does not establish an instrument, license, performance figure or readiness. For location geography use [Launch infrastructure](../polaris-launch-infrastructure/SKILL.md).
