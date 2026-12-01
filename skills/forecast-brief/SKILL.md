---
name: forecast-brief
description: Brief readers on published changes to spacecraft and launch forecasts. Use when asked what changed this week, which launches moved to a new window, or how the outlook for a named operator, constellation, or forecast year has shifted.
---

# Forecast brief

Follow the citation and coverage guidance in [Polaris research](../polaris-research/SKILL.md).

1. Identify the change period, forecast year, and entities the reader cares about. For a weekly brief with no dates supplied, use the last seven complete UTC days and state the date range. Use `dateFrom` and `dateTo` for when Polaris recorded changes. Use `forecastYear` for the year of the plan under review.
2. Call `search_forecast_changes`. Filter by `entityKind` or by a known operator, constellation, or manufacturer ID when useful. Keep `operation` as `all` for an overview. Follow `nextCursor` when additional rows can affect the brief, and state any material coverage limits.
3. Read each row's previous and revised values. The year filter can match either value, so check which way an event moved before saying it entered or left a year. Preserve precision such as quarter, year, or date range and distinguish planned changes from completed and partial launches. When both a mission and its spacecraft changed together, describe the mission once and name the affected spacecraft.
4. Lead with the changes that affect launch timing, mission assignment, or deployment count. Give the previous value, current value, change or announcement date where available, and a link to the supporting source for each material claim.

For modeled capacity pressure or scenarios, use [Forecast scenarios](../polaris-forecast-scenarios/SKILL.md).

**Try it** · What changed in the 2027 launch outlook this week? Show the previous and current windows and cite the sources.
