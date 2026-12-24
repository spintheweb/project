# Cross-repository dependencies

This is a map of documented integration and consumption relationships, not a
package lockfile or a declaration that all repositories must be checked out
together. Verify the affected repository's current manifests and docs before
changing an integration.

| From | To | Documented relationship |
| --- | --- | --- |
| `webspinner` | `schemas` | WBOL is the runtime's declarative model; Webspinner development documentation says the schema is synchronized into its public schema path. |
| `webspinner` | `webspinner/webbaselets` | Common and Studio are project-managed built-in modules maintained inside the Webspinner repository, not in the external domain-module repository. |
| `webspinner` | `assistant` | Optional, separate loopback service integrated through the reserved assistant connector and shared token; it is not required for ordinary runtime use. |
| `webspinner` | `webbaselets` | The runtime loads WBOL webbaselets; reusable modules declare logical connector requirements and the host supplies connector configuration. |
| `migration` | `schemas`, `webspinner` | Migration emits WBOL targeting `schemas/wbol.xsd` (external XSD validation) and validates outputs in code by importing Webspinner's WBOL parser and WBLL compiler. Confirm the current design and implementation before relying on specifics. |
| `book` | `schemas`, `webspinner` | The book documents WBOL/WBPL/WBLL specifications and runtime architecture; it is documentation, not a runtime dependency. |
| `assistant` | `training` | The assistant can consume an explicitly configured verified knowledge bundle; local development may read the sibling training knowledge directory. The training repository is private. |
| `training` | `assistant` | The knowledge bundle command requires the Assistant repository as a sibling checkout. |
| `training` | `schemas`, `webspinner` | WBOL examples target `schemas/wbol.xsd` (external/manual XSD validation); the current evaluation harness checks extracted WBLL layouts using Webspinner's WBLL parser and expects Webspinner as a sibling checkout. |
| `project`, `.github` | Other repositories | Governance and contributor guidance link to implementation and specification repositories; these links do not create an automatic checkout or instruction inheritance. |

## Dependency and compatibility practice

- Keep credentials in host/runtime connector configuration, not reusable
  module definitions. See the [webbaselets connector contract](https://github.com/spintheweb/webbaselets/blob/main/README.md).
- Keep module-specific behavior and assets with the module where its
  repository conventions require it; do not infer runtime coupling from a
  documentation link.
- For a cross-repository change, list the producer/consumer repositories,
  sequencing constraints, schema and runtime compatibility, and the
  validation each owner must perform.
- A relationship in this table is documented context, not approval to change
  either repository. See the [decision workflow](../decisions/README.md).

Sources: [Webspinner README](https://github.com/spintheweb/webspinner/blob/main/README.md),
[migration design](https://github.com/spintheweb/migration/blob/main/docs/design.md),
[assistant README](https://github.com/spintheweb/assistant/blob/master/README.md),
and [training README](https://github.com/spintheweb/training/blob/main/README.md)
(private).
