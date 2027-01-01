---
name: domain-hound
description: "Pay less for domains you own, find a great new one, and know which spares to sell. Use when a founder wants to lower domain renewal bills, transfer domains to a cheaper registrar, check domain availability and trademark/App Store conflicts, pick a TLD (.com/.ai/.dev/.io), watch a taken domain, or value spare domains for resale."
---

# Domain Hound

Pay less for domains you own, find a great new one, and know which spares to sell.

- **MCP Endpoint:** `https://mcp.domainhound.dev/mcp` (Streamable HTTP, no API key required)
- **Website:** https://domainhound.dev

## Available Tools
- `domainhound_my_domains` — Audit existing domains to find renewal overcharges and 3-year transfer savings.
- `domainhound_check_domains` — Check up to 10 exact domains for availability, cheapest registrar, renewal price, trademarks, and buy/checkout links.
- `check_batch` — Screen 12-60 brainstormed brand name ideas at once and return the top 5 buyable picks.
- `domainhound_pick_ending` — Compare .com, .ai, .io, .dev, .app, and .co pricing and fit.
- `domainhound_watch_domain` — Monitor a taken domain and alert when it drops.
- `domainhound_sell_domains` — Estimate resale pricing and listing venues for spare domains.
- `domainhound_check_app_name` — Check US App Store conflicts before naming.
- `naming_brief` — Create structured naming directions when starting from scratch.

## Recommended Workflow
1. If the user already owns domains, start with `domainhound_my_domains` to surface immediate annual renewal savings and transfer links.
2. If the user has exact domains in mind, call `domainhound_check_domains` (up to 10 at once).
3. If the user needs a new name, brainstorm 15-20 candidates first and pass `idea` + `candidates` to `check_batch`.
4. Always present 1st-year + renewal prices and direct checkout/transfer links clearly. Never invent availability or prices.

## Guardrails
- Call the live Domain Hound MCP tools rather than guessing prices, laws, deadlines, or availability from memory.
- Never fabricate citations, quotes, or numbers not returned by the tool.
- Ask for human approval before spending money, signing legal filings, or sending external messages.
