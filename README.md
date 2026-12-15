# Claix Cloud — The Deterministic SQL Firewall & Scoped Data Layer for AI Agents

> Validate every SQL write your AI agents propose, generate automatic read-only **Rollback** scripts for allowed changes, and enforce strict row and column boundaries on live reads—without moving your data or granting Claix write access.

<p>
  <a href="https://www.claix.dev"><img alt="Claix Cloud" src="https://img.shields.io/badge/Claix_Cloud-Managed_Platform-16A34A?style=for-the-badge"></a>
  <a href="https://www.claix.dev/documentation"><img alt="Docs" src="https://img.shields.io/badge/Docs-claix.dev-0EA5E9?style=for-the-badge"></a>
  <a href="https://www.claix.dev/mcp"><img alt="MCP" src="https://img.shields.io/badge/Protocol-MCP-7C3AED?style=for-the-badge"></a>
  <a href="https://www.claix.dev/.well-known/agent.json"><img alt="A2A" src="https://img.shields.io/badge/Protocol-A2A-7C3AED?style=for-the-badge"></a>
  <a href="https://github.com/claix-dev/claix-core"><img alt="Open Source Core" src="https://img.shields.io/badge/Open_Source-Claix_Core_(Apache--2.0)-24292F?style=for-the-badge&logo=github"></a>
</p>

**Claix Cloud** is the managed control plane between AI agents and production SQL databases (**PostgreSQL, MySQL, MariaDB, SQL Server, and SQLite**). Connect once with a strictly **read-only** database role and govern every agent interaction over **MCP, REST, and A2A**—with zero infrastructure or model keys to manage.

