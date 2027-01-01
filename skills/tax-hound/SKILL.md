---
name: tax-hound
description: "Avoid costly US and Nordic-to-US startup tax traps (30-day 83(b), Form 5472, Delaware franchise tax, exit tax, 183-day SPT) with verbatim law citations. Use when a founder asks about IRS Section 83(b) elections, Form 5472 $25k penalties, Delaware C-Corp franchise tax, QSBS, US Substantial Presence Test (SPT) days, or Nordic-to-US exit tax and holding company flips."
---

# Tax Hound

Avoid costly US and Nordic-to-US startup tax traps (30-day 83(b), Form 5472, Delaware franchise tax, exit tax, 183-day SPT) with verbatim law citations.

- **MCP Endpoint:** `https://mcp.taxhound.dev/mcp` (Streamable HTTP, no API key required)
- **Website:** https://taxhound.dev

## Available Tools
- `taxhound_answer` — Answer US startup & Nordic-to-US tax questions with statutory citations and ready-to-print 83(b)/CPA handoff kits.
- `taxhound_plan` — Build a personal residence and exit-tax move plan for a relocating founder.
- `taxhound_setup` — Compare Delaware C-Corp vs Nordic parent structures, payroll, and IP transfer.
- `taxhound_days` — Calculate weighted US Substantial Presence Test (SPT) and Nordic residence day counts.
- `taxhound_rule` — Read verbatim primary-law quotes from IRS, Lovdata, Skatteetaten, and Skatteverket.

## Recommended Workflow
1. Lead with irreversible deadlines first (especially the 30-day Section 83(b) clock and Form 5472 filing requirement).
2. Call `taxhound_answer` or `taxhound_setup` to pull verbatim statutory rules and exact penalty exposure.
3. If travel days are provided, run `taxhound_days` to check SPT thresholds before giving residency guidance.
4. Surface any ready-to-print 83(b) letter or CPA handoff brief returned by the tool and advise licensed CPA/tax counsel sign-off.

## Guardrails
- Call the live Tax Hound MCP tools rather than guessing prices, laws, deadlines, or availability from memory.
- Never fabricate citations, quotes, or numbers not returned by the tool.
- Ask for human approval before spending money, signing legal filings, or sending external messages.
