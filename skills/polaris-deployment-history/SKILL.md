---
name: polaris-deployment-history
description: Compare historical spacecraft deployment against recorded forecasts, revision dates, schedule movements, cancellations and actual launch histories.
---

# Deployment history and forecast changes

Apply the shared answer standard in [Polaris research](../polaris-research/SKILL.md). Use only tools available in this connection. State any material evidence gap.

Resolve the constellation ID. Call `compare_deployment_history` with constellationId, yearStart, yearEnd and, for revisions, changesSince in UTC. Use up to eleven years per call. Distinguish historical individual spacecraft from forecast represented quantities. Show additions, removals and net revisions separately. An item moved between years leaves one year and enters another. No recorded changes before the earliest observation does not establish stability.

Use `search_forecast_changes` to inspect movements and follow its cursor. Verify delivered spacecraft with mission and spacecraft evidence. A removal, a revised target or passage of the scheduled date cannot establish delivery. Use `analyze_launch_schedule_delays` for actual launches versus first announced windows.
