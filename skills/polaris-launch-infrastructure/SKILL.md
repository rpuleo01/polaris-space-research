---
name: polaris-launch-infrastructure
description: Compare launch vehicle performance, discover launch sites and facilities, and analyze historical launch activity by vehicle, site or period.
---

# Launch vehicles, sites and history

Apply the shared answer standard in [Polaris research](../polaris-research/SKILL.md).

Use `find_launch_vehicles` for named configurations, manufacturer filters and recorded payload capability by orbit in kilograms. Inspect the returned configuration/performance profiles before comparing reusable and expendable performance or claiming compatibility with a specific orbit. A family maximum may come from a different variant. Capacity does not prove operational availability, fairing fit, licensing or booking access.

Use `find_space_locations` for country, launch-site designation, facility type and location descriptions. Country is the site's physical location, not its owner's nationality. Co-located pads can be distinct records. Do not describe a historical or proposed site as operational solely from its launch-site flag.

For historical activity, resolve the site or vehicle and inspect the `mission` contract with `list_data_sources`. Use `analyze_data_source` with exact `launch_location_id` or `lv_variant_id` and actual-launch date bounds. Count missions once with `count_records`; payload/spacecraft counts answer a different question. Use `query_data_source` for named examples. “Completed” does not by itself mean successful. Counts and sample names alone do not establish which attempts succeeded or failed; retrieve explicit outcome evidence before adding those claims or a reliability calculation.

For future bookings use [Spacecraft and missions](../polaris-spacecraft-missions/SKILL.md); for modeled throughput use [Forecast scenarios](../polaris-forecast-scenarios/SKILL.md). Keep historical launches, named upcoming missions and modeled demand separate.

Compare observed cadence at the exact site and variant with modeled demand, pad availability and stated throughput limits. Preserve shared infrastructure constraints and avoid adding overlapping configurations.
