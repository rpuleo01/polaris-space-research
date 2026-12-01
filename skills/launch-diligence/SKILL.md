---
name: launch-diligence
description: Assess historical launch schedule performance using measured windows and sourced revisions. Use when comparing providers or vehicles on delays, reviewing a specific mission's slips, or writing a schedule-risk memo.
---

# Launch diligence

Follow the citation and coverage guidance in [Polaris research](../polaris-research/SKILL.md).

1. Define the vehicle family or provider and the actual launch-date range. Use `find_launch_vehicles` if the vehicle name is ambiguous. Run `analyze_launch_schedule_delays` with the same date scope for each peer. For an individual mission, use its Polaris `missionId` when available.
2. Report the measured cohort, late count, late share, and median days late as returned. Coverage is limited to launched missions with a comparable recorded first announced window. A launch is late when it occurs after the end of that window. Preserve the first window's precision and label the denominator for each statistic.
3. Cite one or two mission examples with the first recorded target, actual date, and supported revisions. Use `revisionLimit` when the case needs a deeper chronology. Attribute a cause only when a source establishes it. Describe the limits of any comparison that uses sparse or unevenly documented cohorts.
4. For future availability, resolve the provider with `resolve_entities`, then call `get_launch_backlog` with its `providerOrgId` and date the published backlog. Describe how the historical evidence informs diligence without assigning a future probability from the historical share alone.

Use [Launch infrastructure](../polaris-launch-infrastructure/SKILL.md) for payload and site constraints or [Price comparison](../price-comparison/SKILL.md) for rate evidence.

**Try it** · How often did Electron fly after its first announced window? Give the measured cohort and two sourced examples.
