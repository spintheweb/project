# Architectural principles

This page indexes project-level constraints and their authoritative sources;
it does not restate the underlying technical specifications. These are
documented principles, not newly invented or retroactively recorded ADRs.

1. **Orchestrate, do not replace.** Keep backend systems and their domain
   logic autonomous; compose them through portal interfaces and connectors.
   [Mission](../MISSION.md#orchestration-principle)
2. **Separate model and runtime.** WBOL declares the portal; Webspinner loads
   and executes it. Use the [WBOL schema](https://github.com/spintheweb/schemas/blob/main/README.md)
   for schema scope and the [Webspinner architecture](https://github.com/spintheweb/webspinner/blob/main/wiki/Architecture.md)
   and [security documentation](https://github.com/spintheweb/webspinner/blob/main/wiki/Security.md)
   for runtime behavior.
3. **Keep integration replaceable.** Bind portal content to backends through
   connectors, not embedded credentials or assumptions about a backend's
   implementation. Webbaselet connector contracts and credential placement
   are described in the [webbaselets README](https://github.com/spintheweb/webbaselets/blob/main/README.md).
4. **Enforce access in the runtime.** Role-based visibility and other
   authorization checks belong at the Webspinner trust boundary; prompt
   instructions are not authorization. Follow the
   [runtime security rules](https://github.com/spintheweb/webspinner/blob/main/wiki/Security.md)
   and [governance policy](../GOVERNANCE.md#copilot-assisted-development).
5. **Protect private data and credentials.** AI-assisted work uses structure,
   schemas, and metadata—not unredacted live records or secrets. Human review
   is required for AI-generated changes. See
   [governance](../GOVERNANCE.md#copilot-assisted-development) and the
   [assistant's data boundary](https://github.com/spintheweb/assistant/blob/master/README.md).
6. **Keep specifications authoritative and singular.** Do not copy schema,
   language, or runtime details into this governance layer. Link to the
   responsible source in the [repository map](./repository-map.md).
7. **Make change status explicit.** Separate verified facts and constraints
   from proposals, assumptions, unresolved questions, and human-approved
   ADRs. Use the [decision workflow](../decisions/README.md).
8. **Validate compatibility where behavior is defined.** Run the checks and
   follow compatibility expectations documented by each affected repository;
   state any unverified compatibility assumption openly.

The project's [Mission](../MISSION.md), [Governance](../GOVERNANCE.md), and
[Contributing guide](../CONTRIBUTING.md) remain authoritative for project-wide
purpose, governance, and contribution policy.
