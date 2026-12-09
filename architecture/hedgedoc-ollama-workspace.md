---
id: ARCH-001
type: architecture
title: HedgeDoc and Ollama Workspace
version: 0.1.0
status: draft
owner: "@rohithtp"
service: []
created_at: 2026-12-09
last_reviewed: 2026-12-09
review_cadence_days: 90
ai_assisted: true
agent_id: copilot-sdk
relationships:
  depends_on:
    - ADR-0001
    - ADR-0002
    - ADR-0003
---

# HedgeDoc and Ollama Workspace

## C4 Context

The workspace provides collaborative Markdown editing and optional local AI assistance. Users access HedgeDoc through a TLS-terminating reverse proxy. Note content and inference prompts remain on-premise. The design is a draft target and does not claim that any component is deployed.

See the [C4 context and container diagram](../diagrams/hedgedoc-ollama-workspace.mmd).

## C4 Container

| Container | Responsibility | Network and data boundary |
| --- | --- | --- |
| User browser | Edit notes, render Markdown, and review AI suggestions | Connects to HedgeDoc through the approved access boundary |
| TLS reverse proxy | Terminate TLS and route HedgeDoc application traffic | Only approved listener for inbound HTTP(S), normally ports `80` and `443`; enforce the selected access policy |
| HedgeDoc | Collaborative Markdown editing, rendering, and revision history | Uses PostgreSQL and persistent upload storage; configured for its external URL and proxy |
| PostgreSQL | Persist HedgeDoc structured application data | Internal-only; no LAN or internet listener |
| Upload storage | Persist images uploaded to notes | Persistent local filesystem storage, backed up separately from PostgreSQL |
| Local helper or internal AI proxy | Obtain note Markdown and request local inference | Runs with Ollama on its host; a shared proxy, if selected, is authenticated and rate-limited |
| Ollama | Run the approved model and return inference results | API listens on `127.0.0.1:11434`; model files are staged separately from inference |

The selected integration mode, deployment platform, hostname, identity provider, model, storage paths, and retention policy remain deployment inputs. In a container deployment, loopback connectivity must be tested at the helper-to-Ollama boundary; a container's loopback is not the host's loopback.

## Dependencies

- The exact HedgeDoc release and its documented PostgreSQL, upload, external URL, and reverse-proxy settings.
- A PostgreSQL instance and protected persistent storage for its data.
- Persistent filesystem storage and backup capacity for uploaded images.
- An approved TLS reverse proxy and an access policy: internal/VPN restriction or centrally managed authentication.
- Ollama and an approved model staged on-premise before outbound access is denied.
- Either a local sidecar/CLI helper or an authenticated, rate-limited internal proxy. The specific mode is not selected by this architecture.
- Protected backup storage and a restore procedure for both PostgreSQL and uploads.

## Data Flow

1. A user connects over TLS through the reverse proxy. The proxy applies the selected network or identity policy and routes only HedgeDoc application traffic.
2. HedgeDoc reads and writes note and revision data in PostgreSQL and writes uploaded images to persistent filesystem storage.
3. For an AI request, the selected local helper retrieves the note Markdown (including authenticated access when required) and sends the prompt to Ollama at `127.0.0.1:11434`.
4. Ollama returns an inference result to the helper. The helper presents copy-ready suggestions for human review; it does not silently overwrite notes.
5. Inference is tested with outbound network access denied. Model acquisition is a separate, controlled staging activity.
6. Daily backups capture PostgreSQL and upload storage. A restore test verifies both datasets and image links.

The helper must not log note contents, prompts, or access credentials. Loopback binding restricts inbound access but does not enforce outbound isolation; egress controls and their verification are separate requirements.

## Decision Records

- [ADR-0001: Persist HedgeDoc data in PostgreSQL and filesystem storage](../adr/0001-hedgedoc-persistence.md)
- [ADR-0002: Constrain network exposure and inference egress](../adr/0002-private-network-boundaries.md)
- [ADR-0003: Keep AI assistance local and human-reviewed](../adr/0003-local-human-reviewed-ai.md)

The related [implementation note](../impl-notes/impl-001-hedgedoc-ollama.md) contains deployment inputs and acceptance checks.

## Changelog

- 0.1.0 (2026-12-09): Initial draft architecture for the Phase 1 workspace.
