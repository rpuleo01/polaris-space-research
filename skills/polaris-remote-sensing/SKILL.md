---
name: polaris-remote-sensing
description: Count active or planned remote-sensing spacecraft by modality, operator country and band-specific resolution thresholds; compare Earth observation fleets, sensor specifications and application capabilities.
---

# Remote sensing

A zero threshold result means no evidenced matches within the selected scope. If measurements are missing, do not turn that result into a claim that the country has no such capability. State the material scope or uncertainty briefly and pursue a specific missing fact only when it changes the requested answer.

Apply the shared answer standard in [Polaris research](../polaris-research/SKILL.md).

For satellite counts by sensor modality, country or a performance threshold, use `count_remote_sensing_spacecraft`. Its spacecraftCount covers the entire filtered cohort; rows are paginated examples, not the denominator. Default “have” to identified active spacecraft operated by organizations registered in the country, and state that scope briefly. Manufacturer country, instrument ownership and sovereign access are different questions. Use population historical for all cataloged historical spacecraft and planned for admitted current forecast quantities; never combine them into an active fleet.

Report the count and its matching rule together. An optical threshold count qualifies a spacecraft through at least one evidenced matching band or mode, not every channel or operating mode. When presenting several band or modality counts, state that the groups can overlap: deduplication within each group does not make the groups mutually exclusive. Give a combined unique total only when a separate union calculation supports it.

Use the default platformScope=satellites for satellite questions. It excludes known space-station associations while still counting hosted instruments aboard free-flying satellites once per spacecraft. Use platformScope=hosted or all when the user asks about hosted capability; an ISS instrument does not add another standalone satellite. Where a retained association is a host proxy, use hosted_platform_label and hostingNote from the evidence rather than implying the instrument is physically attached to the catalog module.

Active describes the spacecraft lifecycle in orbit. It does not establish that every instrument has completed commissioning or is commercially available. Report returned commissioning annotations next to the count or affected satellite; an unannotated payload has unknown service readiness, not confirmed routine service. If the user specifically asks for operational service and the distinction changes the result, inspect the related Polaris evidence, then use a narrow operator-source lookup only for unresolved readiness. Return one reconciled result with that scope and date. Do not turn a fleet question into a comparison of research sources or a database correction report.

For a native sub-threshold optical question choose optical_native and the requested band. “Sub” means strict less-than; “at most” permits equality. Panchromatic, multispectral, thermal sampling and SAR ground resolution are different measures. For a named channel, look up the sensor with `get_sensor_specifications`. Copy its published channel label into `channelLabel` alongside `resolutionBelowM`. An operator may write R or NIR2 where Polaris displays Red or Near Infrared 2. Use the returned wording, including numbers and qualifiers. For a broad family use `band` codes such as `nir` or `swir`. The exact label and family filters require a performance threshold.

Keep instrument codes such as B04 when that is the published label. Optical Green and microwave G-band are distinct. Compare the reported wavelength ranges, modes and units before treating two channels with the same name as equivalent. Ranges crossing the threshold remain conditional. Counts deduplicate spacecraft across sensors, bands and observations.

Band matching uses explicit metric, channel, acquisition-mode or unambiguous source labels, including labelled visible, NIR and SWIR channels. A multispectral sensor may also carry a panchromatic channel; its sensor-type tag alone does not make the best GSD a multispectral value. The multispectral count establishes at least one evidenced non-panchromatic channel/mode, not uniform performance across every band. Unlabelled performance stays unassigned to a band.

Threshold counts default to source-reported performance. Estimated, inferred and derived performance entries are excluded unless includeEstimatedPerformance is explicitly enabled. When the user wants the broader scenario, show the source-reported count alongside the expanded count and identify how many additional spacecraft qualify only through estimates. Do not present both evidence levels as equally established.

Preserve unknown performance and unit-conflict exclusions without treating them as proof that a spacecraft has poor resolution. The tool holds contradictory numeric/unit evidence; get_sensor_specifications also returns retained source text and a normalization status. Do not repeat a conflicting normalized value as a verified capability. Read available original sources for a precise correction, and keep any correction local to the analysis.

Hosted instruments can share a larger platform, and their nationality can differ from the host operator's country. Inspect the names and returned source evidence before calling every counted platform a dedicated remote-sensing satellite. When supported, separate standalone spacecraft from hosted capability while retaining the deduplicated platform total. A host's active status does not independently prove an instrument remains in service. Do not claim a complete classified or national inventory from identified records.

For fleet rankings, call `rank_constellations` with `missionType: earth_observation`. Country refers to the operator. “Biggest planned” normally means total planned spacecraft; state that interpretation briefly. Present planned, active and launched counts separately when useful. Do not rank satellite communications constellations as Earth observation fleets because their operators are in the same country.

For sensor or application questions, inspect `remote_sensing_sensor` and `remote_sensing_target` contracts using `list_data_sources`, then query the relevant source. Use spacecraft and constellation evidence for optical, SAR, thermal, hyperspectral or other modality claims. A constellation’s size alone does not establish revisit, resolution, usable coverage or data access.

Compare like measures: ground sampling distance versus effective resolution; nominal versus taskable revisit; design performance versus demonstrated service. Avoid adding overlapping sensor quantities or assuming every spacecraft carries every sensor. Use available original evidence for precise performance claims and state only the uncertainty that affects the user’s application.

Sensor assignments expose modality, assignment basis and the number of accepted specifications. That specification count is not itself a resolution, swath or revisit value. Search sensor names separately from target operator/program names: the two sources have different searchable context. For a modality inventory, filter sensors by the returned sensor-type taxonomy and paginate; for deployed versus future spacecraft, filter targets by subject kind. Count historical targets once per spacecraft and sum represented quantities only for forecasts. Use evidence authority spacecraft_sensor for returned sensor IDs when precise specifications require provenance.

Verify flying versus planned classifications against the associated target's subject kind and lifecycle status. A sensor–mission pairing or historical-spacecraft label alone does not prove an instrument remains operational. If the target cannot be found, give the supported pairing with status unconfirmed rather than filling the gap from the mission name. Planned deployment quantities are separate from lifecycle replacements.

Use `get_sensor_specifications` for actual accepted values and ranges, filtering by sensor name and optionally metric key or sensor type. Preserve the returned metric, unit, mode, channel and basis. Attribute sensor-family observations at that scope unless spacecraft-specific applicability is established. Ground sampling distance and swath width measure different things; neither alone establishes effective resolution or revisit. Cite the returned source URLs for the observations, without claiming you read the original document when only structured values were available.

For synthetic aperture radar (SAR), distinguish the radar frequency band from polarization and image resolution. Use the published frequency band or an explicit frequency observation. Do not infer it from an optical channel name or mission category.

For a band-specific threshold explicitly state whether at least one channel or every channel must qualify. A qualifying mode does not prove the entire instrument meets the threshold. Do not add overlapping band populations.

For national access to a sensor or its products check National capabilities (`polaris-national-capabilities`). A hosted instrument, ground processing contract or operator address alone cannot establish national tasking rights.
