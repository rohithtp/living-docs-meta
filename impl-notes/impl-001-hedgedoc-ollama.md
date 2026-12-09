---
id: IMPL-001
type: impl-note
title: Phase 1 HedgeDoc and Ollama Workspace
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
  implements:
    - ARCH-001
    - ADR-0001
    - ADR-0002
    - ADR-0003
---

# Phase 1 HedgeDoc and Ollama Workspace

## Context & Scope

This note turns the [Phase 1 implementation plan](../plan/phase-implementation.md) into a deployment and verification checklist for a self-hosted collaborative Markdown workspace with local AI assistance.

The target consists of HedgeDoc, PostgreSQL, persistent image-upload storage, a TLS-terminating reverse proxy, and Ollama. This is a draft target design; it does not assert that any service has been deployed. The service catalog currently has no registered services, and the deployment hostname, hosting platform, identity provider, and service owner beyond this repository's current CODEOWNERS entry are not yet specified.

See the [workspace architecture](../architecture/hedgedoc-ollama-workspace.md) and its draft decisions: [ADR-0001](../adr/0001-hedgedoc-persistence.md), [ADR-0002](../adr/0002-private-network-boundaries.md), and [ADR-0003](../adr/0003-local-human-reviewed-ai.md).

## Implementation Details

### 1. Confirm deployment inputs

Before provisioning, decide and record:

- The internal HedgeDoc hostname and the reverse-proxy host.
- Whether HedgeDoc access is VPN/internal-network-only or uses central OIDC/OAuth2 or LDAP authentication.
- The host or internal network on which PostgreSQL and Ollama run.
- Persistent storage locations and retention requirements for PostgreSQL and HedgeDoc uploads.
- The approved Ollama model and how it will be staged on-premise.

Keep credentials and private host-specific values in the deployment secret store or local environment, not in this repository.

### 2. Establish the data and access boundary

- Create persistent storage for PostgreSQL data and HedgeDoc image uploads.
- Place PostgreSQL on an internal-only network. Do not publish its port to the LAN or internet.
- Configure the reverse proxy to terminate TLS and route only the HedgeDoc application traffic.
- Restrict externally reachable listeners to the reverse proxy on ports `80` and `443`.
- Apply the chosen authentication or network restriction at the proxy and HedgeDoc layers as appropriate.

### 3. Deploy HedgeDoc with PostgreSQL

- Configure HedgeDoc to use the PostgreSQL instance and a dedicated database/user.
- Mount the upload directory on persistent local storage.
- Configure HedgeDoc's externally visible URL and TLS/proxy behavior according to the selected HedgeDoc release.
- Verify that two or more users can edit the same note concurrently, and that Markdown, Mermaid diagrams, math, revisions, and uploaded images work after a service restart.

Use the configuration names and proxy settings documented for the exact HedgeDoc release selected for deployment; do not copy credentials into checked-in configuration.

### 4. Deploy Ollama for local inference

- Run Ollama on the host that will run the local helper or internal proxy.
- Set `OLLAMA_HOST=127.0.0.1:11434`; do not publish port `11434` on a LAN-facing interface.
- Stage approved model files before the offline inference test. Model downloads require separate network access; the acceptance test for inference must run with outbound network access denied.
- Verify the API responds locally at `http://127.0.0.1:11434` and is unreachable from another machine on the LAN.

### 5. Integrate AI without exposing the model API

HedgeDoc has no native LLM plugin. Select one supported integration:

- **Local sidecar or CLI helper:** Run the helper on the Ollama host. It downloads the note Markdown from `https://<hedgedoc-host>/<note-id>/download`, sends the text to `http://127.0.0.1:11434/api/generate` for summarization or linting, and emits copy-ready Markdown. Handle authenticated notes without logging credentials or note contents.
- **Internal team proxy:** For shared assistance, run an authenticated, rate-limited proxy on the Ollama host. Permit Ollama access only from that proxy through loopback. Expose the proxy only on the approved internal network; never expose port `11434` directly.

In both cases, keep note content and model prompts on-premise. The helper should return suggestions for user review rather than silently overwrite notes.

### 6. Back up and verify restoration

- Schedule a daily PostgreSQL `pg_dump` to protected backup storage.
- Back up the HedgeDoc upload directory on the same daily schedule.
- Protect backups with access controls and retention appropriate to the workspace data.
- Perform a restore test for both the database and upload directory, then verify that restored notes and image links work.
- Record the backup job outcome and restore-test evidence before declaring the phase complete.

### 7. Phase 1 acceptance checks

- [ ] Multiple users can concurrently edit and render Markdown and Mermaid notes.
- [ ] Notes persist in PostgreSQL across service restarts.
- [ ] Uploads persist across service restarts and restored notes can load their images.
- [ ] HedgeDoc is reachable over TLS only through the approved access boundary.
- [ ] Daily database and upload backups run, and a restore of both has been verified.
- [ ] Ollama responds on `127.0.0.1:11434` and cannot be reached from the LAN or public internet.
- [ ] Inference succeeds with outbound network access denied and no external egress observed.
- [ ] AI output is returned for human review and is not silently written back to HedgeDoc.

Do not mark this implementation active until the deployment details are recorded, the service is registered in `catalog/services.yaml`, and all acceptance checks pass.

## Gotchas

- Binding a containerized Ollama process to its own `127.0.0.1` does not automatically make it reachable from a host-side helper. Choose and test the deployment network deliberately; do not solve this by publishing the API on all interfaces.
- A loopback bind limits inbound reachability but does not itself prevent outbound connections. Enforce and test the no-egress inference requirement separately.
- Model acquisition may require network access. Stage models before the isolated inference test and keep model-pull traffic distinct from inference traffic.
- HedgeDoc note downloads may require authentication. Do not put access tokens in command history, logs, or generated output.
- PostgreSQL backups alone are insufficient if uploaded images are stored separately; restore and verify both.
- Follow AGPL-3.0 requirements if HedgeDoc source code is modified and the modified version is served over a network. Unmodified self-hosting does not require publishing source modifications.

## Changelog

- 0.1.0 (2026-12-09): Initial draft of Phase 1 deployment and acceptance notes.
