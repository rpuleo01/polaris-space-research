---
name: polaris-commercial-relationships
description: Trace customers, suppliers, investors, competitors and partners across organizations and identify common counterparties with dated evidence.
---

# Commercial relationship intelligence

Apply the shared answer standard in [Polaris research](../polaris-research/SKILL.md). Use only tools available in this connection. State any material evidence gap.

Resolve the organizations before calling `get_commercial_relationships` for each orgId. For customer_of the source buys from the target. Use incoming for customers of a supplier and outgoing for its own suppliers. For investor_in the source invests in the target. Search both directions for partnerships and competition. Keep the reported type and evidence date.

Follow nextOffset for each organization. Intersect canonical counterparty IDs for shared-customer questions. Deduplicate repeated claims and give the denominator for any share. Separate corroborated claims from repeated mentions.

For a material relationship call `get_relationship_evidence` with the same orgId and the edge's representative_relationship_id as relationshipId. Check the parties and direction, cite the returned sources and distinguish the relationship date from publication. Multiple excerpts from one source count once. These excerpts support the representative claim only. If unavailable, use the snapshot for the reported connection and profile links for identity. Leave the terms unknown.

A snapshot cannot establish ongoing contracts, transaction values, dependence or ownership. Cross-check public awards with [Procurement](../polaris-contracts-procurement/SKILL.md) and control with [Hierarchy](../polaris-organization-hierarchy/SKILL.md). Never transfer subsidiary relationships to a parent without qualification.
