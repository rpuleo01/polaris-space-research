---
name: polaris-government-programs
description: Research national space programs, government capabilities, agencies and funding, including available enacted, requested, revised, forecast and actual figures.
---

# Government programs and budgets

Apply the shared answer standard in [Polaris research](../polaris-research/SKILL.md).

Use `get_government_space_programs` for published country assessments and program findings. Use `get_space_budget` for funding questions, with country and fiscal year when supplied. It returns available figures even when a reconciled national total is unavailable. If no year is supplied, identify the returned year. If a requested year has no figures, use the returned available years to retrieve the nearest relevant year and label the substitution.

For program questions, organize the answer around mission, responsible organization, capability and time horizon. Distinguish operational capability from future plans and domestic ownership from access through ESA or other partners. A country’s participation in a multinational program is not ownership of every participating asset. Add hierarchy or organization profiles when responsibility is unclear.

For a program/capability question, leave out budget-availability commentary unless the user also asks about funding or spending. A mixed tool result is evidence to select from, not a checklist to recite. Use a short topic keyword for the optional query, not the full question. Cite the returned country assessment; it is not a supported `get_evidence` entity target.

For budget questions, lead with the figures that can be established. State fiscal year, currency, funding stage and what each figure covers. A useful partial answer can give agency allocations, program envelopes or requested amounts, followed by one sentence about the missing national total or requested-year figure. Do not stop at “no data” when supported numbers exist. Paginate or narrow by the relevant agency/program when needed.

Use the returned source interpretation to explain the measure. AE commitments and CP payment appropriations or budgetary liquidations are separate measures; preserve country-specific terminology. Liquidations alone do not certify cash disbursement. Keep multi-year envelopes separate from annual appropriations, and actual expenditure separate from requests and plans. Do not add parent totals and their components, duplicate economic/program breakdowns, or different accounting perimeters. Only the verified headline lines support a reconciled enacted national total; other figures remain useful with their own scope. Keep any conflicting figures explicit until their basis is established.

Cite the country assessment and available budget sources. If only a portion can be established, answer that portion in a short sentence and state the missing business fact. Keep budget reconciliation mechanics out of the normal answer.
