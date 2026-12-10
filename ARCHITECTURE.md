# Architecture

The maintainer check's reviewer reads this on every pull request. Keep it under 2,000 characters and true. Protected by the fence: only the owner changes it.

## Modules
In `src/ifc_sql_mcp`; each imports only what its line names.
- `config`, `logging_config`: settings from `IFC_SQL_*` variables; logs. Nothing.
- `db`: schema, engines, migrations, view SQL, embedded PostgreSQL. `config`.
- `ingest`: extract and geometry (the only IfcOpenShell users), transform (pure), load (one transaction). `db`.
- `dq`: the rule catalogue in `rules/`, its sync and runs. `db`, `ingest`.
- `server`: the MCP server, read-only. `db`.
- `viewer`: scenes, `ifc-sql view`, the feed, the demo. `db`, `ingest`, `server`.
- `watch`: load and check each export saved to a folder. `ingest`, `dq`.
- `cli`: the `ifc-sql` commands. Any.

## Rules
- Imports follow the list above. Two known exceptions, to remove and never to copy: `ingest` imports `viewer.scene`, `server` imports `viewer.event`. No tool checks imports yet.
- stdout carries the MCP protocol: logs go to stderr.
- The schema changes only in a new Alembic migration; a migration or view file in use never changes.
- CI keeps coverage at 100 % and ruff, ruff format and strict mypy clean.

## Decisions
- PostgreSQL through SQLAlchemy Core and psycopg 3: the database enforces the model with keys and CHECK constraints (ADR 1).
- Properties in a typed EAV table on one `object` supertable, so every fact has a real foreign key (ADR 2).
- Ingest is idempotent: a file is known by its SHA-256, and every attempt is recorded (ADR 4).
- The server and the viewer read as `ifc_reader`, and `run_sql` passes four layers: SQL an LLM writes is untrusted (ADR 6).
- The viewer serves 127.0.0.1 only, behind a Host check and a token (ADR 14).
- Each record in `docs/adr` gives the alternatives rejected.
