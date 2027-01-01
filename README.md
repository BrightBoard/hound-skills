# Hound Pack Skills & MCPs (`BrightBoard/hound-skills`)

Agent Skills (`SKILL.md`) + hosted remote MCP servers for startup founders — by **[BrightBoard AS](https://houndpack.dev)**.

All 9 remote MCP endpoints are **free to connect with zero API keys** and run over Streamable HTTP (`https://mcp.<hound>.dev/mcp`).

## Quick Install (1 Command)

### Install all 11 Agent Skills (`Claude Code`, `Codex`, `Cursor`, `Gemini CLI`, `Antigravity`)
```bash
npx skills add BrightBoard/hound-skills
```

### Add any Hound directly to Claude Code
```bash
claude mcp add --transport http domain-hound https://mcp.domainhound.dev/mcp
claude mcp add --transport http grant-hound https://mcp.granthound.dev/mcp
claude mcp add --transport http tax-hound https://mcp.taxhound.dev/mcp
claude mcp add --transport http visa-hound https://mcp.visahound.dev/mcp
claude mcp add --transport http rightroom https://mcp.rightroom.me/mcp
claude mcp add --transport http contract-hound https://mcp.contracthound.dev/mcp
claude mcp add --transport http raise-hound https://mcp.raisehound.dev/mcp
claude mcp add --transport http sales-hound https://mcp.saleshound.dev/mcp
claude mcp add --transport http runway-hound https://mcp.runwayhound.dev/mcp
```

## All 10 Hounds (1-Click Install)

| Hound | What it fixes | 1-Click Install | Remote MCP Endpoint |
|---|---|---|---|
| **[Domain Hound](https://domainhound.dev)** | Pay less for domains you own, find a great new one, and know which spares to sell. | [Claude](https://claude.ai/directory/domain-hound) · [Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=domain-hound&config=eyJ1cmwiOiAiaHR0cHM6Ly9tY3AuZG9tYWluaG91bmQuZGV2L21jcCJ9) · [VS Code](vscode:mcp/install?%7B%22name%22%3A%20%22domain-hound%22%2C%20%22type%22%3A%20%22http%22%2C%20%22url%22%3A%20%22https%3A%2F%2Fmcp.domainhound.dev%2Fmcp%22%7D) | `https://mcp.domainhound.dev/mcp` |
| **[Grant Hound](https://granthound.dev)** | Find startup grants, R&D tax credits, and cloud/GPU credits ranked by expected cash per founder hour, then draft the application. | [Claude](https://claude.ai/directory/grant-hound) · [Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=grant-hound&config=eyJ1cmwiOiAiaHR0cHM6Ly9tY3AuZ3JhbnRob3VuZC5kZXYvbWNwIn0%3D) · [VS Code](vscode:mcp/install?%7B%22name%22%3A%20%22grant-hound%22%2C%20%22type%22%3A%20%22http%22%2C%20%22url%22%3A%20%22https%3A%2F%2Fmcp.granthound.dev%2Fmcp%22%7D) | `https://mcp.granthound.dev/mcp` |
| **[Tax Hound](https://taxhound.dev)** | Avoid costly US and Nordic-to-US startup tax traps (30-day 83(b), Form 5472, Delaware franchise tax, exit tax, 183-day SPT) with verbatim law citations. | [Claude](https://claude.ai/directory/tax-hound-nordic-to-us-founder-tax) · [Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=tax-hound&config=eyJ1cmwiOiAiaHR0cHM6Ly9tY3AudGF4aG91bmQuZGV2L21jcCJ9) · [VS Code](vscode:mcp/install?%7B%22name%22%3A%20%22tax-hound%22%2C%20%22type%22%3A%20%22http%22%2C%20%22url%22%3A%20%22https%3A%2F%2Fmcp.taxhound.dev%2Fmcp%22%7D) | `https://mcp.taxhound.dev/mcp` |
| **[Visa Hound](https://visahound.dev)** | Know which US visa fits you and your family before you fly or raise money, with 2026 ESTA rules and E-2 cap-table checks. | [Claude](https://claude.ai/directory/visa-hound-2026-esta-us-founder-visas) · [Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=visa-hound&config=eyJ1cmwiOiAiaHR0cHM6Ly9tY3AudmlzYWhvdW5kLmRldi9tY3AifQ%3D%3D) · [VS Code](vscode:mcp/install?%7B%22name%22%3A%20%22visa-hound%22%2C%20%22type%22%3A%20%22http%22%2C%20%22url%22%3A%20%22https%3A%2F%2Fmcp.visahound.dev%2Fmcp%22%7D) | `https://mcp.visahound.dev/mcp` |
| **[Rightroom](https://rightroom.me)** | Find the tech events and side events actually worth going to, see how to get past the door, and plan your week. | [Claude](https://claude.ai/directory/rightroom) · [Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=rightroom&config=eyJ1cmwiOiAiaHR0cHM6Ly9tY3AucmlnaHRyb29tLm1lL21jcCJ9) · [VS Code](vscode:mcp/install?%7B%22name%22%3A%20%22rightroom%22%2C%20%22type%22%3A%20%22http%22%2C%20%22url%22%3A%20%22https%3A%2F%2Fmcp.rightroom.me%2Fmcp%22%7D) | `https://mcp.rightroom.me/mcp` |
| **[Contract Hound](https://contracthound.dev)** | Spot predatory clauses in SAFEs, term sheets, NDAs, and customer contracts before you sign, with fallback redlines. | [Claude](https://claude.ai/settings/connectors) · [Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=contract-hound&config=eyJ1cmwiOiAiaHR0cHM6Ly9tY3AuY29udHJhY3Rob3VuZC5kZXYvbWNwIn0%3D) · [VS Code](vscode:mcp/install?%7B%22name%22%3A%20%22contract-hound%22%2C%20%22type%22%3A%20%22http%22%2C%20%22url%22%3A%20%22https%3A%2F%2Fmcp.contracthound.dev%2Fmcp%22%7D) | `https://mcp.contracthound.dev/mcp` |
| **[Raise Hound](https://raisehound.dev)** | See what your SAFEs really cost you, match active investors, screen portfolio conflicts, and sequence your raise. | [Claude](https://claude.ai/settings/connectors) · [Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=raise-hound&config=eyJ1cmwiOiAiaHR0cHM6Ly9tY3AucmFpc2Vob3VuZC5kZXYvbWNwIn0%3D) · [VS Code](vscode:mcp/install?%7B%22name%22%3A%20%22raise-hound%22%2C%20%22type%22%3A%20%22http%22%2C%20%22url%22%3A%20%22https%3A%2F%2Fmcp.raisehound.dev%2Fmcp%22%7D) | `https://mcp.raisehound.dev/mcp` |
| **[Sales Hound](https://saleshound.dev)** | Fix spam-folder DNS, cut AI fluff from cold emails and launch posts, and find live buyer threads on HN and Reddit. | [Claude](https://claude.ai/settings/connectors) · [Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=sales-hound&config=eyJ1cmwiOiAiaHR0cHM6Ly9tY3Auc2FsZXNob3VuZC5kZXYvbWNwIn0%3D) · [VS Code](vscode:mcp/install?%7B%22name%22%3A%20%22sales-hound%22%2C%20%22type%22%3A%20%22http%22%2C%20%22url%22%3A%20%22https%3A%2F%2Fmcp.saleshound.dev%2Fmcp%22%7D) | `https://mcp.saleshound.dev/mcp` |
| **[Runway Hound](https://runwayhound.dev)** | Know your real cash-zero date, expose hidden SaaS/cloud burn leaks, test hiring impact, and draft honest investor updates. | [Claude](https://claude.ai/settings/connectors) · [Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=runway-hound&config=eyJ1cmwiOiAiaHR0cHM6Ly9tY3AucnVud2F5aG91bmQuZGV2L21jcCJ9) · [VS Code](vscode:mcp/install?%7B%22name%22%3A%20%22runway-hound%22%2C%20%22type%22%3A%20%22http%22%2C%20%22url%22%3A%20%22https%3A%2F%2Fmcp.runwayhound.dev%2Fmcp%22%7D) | `https://mcp.runwayhound.dev/mcp` |
| **[Security Hound](https://securityhound.dev)** | Catch leaked keys, broken auth, prompt injection, and risky packages locally before launch. | [GitHub](https://github.com/BrightBoard/securityhound-mcp) | Local stdio |

## Included Skills (`skills/`)
- `startup-launch-pack` — Meta-workflow chaining the right Hounds in priority order (83(b) -> Contracts -> Runway -> Grants -> Domains -> Sales).
- `domain-hound`, `grant-hound`, `tax-hound`, `visa-hound`, `rightroom`, `contract-hound`, `raise-hound`, `sales-hound`, `runway-hound`, `security-hound`.

## Privacy & Security
- Zero prompt logging (`observability = false` across sensitive Hounds).
- No API keys required to start; optional unified sign-in via `https://auth.houndpack.dev`.
- Licensed under MIT (`LICENSE`).
