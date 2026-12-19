# Governance – Spin the Web

Spin the Web is an independently initiated, volunteer-maintained open-source project governed transparently in public. Funding is currently unfunded; future institutional sponsorship may support ongoing maintenance without restricting open licensing.

## Decision-Making

- Major technical and specification changes are decided by core contributors through public issues and review.
- Governance, specifications, and release notes are documented openly.

## Design Principles

### Orchestration Principle

Spin the Web favors orchestration over replacement. Autonomous backends—REST/OData APIs, SQL and NoSQL databases, mail servers, read-only filesystems, Node launchers, and AI-built services—connect through standardized Webspinner connectors and are composed into portals via WBOL webbaselets. Both open-source and commercial backends are supported without changing their licensing or internal architecture.

### AI-Assisted Development

WBOL provides a machine-readable contract for tooling and agents. AI usage in the project follows four rules:

- **Human authority:** All AI-assisted changes require human review before merge or save; runtime RBV enforces access, never prompts.
- **License compatibility:** Generated code, schemas, and documentation must comply with the target repository's license.
- **Zero-live-data boundaries:** Assistants and `ai_agent` sessions operate on structure, schemas, and metadata—never unredacted live records or credentials.
- **Traceability:** Material AI assistance should be noted in pull requests.

## Roles

- **Core Contributors:** Maintainers with merge rights and release authority.
- **Community Contributors:** Participants contributing via issues, pull requests, discussions, documentation, or webbaselets.

## Stakeholder Summary

### Technical Leadership (CTO)

Webspinner is a declarative Node.js runtime executing version-controlled WBOL models. Each webbaselet packages structure, layouts, localization, and logical connector requirements while credentials stay isolated in host connector configuration.

- Centralized RBV enforcement across pages, WebSocket updates, actions, APIs, and `stw.agent.v1`.
- Schema-validated WBOL `1.1` modules (`Apache-2.0`) reusable across portals.
- Copyleft runtime (`AGPL-3.0-or-later`) preventing closed-source network forks.

### Executive Leadership (CEO)

Spin the Web decouples portal specification (WBOL) from backend vendors and runtime execution (Webspinner). Organizations unify customer, supplier, partner, and employee workflows inside one role-governed portal while keeping core systems replaceable.

## Amendments

This document may be updated by consensus of core contributors and community review.