🌐 **Website:** [claix.dev](https://www.claix.dev) · 📚 **Documentation:** [claix.dev/documentation](https://www.claix.dev/documentation) · 🛡️ **Guard & Rollback:** [claix.dev/rollback](https://www.claix.dev/rollback) · 💳 **Pricing:** [claix.dev/pricing](https://www.claix.dev/pricing)

---

## Why Claix Exists

LLMs are probabilistic; production SQL databases require deterministic guarantees.

When teams connect coding agents (Claude Code, Cursor, Codex), support bots, or automated workflows (n8n, Make, LangChain) to a live database, native SQL roles and system prompts leave a dangerous gap:
- **Prompts are not permissions** — instructions in a prompt can be ignored or bypassed via indirect prompt injection.
- **Database `GRANT`s can't express business logic** — like *"discounts up to 20%"*, *"max 5 rows per query"*, or *"pause in Slack for refunds over €200"*.
- **Full database backups (PITR) are too blunt for agent mistakes** — restoring an entire database to 15 minutes ago to fix a bad 4-row agent `UPDATE` wipes out every legitimate customer transaction written afterward.

Claix closes all three gaps over a **strictly read-only connection**. Claix decides and prepares your recovery script; your own code executes writes.

---

## Two Modules. Complete Database Control.

```text
[ AI Agent / IDE / Workflow ]
              │
              ▼  (MCP · REST · A2A)
┌─────────────────────────────────────────────────────────────┐
│                         CLAIX CLOUD                         │
│                                                             │
│  1. CLAIX GUARD (+ Built-in Rollback)                       │
│     • Deterministic AST & live catalog check (Zero LLMs)    │
│     • Verdicts: allow | deny | needs_approval (Slack)       │
│     • Captures row/schema Rollback .sql before allow        │
│                                                             │
│  2. CLAIX RETRIEVE                                          │
│     • Table, column & multi-tenant row boundaries           │
│     • Live database reads (no stale vector copies)          │
│     • Raw rows or typed, reasoned answers                   │
└─────────────────────────────────────────────────────────────┘
              │
              ▼  (Strictly READ-ONLY Database Role)
   [ PostgreSQL · MySQL · MariaDB · SQL Server · SQLite ]
```

### 1. Claix Guard (with Built-in Rollback)
Check every SQL statement an agent proposes before your code runs it—covering `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `ALTER`, `DROP`, `CREATE`, `RLS`, `GRANT`, `MERGE`, and `ROUTINE`.

- **Plain-English to Deterministic Rules:** Write rules in plain English in the dashboard. Claix compiles them into deterministic AST rules with test cases—**zero AI models decide at check time** (fail-closed by default).
- **Built-in Rollback:** Enable the Rollback switch on any Guard. Right before returning `allow`, Claix reads the exact affected rows or schema definition and generates a transactional `BEGIN ... COMMIT` `.sql` restore script—encrypted in Cloud (`AES-256-GCM`), previewable in one click, or pushed straight to your servers via `HMAC-SHA256` signed webhooks (including **Zero-Retention** mode).
- **Tamper-Proof Slack Approvals:** Mark high-stakes rules as `needs_approval` to pause execution and approve or reject in one click from Slack, cryptographically bound to the `SHA-256` hash of the statement and parameters.

### 2. Claix Retrieve
Give agents live, accurate answers from your database without dumping raw schemas into prompts or syncing tables into vector stores.

- **Scoped Routes & Agents:** Choose the exact tables, columns, and tenant row filters each agent is allowed to touch. Unexposed columns structurally do not exist for the agent.
- **Raw or Typed Answers:** Return pure parameterized query rows (`raw` mode) or typed booleans, integers, arrays, and JSON objects (`reasoned` mode) powered by Claix Cloud's managed model.

---

## Connect in Seconds

Drop Claix Cloud directly into **Claude Code, Cursor, Claude Desktop, Windsurf**, or any MCP client with zero local servers:

```json
{
  "mcpServers": {
    "claix": {
      "url": "[https://www.claix.dev/mcp](https://www.claix.dev/mcp)",
      "headers": {
        "x-api-key": "<YOUR_CLAIX_API_KEY>"
      }
    }
  }
}
```

Or call the hosted HTTPS endpoints directly from any backend, SDK, or n8n/Make workflow:
- **Check a proposed write (`Guard`):** `POST https://www.claix.dev/check-sql`
- **Query scoped live data (`Retrieve`):** `POST https://www.claix.dev/retrieve/{agent_slug}`
- **Agent-to-Agent discovery (`A2A`):** [`https://www.claix.dev/.well-known/agent.json`](https://www.claix.dev/.well-known/agent.json)
- **OpenAPI specification:** [`https://www.claix.dev/openapi.yaml`](https://www.claix.dev/openapi.yaml)

👉 **Full setup guides, SQL role templates, and API reference:** **[claix.dev/documentation](https://www.claix.dev/documentation)**

---

## Choose How You Run Claix

| | **Claix Cloud** *(This Repo)* | **[Claix Core](https://github.com/claix-dev/claix-core)** *(Open Source · Apache-2.0)* | **Claix Enterprise** |
| --- | --- | --- | --- |
| **Deployment** | Fully managed at `claix.dev` | Self-hosted CLI (`npx`) & Docker | 100% Private VPC / On-Premises |
| **Policy Management** | Visual Guard & Route builder + Sandbox | Git-tracked YAML files | Visual control plane inside your VPC |
| **Rollback Storage** | Encrypted Cloud Vault (7–90d) & Signed Webhooks | Local compressed `.sql.gz` files + CLI | Private S3 / Blob buckets + Zero Egress |
| **Approvals & Audit** | 1-click Slack Approvals + Team Audit Log | `needs_approval` verdict + local `traces.jsonl` | SAML/OIDC SSO, RBAC & SIEM streaming |

Start free on Claix Cloud (no credit card required). Compare plans and quotas at **[claix.dev/pricing](https://www.claix.dev/pricing)** or see the full breakdown at **[Claix Core vs. Claix Cloud](https://www.claix.dev/claix-core-vs-claix-cloud)**.

---

## About This Repository & Contributing

This repository serves as the public developer hub, integration reference, and issue tracker for **Claix Cloud** APIs, client snippets, and workflow templates.

- **Documentation & API Reference:** [claix.dev/documentation](https://www.claix.dev/documentation)
- **Self-Hosted Open-Source Engine:** [github.com/claix-dev/claix-core](https://github.com/claix-dev/claix-core)
- **Security & Vulnerability Reporting:** Email `security@claix.dev` (never commit API keys, database credentials, or customer data).
