---
name: polaris-forecast-scenarios
description: Analyze modeled launch demand, vehicle performance constraints, throughput shortfalls, deferrals and future spacecraft deployment scenarios.
---

# Forecast scenarios

Apply the shared answer standard in [Polaris research](../polaris-research/SKILL.md).

Inspect `launch_forecast` or `spacecraft_forecast` with `list_data_sources` before selecting measures. Use `query_data_source` for individual modeled years and `analyze_data_source` for complete filtered cohorts. Launch-forecast record keys are calendar years; select exact keys for year comparisons. Spacecraft forecasts use deployment year and represented spacecraft quantities.

Present unconstrained demand, vehicle-performance demand, throughput-constrained launches, reallocation, shortfall and deferral as distinct model outputs. They describe alternative stages or effects; do not add them into a grand total or assume an arithmetic identity that the model does not promise. Fractional expected launches are modeled expectations, not fractional physical missions. Label the scenario, years and units.

Historical spacecraft are one per row. Sum `spacecraft_count` for forecast deployment volume. Do not combine already launched fleet size with planned total as remaining demand, or add recurring deferred demand across years as unique missions. Distinguish initial deployment from replenishment when the evidence permits; do not invent satellite design lives.

Explain the implication as analysis grounded in the returned outputs. A model shortfall is capacity pressure under those assumptions, not proof of signed backlog, an inevitable delay or realized demand. For named bookings use [Spacecraft and missions](../polaris-spacecraft-missions/SKILL.md), and for hardware/site constraints use [Launch infrastructure](../polaris-launch-infrastructure/SKILL.md).
