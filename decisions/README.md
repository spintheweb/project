# Architectural decisions

This directory records decisions only after verification and human approval.
No existing ADR files were found in the repositories inspected for this
setup; the index below is intentionally empty. Existing Mission, Governance,
schema, runtime, and book documents remain authoritative for their subject
matter; they are not retroactively described as ADRs.

## When an ADR is required

Create and obtain approval for a central ADR before implementing changes that:

- Modify the WBOL XML vocabulary, namespace, or `wbol.xsd` validation rules.
- Introduce or change cross-repository contracts (for example, `webspinner` ↔ `assistant`, `webbaselets` connector contracts, or `stw.agent.v1`).
- Alter security, authentication, RBV enforcement, or zero-live-data privacy boundaries.
- Add or change built-in roles, reserved connectors, or breaking runtime/HTTP/WebSocket API behavior.

Routine bug fixes, internal refactors, documentation clarifications, and non-breaking single-repository changes that stay within existing contracts do not require a central ADR.

## ADR statuses

- **Proposed** — draft under discussion; not authorization to implement.
- **Accepted** — explicitly approved by a human with architectural authority.
- **Rejected** — considered and not approved; retain the rationale.
- **Superseded** — replaced by a later ADR; link to its identifier.

Only explicit approval by a core contributor, under
[project governance](../GOVERNANCE.md#decision-making), changes a draft from
**Proposed** to **Accepted**. A suggested approach, positive feedback, merge
of unrelated documentation, or implementation request alone is not evidence
of approval. If authority or approval scope is unclear, leave the ADR
Proposed and record the question.

## Decision workflow

1. Capture the problem and constraints; cite authoritative sources and mark
   assumptions and open questions.
2. Explore alternatives, including doing nothing; compare trade-offs, risks,
   repository impact, and compatibility.
3. Keep the discussion in a proposal while requirements or alternatives are
   unsettled. See [proposal conventions](../proposals/README.md).
4. At the end of an AI-assisted architectural discussion, provide an ADR
   draft using [the template](./ADR-0001-template.md), status **Proposed**.
   Include all required sections, cite sources, identify affected
   repositories, and leave unresolved questions explicit. Mark
   recommendations as recommendations, not decisions.
5. A core contributor with architectural authority reviews the draft and
   explicitly approves, rejects, or requests changes. Only then update the
   ADR status and index. Preserve the approval reference (for example, public
   issue, discussion, or review) in the ADR.
6. Plan and implement only the accepted scope. Track cross-repository work
   with linked issues/PRs in the respective repositories; this ADR does not
   itself change those repositories.
7. Validate using each affected repository's documented checks and add
   implementation/validation references to the ADR. Record material
   deviations as follow-up decisions or unresolved questions.

## Index

| ID | Title | Status | Affected repositories | Record |
| --- | --- | --- | --- | --- |
| ADR-0001 | Publish WBPL, WBLL, and Connector Schemas in `schemas` | Accepted | `schemas`, `webspinner`, `book`, `migration`, `assistant`, `project` | [ADR-0001-wbpl-wbll-connector-schemas.md](./ADR-0001-wbpl-wbll-connector-schemas.md) |

The first actual ADR should use `ADR-0001-<short-title>.md`; the template
itself is not a decision record.
