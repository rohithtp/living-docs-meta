---
id: ADR-0003
type: adr
title: Keep AI Assistance Local and Human-Reviewed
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

# ADR-0003: Keep AI Assistance Local and Human-Reviewed

## Context

HedgeDoc has no native LLM plugin. The workspace needs optional summarization or linting without sending note content to an external inference service or silently changing canonical notes. Note downloads may require authentication.

## Decision

Perform inference with the locally hosted Ollama service and keep note content and prompts on-premise. Use either a local sidecar/CLI helper or, if shared assistance is required, an authenticated and rate-limited internal proxy. The deployment must select and document one mode before implementation; this ADR does not choose between them.

Return copy-ready suggestions for explicit human review. Do not silently write model output back to HedgeDoc. Helpers must not log note contents, prompts, or access credentials.

## Consequences

- The approved model must be staged locally, and inference must pass with outbound network access denied.
- The selected helper or proxy must securely retrieve authenticated notes where needed.
- A local helper minimizes shared-service exposure but may require each user to run it; an internal proxy supports shared access but adds an authenticated service and operational controls.
- Human review remains part of the content workflow; automatic editing is out of scope.
- Authentication tokens and note text must be excluded from command history, logs, and generated output.

## Alternatives Considered

- **Use an external hosted LLM API:** Rejected because note content and prompts must remain on-premise.
- **Wait for or build a native HedgeDoc plugin:** Not selected because HedgeDoc has no native LLM plugin and the target needs a separate local integration.
- **Have the helper automatically edit notes:** Rejected because model output must remain a suggestion until a user reviews it.
- **Choose a sidecar/CLI helper or shared proxy now:** Deferred until the intended user experience and access model are decided.
