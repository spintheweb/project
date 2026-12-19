# Mission

Spin the Web provides open-source specifications and runtime software for **systems orchestration through portals**, replacing fragmented single-vendor UIs and siloed tools with a unified, declarative, role-governed web layer.

Objectives:

- Maintain **WBOL** (Webbase Ontology Language) under `Apache-2.0` as an XML specification for portal structure, role-based visibility (RBV), governance metadata, connector bindings, and presentation.
- Maintain **Webspinner** and **Spin the Web Studio** under `AGPL-3.0-or-later` so the runtime remains 100% open source and network-deployed modifications remain shareable.
- Provide reusable domain **webbaselets** under `Apache-2.0` that bind logical connector contracts to host portal credentials.
- Keep governance, architecture decisions, and documentation transparent under `CC BY-SA 4.0`.

## Orchestration Principle

Systems should stay autonomous and composable behind a portal. Existing and newly built backends—SQL and NoSQL databases, REST/OData APIs, mail servers, read-only filesystems, Node launchers, and AI-generated services—retain their own data and domain logic. WBOL coordinates them through uniform connectors, RBV authorization, and modular webbaselets rather than replacing or duplicating backend internals.

## Agent-Ready Architecture

Because WBOL is a formal, machine-readable model of a portal's structure, access rules, metadata, and connector contracts, both developer assistants and external AI agents can inspect portals safely. Through the read-only `ai_agent` role and the zero-live-data `stw.agent.v1` contract, agents read structure and governance metadata while authority remains strictly in the Webspinner runtime. Generated edits remain structured proposals reviewed and applied explicitly by developers.
