# Claix — The SQL Firewall for AI Agents (with 1-Click Undo)

Connect Cursor, Grok Build, Claude Code, Codex, or your own production agents (Vercel AI SDK, LangGraph, OpenAI Agents SDK, PydanticAI, Mastra, n8n) to **PostgreSQL, MySQL, MariaDB, SQL Server, and SQLite**. Claix enforces blast-radius limits, masks PII at the source, pauses high-stakes changes for Slack approval, writes a full audit log per agent and `task_id`, and undoes rows, schema, and mixed sessions in one click.

<p>
  <a href="https://www.claix.dev"><img alt="Claix Cloud" src="https://img.shields.io/badge/Claix_Cloud-Managed_Platform-16A34A?style=for-the-badge"></a>
  <a href="https://www.claix.dev/documentation"><img alt="Docs" src="https://img.shields.io/badge/Docs-claix.dev-0EA5E9?style=for-the-badge"></a>
  <a href="https://www.claix.dev/mcp"><img alt="MCP" src="https://img.shields.io/badge/Protocol-MCP-7C3AED?style=for-the-badge"></a>
  <a href="https://www.claix.dev/.well-known/agent.json"><img alt="A2A" src="https://img.shields.io/badge/Protocol-A2A-7C3AED?style=for-the-badge"></a>
  <a href="https://github.com/claix-dev/claix-core"><img alt="Open Source Core" src="https://img.shields.io/badge/Open_Source-Claix_Core_(Apache--2.0)-24292F?style=for-the-badge&logo=github"></a>
</p>

