---
id: ADR-0002
type: adr
title: Constrain Network Exposure and Inference Egress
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

# ADR-0002: Constrain Network Exposure and Inference Egress

## Context

HedgeDoc is a network-facing collaboration application, while PostgreSQL and the Ollama API are supporting services that do not need direct LAN or public exposure. Local inference must work without external network access. Binding Ollama to loopback limits inbound reachability but does not prevent outbound traffic.

## Decision

Route inbound HedgeDoc traffic through a TLS-terminating reverse proxy and expose only the approved proxy listeners, normally ports `80` and `443`. Keep PostgreSQL internal-only. Bind Ollama to `127.0.0.1:11434` on the host that runs the local helper or proxy, and do not publish its API on a LAN-facing interface. Enforce and verify outbound network denial separately during inference acceptance testing.

In containerized deployments, deliberately configure and test helper-to-Ollama connectivity; do not broaden the Ollama listener to all interfaces to work around an incorrect loopback assumption.

## Consequences

- The reverse proxy becomes the ingress and TLS policy enforcement point for HedgeDoc.
- The chosen access policy (VPN/internal-network restriction or central authentication) must be recorded before deployment.
- PostgreSQL and Ollama require deployment-specific private networking and must not be reachable directly from unapproved clients.
- Local inference requires separate controls and evidence for inbound exposure and outbound egress.
- Staging model files may require a separate, controlled network-enabled step before the no-egress test.
- Proxy or network misconfiguration can prevent legitimate access; connectivity must be verified without weakening the service boundary.

## Alternatives Considered

- **Expose PostgreSQL or Ollama directly on the LAN:** Rejected because clients would bypass the intended application and access boundaries.
- **Expose Ollama publicly and rely on authentication at the API:** Rejected; the target requires a private local model API, not merely an authenticated public one.
- **Assume loopback binding guarantees offline inference:** Rejected because it controls inbound binding only and does not restrict outbound connections.
- **Choose either internal-only access or central identity now:** Deferred because the identity provider and deployment boundary are not yet specified.
