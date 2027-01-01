---
name: runway-hound
description: "Know your real cash-zero date, expose hidden SaaS/cloud burn leaks, test hiring impact, and draft honest investor updates. Use when a founder wants true cash-zero runway modeling (including cloud credit cliffs and payment lag), hiring burn impact, SaaS/API spend leak audits, a 13-week cash forecast, or a monthly investor update."
---

# Runway Hound

Know your real cash-zero date, expose hidden SaaS/cloud burn leaks, test hiring impact, and draft honest investor updates.

- **MCP Endpoint:** `https://mcp.runwayhound.dev/mcp` (Streamable HTTP, no API key required)
- **Website:** https://runwayhound.dev

## Available Tools
- `runwayhound_truth_check` — Compute conservative, base, and optimistic cash-zero dates with cloud credit cliffs and churn lag.
- `runwayhound_leak_audit` — Parse expense rows in memory to flag duplicate SaaS tools and >25% cloud/API spikes.
- `runwayhound_hiring_impact` — Calculate fully loaded payroll burn and exact runway months lost per hire.
- `runwayhound_13_week_cash` — Build a rolling 13-week cash trough forecast for biweekly payroll and tax cliffs.
- `runwayhound_investor_update` — Draft a crisp, honest monthly investor update from real cash and milestone numbers.

## Recommended Workflow
1. Start with `runwayhound_truth_check` to expose the real cash-zero date versus naive cash/burn spreadsheets.
2. If runway is under 12 months, run `runwayhound_leak_audit` to produce an immediate 3-cut burn action sheet and chain Grant Hound / Raise Hound.
3. Test every planned role through `runwayhound_hiring_impact` before extending an offer.

## Guardrails
- Call the live Runway Hound MCP tools rather than guessing prices, laws, deadlines, or availability from memory.
- Never fabricate citations, quotes, or numbers not returned by the tool.
- Ask for human approval before spending money, signing legal filings, or sending external messages.
