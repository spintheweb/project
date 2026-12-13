
# Governance – Spin the Web

Spin the Web is an independently initiated open-source project managed transparently. At present, the project is unfunded and maintained through voluntary contributions from its maintainers and community. A long-term objective is to establish sponsorship or institutional funding to support ongoing development and maintenance.

## Mission
To promote digital transformation, open standards, and social impact through open collaboration and transparent funding.

- Major decisions are made by community consensus and core contributors

## Design Principles

### Integration Principle

Spin the Web promotes a composition-first architecture: applications expose REST backends and are presented in portals via WBOL-defined webbaselets, enabling a consistent and accessible user experience across systems. This principle is inclusive of both open and paid software. Participation does not require relinquishing licensing models; REST interactions can be monitored and reported using transparent, privacy-respecting telemetry to support usage insights, accountability, and potential sponsorship.

### AI-Assisted Development

WBOL is a formal, machine-readable description of portals. The project supports AI-assisted development under explicit review, licensing, and privacy rules. Tools and agents may use WBOL and standardized REST backends to scaffold webbaselets, validate configurations, propose UX variants, generate tests and documentation, and assist with refactoring. Both open and paid software are supported; REST interactions can be monitored via transparent, privacy-respecting telemetry.

- Human-in-the-loop: all AI-assisted changes must be reviewed by a human maintainer.
- Licensing: AI-generated code and assets must be compatible with project licenses.
- Privacy: do not share sensitive data with external tools; follow our telemetry policy.
- Traceability: PRs using AI should note it in the description when material.

## Roles
- **Core Contributors:** Trusted members with merge rights and decision authority
- **Community Contributors:** Anyone participating via issues, PRs, or discussions

- Regular public updates on project status

- All governance and decisions are open and documented

## Audience Overviews

This section summarizes how Spin the Web's modular architecture and governance model apply to technical and organizational stakeholders.

### For the CTO

Webspinner acts as a declarative runtime for portal front-ends. Each webbaselet packages its own interface, dependencies, and configuration. Conventions and policies are documented in the Book, while the Node.js Webspinner runtime instantiates modules on demand and enforces role- and context-based access rules.

Technical capabilities:
- Version-controlled delivery of UI components
- Fine-grained access controls and feature flags tied to user roles
- Reuse of versioned, schema-validated WBOL modules

### For the CEO

Spin the Web separates portal specification (WBOL and the Book) from runtime execution (Webspinner). Organizations can share approved webbaselets across departments to reuse UI and integration work while keeping layout and access policies consistent across customer- and staff-facing interfaces.

Organizational effects:
- Aligns digital initiatives with centralized governance
- Reduces duplicated development through module reuse
- Supports declarative, policy-driven deployment
- Enables shared maintenance funded through optional sponsorship

## Amendments
This document may be updated by consensus of core contributors and the community.