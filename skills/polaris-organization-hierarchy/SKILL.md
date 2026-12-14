---
name: polaris-organization-hierarchy
description: Explain space industry ownership, subsidiaries, parent organizations, joint ventures and control relationships across company groups or government agencies.
---

# Organization hierarchy

Apply the shared answer standard in [Polaris research](../polaris-research/SKILL.md).

Resolve the named organization with `resolve_entities`. Use `get_organization_hierarchy` for parents, subsidiaries or both. Start at depth one; request depth two or three for indirect holdings. Follow with profiles or product research when the user asks what each business does.

Explain the relationship in business terms. Keep legal ownership, ownership percentage, administrative oversight and other control relationships distinct. A 50% joint venture is not a wholly owned subsidiary. Indirect ownership should describe the chain; multiply percentages only when every link is a compatible equity interest and the calculation answers the question.

Treat current relationships separately from historical acquisitions or divestments. Use `get_evidence` for transaction dates, competing accounts or a claim about legal control. Avoid declaring that two names are the same company without identity evidence.

Lead with the group structure or direct answer. A useful table has business, relationship, stake and activity. Cite the child or parent organization and original relationship source when available. If the tool marks a large network as truncated, narrow the branch before calling it a complete group chart.

For indirect control trace each parent link at the requested date. Do not multiply stakes across missing, overlapping or jointly controlled paths. Separate group exposure from direct subsidiary awards.
