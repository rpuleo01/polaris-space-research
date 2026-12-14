---
name: polaris-space-programs
description: Find named space programs, participating countries, operators, linked spacecraft, facilities, funding sources and dated milestones.
---

# Space program intelligence

Apply the shared answer standard in [Polaris research](../polaris-research/SKILL.md). Use only tools available in this connection. State any material evidence gap.

Use `find_space_programs` with a short name or countryIso2. Narrow by area, type or exact status when useful. The returned totalCount covers distinct matching directory programs. Countries can be participants, customers or hosts. Never equate association with control. Resolve ambiguous names with the country, purpose and dated evidence. Keep international programs under one canonical programId.

Use `get_program_profile` on that ID. Start with milestones, then select the relevant section from participants, assets, relationships, facilities, sources or funding. Follow nextOffset within the same section. Preserve the returned canonical ID after redirects. Cite the program URL and the source behind the material claim. When incomplete is true, flag the affected uncertainty. A removed or unavailable record cannot establish cancellation.

Separate the subject’s history from who delivered the capability. Check [National capabilities](../polaris-national-capabilities/SKILL.md) for corrected provider attribution and year-specific access. Use [Government budgets](../polaris-government-budgets/SKILL.md) for linked amounts. Keep shared projects, successor programs and linked missions distinct.
