# Spin the Web: shared agent instructions

Spin the Web is an open-source project for systems orchestration through
portals. WBOL describes portal structure, visibility, metadata, connector
bindings, and presentation; Webspinner interprets WBOL and enforces runtime
behavior. Portals compose autonomous backends rather than replacing them.
See [MISSION.md](./MISSION.md) and the [architecture sources](./architecture/).

## Writing style

- Use US English.
- Write in a clean, minimalist, technically precise style. Prioritize clarity,
  conciseness, information density, and logical structure. Maintain a neutral,
  professional tone. Eliminate redundancy, ambiguity, conversational filler,
  and decorative language. Be comprehensive where necessary, but never verbose.

## WBOL development

- When creating, editing, or building `.wbol` files, do not modify Webspinner
  runtime logic, client scripts, or stylesheets (`stwSpinner.js`,
  `stwComponents/`, `stwContents/`, `stwElements/`, `stwScripts/`,
  `stwStyles/`). Rely on existing documented Webspinner runtime capabilities.
- Keep `stwClient.js` strictly generic; never add webbase- or
  webbaselet-specific code to it.
- If a `.wbol` change (including built-in `stwCommon.wbol` or `stwStudio.wbol`)
  requires a missing runtime or API capability, stop and report the gap instead
  of modifying Webspinner code unprompted. When API adaptation is approved,
  prefer extending existing endpoints cleanly rather than adding new routes.

## Rules for architectural work

- Treat existing specifications and repository documentation as authoritative
  for their scope. Do not copy their technical details here; use the
  [repository map](./architecture/repository-map.md) to find them.
- Distinguish documented facts, project constraints, accepted ADRs, proposals,
  assumptions, and unresolved questions. A proposal is not an approved
  decision. No existing ADR files were found in the initial repository scan;
  verify before recording any historical decision.
- Do not modify application code, schemas, or runtime behavior as part of a
  documentation-only architecture task.
- Keep each repository within its documented responsibility. Make
  cross-repository changes only when required, identify all affected
  repositories, and coordinate their changes and validation.
- Use the runtime as the security and authorization boundary. Do not expose
  credentials or live customer data to assistants; preserve documented
  role-based visibility and connector credential boundaries.
- Check compatibility against the affected repository's current authoritative
  documentation and explicitly record compatibility implications. Do not
  invent compatibility guarantees or preserve obsolete behavior without
  evidence.
- Update the authoritative documentation when approved behavior changes; link
  to it rather than duplicating specifications. Follow each repository's
  contribution, license, and validation guidance.
- Obtain explicit architectural approval from a core contributor, under
  [project governance](./GOVERNANCE.md#decision-making), before marking an ADR
  **Accepted** or implementing a proposed architectural change.
- Do not commit or push unless the requester separately gives explicit
  approval for that action. Approval of an ADR or implementation does not
  itself authorize publishing changes.

## Reasoning workflow

1. Understand the requirement.
2. Examine the existing architecture and authoritative sources.
3. Identify affected repositories.
4. Explore alternatives.
5. Explain trade-offs and risks.
6. Recommend an approach, clearly labeled as a recommendation.
7. Obtain explicit architectural approval.
8. Record the approved decision in an ADR.
9. Implement only the approved changes.
10. Validate and document the results.

See [decision and proposal workflow](./decisions/README.md),
[proposal conventions](./proposals/README.md), and
[assistant integration guidance](./architecture/assistant-integration.md).
The project's
[Copilot Assisted Development policy](./GOVERNANCE.md#copilot-assisted-development)
defines human accountability and AI-provider neutrality.
