# Implementation Note: Pure Open-Source Workspace Stack

## Scope

Roll out a self-hosted, open-source collaboration and task-management stack with optional local AI assistance. Keep inference and data on-premise.

| Phase | Core components | License |
| --- | --- | --- |
| 1 | HedgeDoc + Ollama (`127.0.0.1`) | AGPL-3.0 / MIT |
| 2 | Kanboard or WeKan | MIT |

## Phase 1: Real-Time Markdown and Local AI

**Objective:** Establish a live, multi-user Markdown workspace for team documentation and architecture notes, paired with a private, localhost-bound LLM endpoint.

### HedgeDoc deployment

- **Role:** Real-time collaborative Markdown editor with Mermaid diagrams, math, and revision history.
- **Persistence:** Use PostgreSQL, recommended over SQLite for concurrent multi-user sessions, and a local filesystem volume for image uploads.
- **Access and authentication:** Place HedgeDoc behind a reverse proxy such as Caddy or Nginx with TLS termination. Configure OIDC/OAuth2 or LDAP if central identity is required; otherwise restrict access to the internal network or VPN.

### Ollama local inference

- **Binding:** Set `OLLAMA_HOST=127.0.0.1:11434` so the inference API is not exposed to the LAN or public internet.
- **Integration:** HedgeDoc does not include a native LLM plugin. Use one of these approaches:
  - **Sidecar or CLI helper:** Download raw Markdown from `https://<hedgedoc-host>/<note-id>/download`, send it to `http://127.0.0.1:11434/api/generate` for summarization or linting, and produce copy-ready Markdown.
  - **Internal proxy:** For team-shared AI assistance, expose Ollama only to a small internal backend proxy with rate limiting and authentication. Do not expose port `11434` directly.

### Phase 1 exit criteria

- Multiple users can concurrently edit and render Markdown and Mermaid notes in HedgeDoc, with persistent PostgreSQL storage.
- Automated daily `pg_dump` and upload-directory backups are verified.
- Ollama responds on `127.0.0.1:11434` with zero external network egress during inference.

## Phase 2: Kanban Execution Layer

**Objective:** Add structured task tracking and project boards that link directly to Phase 1 HedgeDoc specifications.

### Select a board

Choose based on infrastructure footprint and user experience:

| Dimension | Kanboard | WeKan |
| --- | --- | --- |
| License | MIT | MIT |
| Footprint | Minimal RAM; PHP with SQLite or PostgreSQL | Higher RAM; Node.js/Meteor with MongoDB |
| UX style | Fast, utilitarian, keyboard-friendly | Rich, real-time, Trello-like boards |
| Best fit | Lean operations and minimal overhead | Teams that value live drag-and-drop board updates |

**Recommendation:** Default to Kanboard to minimize operational overhead and potentially reuse the Phase 1 PostgreSQL instance. Choose WeKan only when real-time board updates justify maintaining a separate MongoDB instance.

### Cross-phase integration

- **Linking:** Use HedgeDoc permalinks in board card descriptions as the source of truth for design specifications, and include board or card URLs in HedgeDoc document headers.
- **Optional local AI triage:** Reuse the Phase 1 Ollama endpoint through webhooks to summarize long card threads or draft acceptance criteria locally. Kanboard and WeKan support outgoing webhooks.

### Phase 2 exit criteria

- The Kanban service is behind the same reverse proxy and SSO/authentication boundary as HedgeDoc.
- Backups cover Kanboard's PostgreSQL or SQLite database, or WeKan's MongoDB using `mongodump`.
- The team workflow is established: specifications live in HedgeDoc and execution states live on the board.

## Operational and Security Guardrails

- **Network isolation:** Keep PostgreSQL, MongoDB (if using WeKan), and Ollama on an internal Docker or host network. Only the reverse proxy listens on ports `80` and `443`.
- **License compliance:** HedgeDoc is AGPL-3.0. If HedgeDoc source code is modified and served over a network, make those modifications available under AGPL-3.0. Unmodified self-hosting does not require source release. Kanboard, WeKan, and Ollama are MIT-licensed.
