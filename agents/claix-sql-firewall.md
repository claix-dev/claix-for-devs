---
name: claix-sql-firewall
description: Call Claix Cloud as an A2A SQL firewall for Retrieve, Guard, and Rollback on PostgreSQL, MySQL, MariaDB, SQL Server, and SQLite. Use a runtime API key, reuse task_id across multi-step writes, and verify rollback before apply.
---

# Claix SQL firewall (A2A)

Claix Cloud is the SQL firewall between an agent and a live database. Discover the agent, then send JSON-RPC work to `POST https://www.claix.dev/a2a`.

Live Agent Card (public, no API key):

- `GET https://www.claix.dev/.well-known/agent.json`
- `GET https://www.claix.dev/.well-known/agent-card.json`

This repository also ships a copy at `.well-known/agent-card.json`. The live card is the source of truth for protocol fields. Docs: https://www.claix.dev/documentation/a2a

## When to use A2A

Use A2A when another agent or orchestrator talks to Claix over JSON-RPC (`message/send`, `tasks/get`, `tasks/cancel`, `tasks/pushNotificationConfig/set`). Use MCP when an IDE or coding agent should call Claix tools directly. Both surfaces use the same API key.

## Supported engines

PostgreSQL, MySQL, MariaDB, SQL Server, and SQLite. Cloud SQLite is an uploaded file: live role audit, `execute_on_allow`, and SQL grants are not available on that connection type.

## Authentication

- Give this agent a **runtime** key (`claix_rt_...`). Send `x-api-key` or `Authorization: Bearer`.
- Keep **admin** keys (`claix_adm_...`) off the agent. Authoring Guards, routes, and agents, and approving `needs_approval`, require an admin key. A runtime key on those paths returns `403 admin_key_required`.
- The published A2A skills are operational: `retrieve`, `guard-check`, `guard-preview`, `rollback-verify`, `rollback-apply`, `task-rollback-verify`, `task-rollback-apply`, and `guard-doctor`. They do not author policy.
- Missing or invalid key: HTTP 401 and JSON-RPC `-32001`. Limit: 60 requests per minute per API key.

## Reads

- Call skill `retrieve` with `agent_name` and the question. Tenant scope stays out of band.
- Prefer Retrieve over raw table dumps. PII is masked in SQL before values reach the model.

## Writes and migrations

- Send every DML write and every managed DDL change through `guard-check` before anything runs.
- Use `guard-preview` (`dry_run: true`) before a critical change. Preview does not write and does not capture Rollback.
- Reuse the same `task_id` on every Guard call in a multi-step session so mixed DDL + DML can be verified and undone together.
- If the result is `needs_approval`, stop and wait for a person. This agent cannot approve its own write.
- Run SQL yourself only when the check allowed it and Claix did not already execute it.

## Rollback

- After an unexpected allowed write, call `task-rollback-verify` with the session `task_id`, then `task-rollback-apply` when verify reports the chain is ready.
- For one stored artifact, call `rollback-verify`, then `rollback-apply` only when `allow_apply` is on and verify is ready.
- If verify reports `rollback_schema_data_present`, stop unless a person sets `allow_lossy`.
