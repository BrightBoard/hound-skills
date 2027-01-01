---
name: contract-hound
description: "Spot predatory clauses in SAFEs, term sheets, NDAs, and customer contracts before you sign, with fallback redlines. Use when a founder pastes or asks to review a SAFE, term sheet, customer MSA, DPA, NDA, advisor agreement, ARR commitment, IP/open-source license, GDPR/EU AI Act compliance, or founder vesting/PIIA corporate setup."
---

# Contract Hound

Spot predatory clauses in SAFEs, term sheets, NDAs, and customer contracts before you sign, with fallback redlines.

- **MCP Endpoint:** `https://mcp.contracthound.dev/mcp` (Streamable HTTP, no API key required)
- **Website:** https://contracthound.dev

## Available Tools
- `contracthound_audit_contract` — Rank the worst traps in a contract, SAFE, or term sheet with exact quotes and edits.
- `contracthound_get_redline` — Return ready-to-send fallback clause language and a short negotiation email.
- `contracthound_check_arr_quality` — Grade whether a customer contract's revenue survives VC diligence.
- `contracthound_check_ip_license` — Screen open-source and commercial licenses for copyleft or model-training restrictions.
- `contracthound_check_compliance` — Check GDPR, DPA, EU AI Act tier, and generate a 1-page Enterprise Security & Privacy Bridge.
- `contracthound_check_corporate_setup` — Audit diligence-killing founder gaps: vesting, pre-inc IP assignment, SHA, 83(b), and trademarks.

## Recommended Workflow
1. Ask the user to strip personal names/emails if needed, then call `contracthound_audit_contract` on the pasted clauses.
2. Present the #1 highest-exposure trap first with its exact quote and suggested edit.
3. Fetch ready-to-send fallback language with `contracthound_get_redline` and note that licensed counsel should sign off on binding deals.

## Guardrails
- Call the live Contract Hound MCP tools rather than guessing prices, laws, deadlines, or availability from memory.
- Never fabricate citations, quotes, or numbers not returned by the tool.
- Ask for human approval before spending money, signing legal filings, or sending external messages.
