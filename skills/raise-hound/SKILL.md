---
name: raise-hound
description: "See what your SAFEs really cost you, match active investors, screen portfolio conflicts, and sequence your raise. Use when a founder wants to calculate post-money SAFE stack dilution, find active pre-seed/seed VCs, check competitor conflicts in an investor's portfolio, or sequence fundraising outreach and a seed data room."
---

# Raise Hound

See what your SAFEs really cost you, match active investors, screen portfolio conflicts, and sequence your raise.

- **MCP Endpoint:** `https://mcp.raisehound.dev/mcp` (Streamable HTTP, no API key required)
- **Website:** https://raisehound.dev

## Available Tools
- `raisehound_check_terms` — Model stacked SAFEs, MFN clauses, option pool shuffles, and priced-round dilution.
- `raisehound_find_investors` — Rank active investors by stage, market, check size, and lead capacity.
- `raisehound_check_conflicts` — Screen sampled investor portfolios for direct competitor conflicts.
- `raisehound_investor_profile` — Inspect one firm's thesis, check range, and portfolio.
- `raisehound_plan_round` — Sequence outreach waves by priority, runway urgency, and seed data-room readiness.

## Recommended Workflow
1. Before quoting ownership, run `raisehound_check_terms` on all existing + new SAFEs and target option pool.
2. When building a target list, call `raisehound_find_investors` and screen top picks through `raisehound_check_conflicts` before requesting warm intros.
3. Use `raisehound_plan_round` to sequence Tier 2 practice waves before Tier 1 lead targets.

## Guardrails
- Call the live Raise Hound MCP tools rather than guessing prices, laws, deadlines, or availability from memory.
- Never fabricate citations, quotes, or numbers not returned by the tool.
- Ask for human approval before spending money, signing legal filings, or sending external messages.
