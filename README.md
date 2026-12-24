# Spin the Web

Spin the Web is an open-source project for **systems orchestration through portals**, combining the declarative **WBOL** (Webbase Ontology Language) specification with the **Webspinner** runtime.

## Copilot Assisted Development

Spin the Web is a Copilot Assisted open-source project. GitHub Copilot
supports architectural reasoning, design, implementation, testing,
documentation, and maintenance. People retain architectural authority,
technical decisions, code acceptance, and project governance. See the
[AI-assisted development policy](./GOVERNANCE.md#copilot-assisted-development).

## Orchestration Principle

Autonomous applications, databases, APIs, and AI-built services remain independent. Portals orchestrate their interfaces, access policies, and workflows through WBOL connectors and reusable webbaselets without replacing or tightly coupling underlying backends. See [MISSION.md](./MISSION.md#orchestration-principle).

## Documentation

- [Mission](./MISSION.md)
- [Roadmap](./ROADMAP.md)
- [Governance](./GOVERNANCE.md)
- [Contributing](./CONTRIBUTING.md)
- [Code of Conduct](./CODE_OF_CONDUCT.md)

## Architecture and AI development

- [Shared AI instructions](./AGENTS.md)
- [Architectural principles](./architecture/principles.md)
- [Repository responsibilities and sources](./architecture/repository-map.md)
- [Cross-repository dependencies](./architecture/dependencies.md)
- [AI instruction integration](./architecture/assistant-integration.md)
- [Decision and proposal workflow](./decisions/README.md)

## Community

- [GitHub Issues](https://github.com/spintheweb/project/issues)

## Licensing

- **Runtime & tooling (`webspinner`, `assistant`, `migration`):** `AGPL-3.0-or-later`
- **Specifications, reusable modules & org config (`schemas`, `webbaselets`, `.github`):** `Apache-2.0`
- **Book & project documentation (`book`, `project`):** `CC BY-SA 4.0`
- **Private training corpus (`training`):** Proprietary (all rights reserved; not for redistribution)
