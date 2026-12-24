![Contributors Wanted](https://img.shields.io/badge/contributors-wanted-brightgreen)

# Contributing to Spin the Web

Contributions are welcome across specification design, runtime engineering, connectors, webbaselets, security, UI/UX, documentation, and education.

## Principles

- Technical clarity, transparency, and respectful review.
- No undisclosed conflicts of interest.
- Strict adherence to repository licenses (`AGPL-3.0-or-later` for runtime/tooling, `Apache-2.0` for schemas/webbaselets, `CC BY-SA 4.0` for book/project docs).
- Zero secrets or live customer data in issues, pull requests, or training material.

## Contribution Areas

- **WBOL Schema (`schemas`):** Refine `WBOL 1.1` (`wbol.xsd`), validation rules, referential integrity constraints, and specification docs.
- **Webspinner Runtime (`webspinner`):** Node.js engine, connector adapters, pooling, RBV enforcement, WebSocket rendering, HTTP security, `stw.agent.v1`, and unit tests.
- **Spin the Web Studio (`webspinner/webbaselets/stwStudio.wbol`):** Browser-based editor for managing Webbase trees, layouts, queries, connectors, metadata, and AI proposals.
- **Webbaselets (`webbaselets`):** Reusable, localized domain modules declaring logical connector requirements (`requires.connector`) and declarative WBOL/WBLL views.
- **Connectors & Migration (`webspinner`, `migration`):** Hardening existing adapters (SQL, MongoDB, REST/OData, IMAP/SMTP, `fs`, `node`), adding protocol adapters, and maintaining eSite migration fidelity.
- **UI/UX & Accessibility:** Native Webspinner components, theme CSS variables, keyboard navigation, and responsive layouts without unnecessary custom JS/CSS overrides.
- **Documentation & Education (`book`, `project`, `webspinner/wiki`):** Technical references, worked orchestration examples, architecture diagrams, and tutorials.

## Process

Open an issue or pull request in the relevant repository. Include tests for runtime or schema changes, and note material AI assistance in the PR description.

## AI-assisted contributions

AI tools are welcome but optional. Contributors remain responsible for their
submissions: review and verify generated code and documentation, and run the
repository's normal validation. AI-generated tests do not replace those
checks. Architectural approval and security-review requirements are described
in the [Governance](./GOVERNANCE.md#copilot-assisted-development).

## Code of Conduct

All contributors must follow [CODE_OF_CONDUCT.md](./CODE_OF_CONDUCT.md).
