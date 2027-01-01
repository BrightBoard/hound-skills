---
name: grant-hound
description: "Find startup grants, R&D tax credits, and cloud/GPU credits ranked by expected cash per founder hour, then draft the application. Use when a founder asks for non-dilutive funding, startup grants, R&D tax credits (US Federal R&D payroll credit, SkatteFUNN, UK R&D, EU EIC), cloud credits (AWS/GCP/Azure/OVHcloud/Scaleway), or GPU compute credits."
---

# Grant Hound

Find startup grants, R&D tax credits, and cloud/GPU credits ranked by expected cash per founder hour, then draft the application.

- **MCP Endpoint:** `https://mcp.granthound.dev/mcp` (Streamable HTTP, no API key required)
- **Website:** https://granthound.dev

## Available Tools
- `granthound_worth_your_time` — Rank grants, R&D relief, and cloud/GPU credits by expected USD per founder hour.
- `granthound_find_programs` — Search 1,200+ verified grants and credit programs by country, stage, and need.
- `granthound_application_kit` — Inspect exact application rubric, form fields, traps, and prerequisites.
- `granthound_draft_application` — Generate a structured draft application from real company facts and flag missing inputs.
- `granthound_get_program` — Read verbatim official eligibility quotes, deadlines, and stacking rules.

## Recommended Workflow
1. Start with `granthound_worth_your_time` using the founder's country, stage, R&D payroll, and GPU/cloud needs.
2. Present the top 3-5 ranked programs with expected cash/hour, deadlines, and stacking notes.
3. When the founder picks a program, call `granthound_application_kit` followed by `granthound_draft_application` using only verified company facts.
4. Remind the founder that final portal submission stays human-approved.

## Guardrails
- Call the live Grant Hound MCP tools rather than guessing prices, laws, deadlines, or availability from memory.
- Never fabricate citations, quotes, or numbers not returned by the tool.
- Ask for human approval before spending money, signing legal filings, or sending external messages.
