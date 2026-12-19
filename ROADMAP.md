# Roadmap

This roadmap tracks technical and documentation milestones for Spin the Web.

## `v1.0.0` (Current Release Target)

- Publish `webspinner` `v1.0.0` under `AGPL-3.0-or-later` with built-in `Common` and `Studio` webbaselets.
- Ship hardened runtime baseline: pooled MySQL and PostgreSQL connections with coalesced reconnect, SSRF/redirect/size/timeout guards on `o(...)`, `AbortSignal` timeouts on API/OIDC requests, serialized `users.json` writes, login rate limiting, and `secureResponse` headers on redirects.
- Maintain aligned `WBOL 1.1` schema (`schemas`, `Apache-2.0`) and `stw.agent.v1` read-only governance contract.
- Provide a reproducible starter portal demo orchestrating multiple connectors and RBV roles.
- Complete public documentation alignment across `.github`, `project`, `schemas`, `webbaselets`, `webspinner/README.md`, and `webspinner/wiki`.

## `v1.1` (Systems Orchestration Expansion)

- **Multi-step action pipelines:** Declarative sequential connector calls passing step outputs through WBPL with transactional/compensation hooks.
- **Bidirectional `STWAPI`:** Lift `GET`-only and single-row limits to support RBV-governed write endpoints and inbound webhooks.
- **Runtime agent orchestration:** Action-bounded `stw.agent` / MCP tool exposure enforcing runtime RBV and signed action tokens.
- **Event push & async jobs:** Targeted WebSocket refresh notifications from inbound events and background execution with retries for slow cross-system actions.

## Ecosystem & Scale

- Expand public `webbaselets` catalog (`BPMS`, `CRM`, `ERP`, `MES`, `QC`) alongside `Calibration.wbol`.
- Synchronize `book` chapters with `v1.0.0` runtime semantics and orchestration terminology.
- Externalize session, lock, and token state (`v1.2`) to support horizontal multi-node scaling.
- Extend schema validation beyond XSD `1.0` constraints (JSON metadata, WBLL grammar, content-type-specific options).
