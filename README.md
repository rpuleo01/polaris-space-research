# Polaris Intelligence Research

Research space companies, suppliers, spacecraft, launches, and government programs in Claude. Use 28 research skills to track forecast revisions, compare launch delays and prices, find satcom frequency evidence, and analyze procurement. The Polaris Intelligence connector provides read-only access to published research records and their source links.

## Get started

1. Add the plugin in Claude and open its **Connectors** section. For a private test from a ZIP, choose **Add → Upload plugin** in your Claude plugins.
2. Connect **Polaris Intelligence** and sign in with a regular Polaris account. You can also connect it from the [Polaris Intelligence directory listing](https://claude.ai/directory/polaris-intelligence). In a managed workspace, the owner may need to enable the connector.
3. Ask a research question in chat, or choose a Polaris skill from the slash menu. In Claude Code, use `/polaris-space-research:polaris-research` to start with the general research skill.

[Polaris setup guide](https://www.polarisintelligence.co/integrations/claude) · [Support](https://www.polarisintelligence.co/about#support) · [Privacy policy](https://www.polarisintelligence.co/privacy)

## Research workflows

| Workflow | Try asking |
| --- | --- |
| Space programs | Which milestones has Artemis reached, and which are still planned? Link each to its evidence. |
| National capabilities | Compare how Canada and Japan access human spaceflight. Which roles depend on partners? |
| Government budgets | Which lunar programs received funding in the latest available NASA budget? Separate requests from enacted amounts. |
| Commercial relationships | Which satellite operators have ordered spacecraft from Airbus? Distinguish customers from suppliers. |
| Deployment history | Compare announced and actual OneWeb deployments by year. Which years have gaps in the forecast history? |
| Satellite communications | Which operators have documented geostationary satellite positions over Europe? |
| Forecast brief | What changed in the 2027 launch outlook this week? Show the previous and current windows and cite the sources. |
| Launch diligence | How often did Electron fly after its first announced window? Give the measured cohort and two sourced examples. |
| Satcom spectrum | Which European-operated systems have documented Ka-band user links? Separate reported, filed, and authorized evidence. |
| Procurement brief | Who won the most published US launch-services awards since 2024? Keep reported award amounts and obligations distinct. |
| Price comparison | Compare published rideshare and dedicated launch rates, including original currency, date, and what each rate covers. |

Polaris also includes specialist skills for company and supplier discovery, ownership and corporate heritage, financial statements and segments, facility capacity, remote sensing, spacecraft fleets, patents, launch infrastructure, and national programs and budgets.

## Data and access

Private notes and team workspaces are excluded.

The plugin bundles Markdown research instructions and a reference to the Polaris connector. When Claude uses the connector, it sends structured research requests such as search terms, dates, and filters to `www.polarisintelligence.co`. Requests can include text from your question. Polaris returns research records and source URLs. Claude may consult a relevant source when the available records leave a material gap.

Polaris uses account, consent, and session information to manage OAuth access. The connector is scoped to published research. Manage or revoke access from **Account → Connections** in Polaris. [Polaris privacy policy](https://www.polarisintelligence.co/privacy) · [Terms of service](https://www.polarisintelligence.co/terms)
