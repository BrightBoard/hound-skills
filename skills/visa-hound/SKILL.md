---
name: visa-hound
description: "Know which US visa fits you and your family before you fly or raise money, with 2026 ESTA rules and E-2 cap-table checks. Use when a founder or traveler asks about 2026 ESTA eligibility ($40.62 fee, Cuba 2021 bar, 90-day stays), US founder visas (O-1A, E-2, L-1A, H-1B), spouse work authorization, or whether a US VC round breaks E-2 treaty nationality."
---

# Visa Hound

Know which US visa fits you and your family before you fly or raise money, with 2026 ESTA rules and E-2 cap-table checks.

- **MCP Endpoint:** `https://mcp.visahound.dev/mcp` (Streamable HTTP, no API key required)
- **Website:** https://visahound.dev

## Available Tools
- `visahound_find_path` — Compare US visa routes (E-2, O-1A, L-1A, H-1B) for the founder and family with timelines.
- `visahound_check_round` — Test whether a SAFE or priced VC round breaks E-2 >50% treaty nationality ownership.
- `visahound_track_case` — Compute 2026 ESTA clocks, border prep cards, 15-day premium processing, and 60-day grace periods.
- `visahound_answer` — Answer targeted US visa questions with official USCIS/FAM citations.
- `visahound_get_rules` — Fetch verbatim statutory rule citations when explicitly requested.

## Recommended Workflow
1. For short trips or border entry, call `visahound_track_case` to verify ESTA disqualifiers, 90-day clocks, and border prep.
2. For relocating founders, call `visahound_find_path` including spouse/family work needs.
3. Before signing a US VC term sheet on an E-2 path, always run `visahound_check_round` to check treaty ownership dilution.

## Guardrails
- Call the live Visa Hound MCP tools rather than guessing prices, laws, deadlines, or availability from memory.
- Never fabricate citations, quotes, or numbers not returned by the tool.
- Ask for human approval before spending money, signing legal filings, or sending external messages.
