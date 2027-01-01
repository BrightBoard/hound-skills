---
name: security-hound
description: "Catch leaked keys, broken auth, prompt injection, and risky packages locally before launch. Use when a founder or engineer wants a pre-launch security check for leaked API keys, broken auth/IDOR, SQL injection, risky npm/PyPI dependencies, or MCP/prompt-injection hygiene."
---

# Security Hound

Catch leaked keys, broken auth, prompt injection, and risky packages locally before launch.

- **MCP Endpoint:** Local stdio MCP (`https://github.com/BrightBoard/securityhound-mcp`)
- **Website:** https://securityhound.dev

## Available Tools
- `securityhound_scan` — Run fast local static & secret hygiene scanning before shipping (via BrightBoard/securityhound-mcp).

## Recommended Workflow
1. Install and run Security Hound locally from `https://github.com/BrightBoard/securityhound-mcp` so source code never leaves the developer's machine.
2. Fix critical leaked credentials and auth bypasses before public launch or enterprise security diligence.
3. Chain Contract Hound (`contracthound_check_compliance`) to turn verified security hygiene into a 1-page Enterprise Security & Privacy Bridge.

## Guardrails
- Call the live Security Hound MCP tools rather than guessing prices, laws, deadlines, or availability from memory.
- Never fabricate citations, quotes, or numbers not returned by the tool.
- Ask for human approval before spending money, signing legal filings, or sending external messages.
