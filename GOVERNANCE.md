# Governance – Spin the Web

Spin the Web is an independently initiated, volunteer-maintained open-source project governed transparently in public. Funding is currently unfunded; future institutional sponsorship may support ongoing maintenance without restricting open licensing.

## Decision-Making

- Major technical and specification changes are decided by core contributors through public issues and review.
- Governance, specifications, and release notes are documented openly.

## Design Principles

### Orchestration Principle

Spin the Web favors orchestration over replacement. Autonomous backends—REST/OData APIs, SQL and NoSQL databases, mail servers, read-only filesystems, Node launchers, and AI-built services—connect through standardized Webspinner connectors and are composed into portals via WBOL webbaselets. Both open-source and commercial backends are supported without changing their licensing or internal architecture.

### Copilot Assisted Development

Spin the Web is a Copilot Assisted open-source project.

> GitHub Copilot supports architectural reasoning, software design,
> implementation, testing, documentation, and project maintenance.
> Architectural authority, technical decisions, code acceptance, and project
> governance remain under human responsibility and control.

GitHub Copilot is the project's primary AI development assistant. It may
support requirements analysis, alternative evaluation, implementation and
refactoring, validation, documentation, cross-repository coordination, and
maintenance. Copilot is an assistant, not an independent project authority
or a single AI model.

Other development tools and models—including Gemini, Claude, and local
models—may also be used. This does not make the project dependent on an AI
provider. Gemini and Ollama are also supported by Spin the Web's optional
Studio Assistant integration; that product capability is separate from the
project's development workflow.

AI assistance is welcome but optional for contributors. Contributors remain
responsible for their submissions. Human review, project governance, and
repository-specific validation remain in force:

- **Human authority:** All AI-assisted changes require human review before merge or save; runtime RBV enforces access, never prompts.
- **Verified output:** Review AI-generated code and documentation for correctness. AI-generated tests do not replace the target repository's validation.
- **Architectural decisions:** AI recommendations are proposals, not approvals. Architectural changes require explicit core-contributor approval through project decision-making; record accepted decisions in the central [ADR process](https://github.com/spintheweb/project/blob/main/decisions/README.md) before implementation.
- **Security review:** Security-sensitive changes require additional maintainer review. Follow the relevant repository's security policy for vulnerability reports.
- **License compatibility:** Generated code, schemas, and documentation must comply with the target repository's license.
- **Zero-live-data boundaries:** Assistants and `ai_agent` sessions operate on structure, schemas, and metadata—never unredacted live records or credentials.
- **Traceability:** Material AI assistance should be noted in pull requests. The contributor remains accountable for the submitted change.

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