**Claix Cloud** is the managed control plane between AI agents and production SQL databases. **Claix Core** `0.4.3` is the Apache-2.0 self-hosted engine: [claix-dev/claix-core](https://github.com/claix-dev/claix-core).

🌐 **Website:** [www.claix.dev](https://www.claix.dev) · 📚 **Documentation:** [www.claix.dev/documentation](https://www.claix.dev/documentation) · 🛡️ **Guard:** [www.claix.dev/guard](https://www.claix.dev/guard) · ↩️ **Rollback:** [www.claix.dev/rollback](https://www.claix.dev/rollback) · 💳 **Pricing:** [www.claix.dev/pricing](https://www.claix.dev/pricing)

---

## Why Claix Exists

LLMs are probabilistic. Production SQL needs deterministic limits.

Prompts are not permissions. Database `GRANT`s cannot express rules such as “refunds over €200 pause in Slack” or “this agent may touch at most 5 rows”. A full PITR restore is too blunt for a bad 4-row `UPDATE`. Claix checks the statement, captures a surgical undo, and scopes live reads before the model sees the data.

---

## Quick Install (MCP & Agent Plugin — 60 seconds)

This repository is an Agent Plugin. Cursor / Grok Build, Claude Code, and Open Plugins clients can auto-detect `plugin.json`, `mcp.json`, and `skills/`.

### Cursor / Grok Build

1. Open Customize → Plugins, or paste `https://github.com/claix-dev/claix-for-devs` into **Auto (GitHub)** at [grok-build.directory/plugins/new](https://grok-build.directory/plugins/new).
2. Set `CLAIX_API_KEY` to a **runtime** key (`claix_rt_...`) from [Dashboard → API keys](https://www.claix.dev/dashboard/api-keys).
3. Reload. The agent should list Claix Retrieve, Guard, and Rollback tools plus the `claix-database-safety` skill.

### Claude Code

```bash
claude plugin marketplace add claix-dev/claix-for-devs
claude plugin install claix@claix
```

Set `CLAIX_API_KEY` when Claude Code prompts for plugin configuration. You can also load this repository with `--plugin-dir`. Claude Code reads `.claude-plugin/plugin.json` and `.mcp.json`.

### Manual MCP config

```json
{
  "mcpServers": {
    "claix": {
      "type": "http",
      "url": "https://www.claix.dev/mcp",
      "headers": {
        "x-api-key": "claix_rt_..."
      }
    }
  }
}
```

`Authorization: Bearer claix_rt_...` is also accepted. Prefer `x-api-key`. Keep keys out of browsers, mobile apps, and public repos.

REST remains available without MCP:

- **Guard:** `POST https://www.claix.dev/check-sql`
- **Retrieve:** `POST https://www.claix.dev/retrieve/{agent_slug}`
- **A2A:** [`https://www.claix.dev/.well-known/agent.json`](https://www.claix.dev/.well-known/agent.json)
- **OpenAPI:** [`https://www.claix.dev/openapi.yaml`](https://www.claix.dev/openapi.yaml)

Setup guides: [Connect PostgreSQL](https://www.claix.dev/documentation/connect-postgres) · [MySQL](https://www.claix.dev/documentation/connect-mysql) · [MariaDB](https://www.claix.dev/documentation/connect-mariadb) · [SQL Server](https://www.claix.dev/documentation/connect-sqlserver) · [SQLite](https://www.claix.dev/documentation/connect-sqlite) · [Runtime vs Admin API keys](https://www.claix.dev/documentation/api-keys) · [MCP](https://www.claix.dev/documentation/mcp) · [A2A](https://www.claix.dev/documentation/a2a)

### MCP vs A2A

Use **MCP** (`https://www.claix.dev/mcp`) when Cursor, Grok Build, Claude Code, or another MCP client should call Claix tools in the editor. Use **A2A** when another agent or orchestrator discovers Claix and sends JSON-RPC `message/send` tasks. Fetch the public Agent Card at [`https://www.claix.dev/.well-known/agent.json`](https://www.claix.dev/.well-known/agent.json) (also [`/.well-known/agent-card.json`](https://www.claix.dev/.well-known/agent-card.json)), then `POST https://www.claix.dev/a2a` with the same runtime key. This repo includes `agents/claix-sql-firewall.md` and a local card copy at `.well-known/agent-card.json`. The live card remains the source of truth.

---

## Core Pillars (0.4.3)

```text
[ AI Agent / IDE / Workflow ]
              │
              ▼  MCP · REST · A2A
┌─────────────────────────────────────────────────────────────┐
│                         CLAIX                               │
│  Guard     DML + managed DDL · blast radius · Slack pause   │
│  Rollback  1-click row, schema, and mixed task undo         │
│  Retrieve  tenant-scoped reads · PII masked at the source   │
└─────────────────────────────────────────────────────────────┘
              │
              ▼
   PostgreSQL · MySQL · MariaDB · SQL Server · SQLite
```

### Claix Guard (DML + Managed DDL)

Guard parses the statement, rebuilds the rows or catalog it would touch, and returns `allow`, `deny`, or `needs_approval`. You can write rules in plain English in the dashboard; Claix compiles them into deterministic AST rules. Check time never calls a model.

- **Blast-radius limits** cap affected rows, block loops, and keep production traffic from stalling on a migration. Schema Guards can set `lock_timeout_ms` (100–60000).
- **Managed execution.** By default Guard is check-only and your code runs the write. A Guard on `INSERT`, `UPDATE`, `DELETE`, or managed DDL (`create`, `alter`, `drop`, `truncate`, `rls_policy`, `routine`, `grant_revoke`) can set `execute_on_allow`. `merge_replace` stays check-only.
- **Concurrency-safe writes.** DML rechecks live rows and pins the write with tuple CAS. Managed DDL seals a `CatalogWitness` after a READ ONLY catalog preflight.
- **Human approvals.** Mark a rule `needs_approval` to pause in Slack. Approvals are single-use and bound to the statement hash. HTTPS webhooks, including `HMAC-SHA256` signed Rollback sinks and optional Zero-Retention mode, can send the same event to your own infrastructure. Cloud stores Rollback scripts encrypted with AES-256-GCM.
- Schema Guards can also set `allow_lossy_rollback` and `allow_security_policy_mutation`.

### Claix Rollback (1-Click Row, Schema & Mixed Task Undo)

Permissions block unauthorized queries. Rollback protects you when an agent uses a valid permission with the wrong values.

- **Row undo** restores only the rows and columns the write changed, if they still match.
- **Schema undo** on all five engines restores `CREATE`, `ALTER`, `DROP`, and related managed DDL. `rollback_fidelity` is `full` when captured rows can return, or `schema_only` when only structure returns.
- If verify reports `rollback_schema_data_present`, apply stops until a person sets `allow_lossy`.
- **Task undo** groups mixed DDL + DML under one `task_id`. PostgreSQL, SQL Server, and SQLite use `execution_model: atomic_transaction`. MySQL and MariaDB mixed tasks use `compensating_saga`.
- Cloud stores encrypted Rollback history (Basic 5 days, Teams 15, Scale 30). Core keeps local `.sql.gz` files.

### Claix Retrieve

Give agents live answers without dumping schemas into the prompt or syncing tables into a vector store.

- Routes allowlist tables, columns, and tenant row filters.
- PII masks rewrite emails, cards, and secrets in SQL before values reach the model.
- Agents ask through scoped routes. Unexposed columns never appear.
- Retrieve can return raw parameterized rows or typed reasoned answers (booleans, integers, arrays, JSON).

### Security Architecture (runtime vs admin keys & optional 2-DSN DDL isolation)

| Key | Prefix | MCP surface | Use |
| --- | --- | --- | --- |
| **Runtime** | `claix_rt_...` | 5 operational tools: `claix_retrieve_ask`, `claix_guard_check`, `claix_rollback_apply`, `claix_verify_task_rollback`, `claix_apply_task_rollback` | Agents and production backends |
| **Admin** | `claix_adm_...` | Those 5 plus Guard, route, and agent authoring (13 tools) | Dashboard, CI, a person who approves writes |

A runtime key on an admin route returns `403 admin_key_required`. Legacy keys without a prefix stay runtime. An agent cannot loosen its own Guards after a prompt injection.

Default connections use one DSN (`claix_agent`, read-only unless you opt in to writes). Production can store an optional `ddl_dsn` so only Guard-approved managed DDL uses the isolated DDL role. Retrieve and DML keep the primary connection. Dev and staging can stay on 1-DSN.

Details: [Permissions](https://www.claix.dev/permissions) · [API keys](https://www.claix.dev/documentation/api-keys)

---

## Why Claix vs. Raw DB MCP vs. Maintaining 50 Custom Tools

| | Raw DB / Direct MCP | Maintaining 50 custom tools | Claix |
| --- | --- | --- | --- |
| **Schema changes** | Agent sees the live catalog and can issue unbounded SQL | Every renamed column or new table breaks wrappers | Declarative Guards and Retrieve routes follow the schema |
| **Audit** | DB logs rarely name the agent, tenant, or task | Logs scatter across handlers | Central traces per agent, key role, tenant, and `task_id` |
| **PII** | Raw rows enter the prompt | One missed mask leaks | Masks run in SQL before the model sees the value |
| **Undo** | Restore from backup | Custom compensation per endpoint | 1-click row, schema, and task undo |
| **Privilege split** | One connection string | Easy to over-grant a helper | Runtime keys cannot author or approve |

---

## One Engine, Three Ways to Run It

| | **Claix Cloud** | **[Claix Core](https://github.com/claix-dev/claix-core)** | **Claix Enterprise** |
| --- | --- | --- | --- |
| **How** | Hosted at [claix.dev](https://www.claix.dev) | `npx @claix-dev/core@0.4.3` · Apache-2.0 | VPC / self-hosted control plane |
| **Policy** | Dashboard builders | Git-tracked YAML | Visual control plane in your network |
| **Rollback** | Encrypted Cloud vault + signed webhooks | Local `.sql.gz` + CLI | Private storage, zero egress |
| **Approvals** | Slack + HTTPS webhooks | `needs_approval` + `traces.jsonl` | SSO, RBAC, SIEM |

Start free on Cloud, no credit card required. Compare plans at [claix.dev/pricing](https://www.claix.dev/pricing) or read [Claix Core vs. Claix Cloud](https://www.claix.dev/claix-core-vs-claix-cloud). SDKs and client docs: [claix.dev/documentation/sdks](https://www.claix.dev/documentation/sdks).

---

## About This Repository & Contributing

This repository is the public developer hub, Agent Plugin, and issue tracker for **Claix Cloud**.

- Documentation: [claix.dev/documentation](https://www.claix.dev/documentation)
- Self-hosted engine: [github.com/claix-dev/claix-core](https://github.com/claix-dev/claix-core)
- Security reports: `security@claix.dev` — never commit API keys, database credentials, or customer data

Useful contributions: client examples, Guard / Rollback walkthroughs, MCP snippets, and corrections when this file drifts from the live docs.
