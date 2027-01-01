---
name: sales-hound
description: "Fix spam-folder DNS, cut AI fluff from cold emails and launch posts, and find live buyer threads on HN and Reddit. Use when a founder wants to check SPF/DKIM/DMARC email deliverability, rewrite robotic cold outreach or launch posts (Show HN, LinkedIn, X), find live buyer questions on Hacker News/Reddit, or counter sales objections."
---

# Sales Hound

Fix spam-folder DNS, cut AI fluff from cold emails and launch posts, and find live buyer threads on HN and Reddit.

- **MCP Endpoint:** `https://mcp.saleshound.dev/mcp` (Streamable HTTP, no API key required)
- **Website:** https://saleshound.dev

## Available Tools
- `saleshound_check_deliverability` — Check live MX, SPF, DMARC, and DKIM records and output copy-paste DNS fixes.
- `saleshound_find_live_threads` — Find live HN and Reddit buyer questions with value-first reply drafts.
- `saleshound_audit_outreach` — Flag AI filler, missing buyer triggers, and weak asks in cold outreach.
- `saleshound_audit_post` — Diagnose where a launch post loses readers in the first two lines.
- `saleshound_objection_counter` — Draft a crisp <=40-word objection reply ending in one question.
- `saleshound_channel_playbook` — Build a focused outbound or launch sprint around one real metric.

## Recommended Workflow
1. Before any cold email campaign, run `saleshound_check_deliverability` on the sending domain so emails do not land in spam.
2. Pass drafts through `saleshound_audit_outreach` or `saleshound_audit_post` to strip filler before sending.
3. Use `saleshound_find_live_threads` to find warm buyers actively asking for a solution today. Never auto-post without user approval.

## Guardrails
- Call the live Sales Hound MCP tools rather than guessing prices, laws, deadlines, or availability from memory.
- Never fabricate citations, quotes, or numbers not returned by the tool.
- Ask for human approval before spending money, signing legal filings, or sending external messages.
