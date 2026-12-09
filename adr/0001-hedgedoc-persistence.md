---
id: ADR-0001
type: adr
title: Persist HedgeDoc Data in PostgreSQL and Filesystem Storage
version: 1.0.0
status: draft
owner: "@rohithtp"
service: []
created_at: 2026-12-09
last_reviewed: 2026-12-09
review_cadence_days: 90
ai_assisted: true
agent_id: copilot-sdk
---

# ADR-0001: Persist HedgeDoc Data in PostgreSQL and Filesystem Storage

## Context

The workspace requires multi-user collaboration, durable notes and revisions, and uploaded images that survive service restarts. The implementation note recommends PostgreSQL for concurrent sessions and a persistent local filesystem volume for uploads. Database and upload data are separate backup and restore units.

## Decision

Use PostgreSQL for HedgeDoc structured application data and persistent filesystem storage for uploaded images. Back up both datasets daily to protected storage and verify restoration of both, including image links. Use a dedicated database and database user for HedgeDoc.

This is a draft decision for human review. It does not select a PostgreSQL host, storage path, retention period, or backup product.

## Consequences

- Notes and revisions use a database suited to concurrent multi-user sessions.
- Uploaded images remain available across application restarts when the persistent volume is correctly mounted.
- Backup and restore operations must coordinate two data stores; a PostgreSQL-only backup is incomplete.
- Operators must protect both the database credentials and backup contents.
- SQLite and database-only backup workflows are not the target design.

## Alternatives Considered

- **SQLite for HedgeDoc data:** Lower infrastructure overhead, but PostgreSQL is preferred for the planned concurrent multi-user use.
- **Store uploads only inside an ephemeral container filesystem:** Simpler initial setup, but uploads would not reliably survive replacement or restart.
- **Use an external object store for uploads:** Not selected; the target specifies on-premise local filesystem storage. Revisit if scale or durability requirements change.
