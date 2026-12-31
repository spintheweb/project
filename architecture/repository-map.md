# Repository responsibilities and sources

Use the source listed for the concern in question. This map is a navigation
aid, not a replacement specification. Cross-repository links point to the
canonical GitHub repositories.

| Repository | Responsibility | Start with / authoritative source |
| --- | --- | --- |
| [`project`](https://github.com/spintheweb/project) | Project mission, governance, contribution policy, roadmap, and this cross-project architecture index. | [Mission](../MISSION.md), [Governance](../GOVERNANCE.md), [Contributing](../CONTRIBUTING.md), [Roadmap](../ROADMAP.md) |
| [`schemas`](https://github.com/spintheweb/schemas) | Machine-readable Spin the Web contracts: WBOL XML Schema (`wbol.xsd`), WBPL/WBLL W3C EBNF grammars (`wbpl.ebnf`, `wbll.ebnf`), semantic catalogs (`wbll-catalog.json`, `wbpl-builtins.json`), and connector JSON Schema (`connectors.schema.json`). Defines syntactic and structural contracts, not runtime execution or RBV behavior. | [Schema README](https://github.com/spintheweb/schemas/blob/main/README.md), [`wbol.xsd`](https://github.com/spintheweb/schemas/blob/main/wbol.xsd), [`wbpl.ebnf`](https://github.com/spintheweb/schemas/blob/main/wbpl.ebnf), [`wbll.ebnf`](https://github.com/spintheweb/schemas/blob/main/wbll.ebnf), [`connectors.schema.json`](https://github.com/spintheweb/schemas/blob/main/connectors.schema.json) |
| [`webspinner`](https://github.com/spintheweb/webspinner) | Reference Node.js runtime, connector execution, portal rendering, security enforcement, and built-in Common/Studio webbaselets. | [README](https://github.com/spintheweb/webspinner/blob/main/README.md), [Architecture](https://github.com/spintheweb/webspinner/blob/main/wiki/Architecture.md), [Security](https://github.com/spintheweb/webspinner/blob/main/wiki/Security.md), [RBV](https://github.com/spintheweb/webspinner/blob/main/wiki/RBV.md), [Connectors](https://github.com/spintheweb/webspinner/blob/main/wiki/Connectors.md), [SECURITY.md](https://github.com/spintheweb/webspinner/blob/main/SECURITY.md) |
| [`webbaselets`](https://github.com/spintheweb/webbaselets) | Reusable, independently versioned domain modules and their logical connector requirements. | [README](https://github.com/spintheweb/webbaselets/blob/main/README.md) and each module's own WBOL metadata |
| [`assistant`](https://github.com/spintheweb/assistant) | Optional Studio assistant service; generates review-before-save proposals and does not have direct access to Webbase files, live database rows, or credentials. | [README](https://github.com/spintheweb/assistant/blob/master/README.md) |
| [`migration`](https://github.com/spintheweb/migration) | eSite-to-Spin-the-Web migration tooling, transformations, and migration-specific design. | [README](https://github.com/spintheweb/migration/blob/main/README.md), [design](https://github.com/spintheweb/migration/blob/main/docs/design.md) |
| [`book`](https://github.com/spintheweb/book) | Technical specification and educational treatment of WBOL, WBPL, WBLL, modular composition, runtime, and Studio. Use it for documented language syntax and semantics; check version-specific implemented behavior against Webspinner. Its XSD appendix is a secondary presentation of schema material. | [Book README](https://github.com/spintheweb/book/blob/main/README.md), [WBOL](https://github.com/spintheweb/book/blob/main/part2-framework/wbol.tex), [WBPL](https://github.com/spintheweb/book/blob/main/part2-framework/wbpl.tex), [WBLL](https://github.com/spintheweb/book/blob/main/part2-framework/wbll.tex), [WBLL token reference](https://github.com/spintheweb/book/blob/main/appendices/wbll-tokens.tex), [WBOL XSD appendix](https://github.com/spintheweb/book/blob/main/appendices/wbol-xml-schema.tex) |
| [`.github`](https://github.com/spintheweb/.github) | Organization profile and community-facing contribution entry point; its README directs contributors to the project repository's canonical governance documents. | [README](https://github.com/spintheweb/.github/blob/main/README.md), [Contributing](https://github.com/spintheweb/.github/blob/main/CONTRIBUTING.md) |
| [`training`](https://github.com/spintheweb/training) | Private assistant knowledge, datasets, and evaluation material. It is not a public architectural authority or a substitute for cited project sources. | Access only when locally available and authorized; follow its confidentiality requirements and do not reproduce its contents. |

## Source precedence

- **WBOL structure, machine-readable WBPL/WBLL grammars/catalogs, and connector JSON Schema:** `schemas` (per [ADR-0001](../decisions/ADR-0001-wbpl-wbll-connector-schemas.md)).
- **Documented WBOL, WBPL, and WBLL language syntax and semantics:**
  `book`; the Book's XSD appendix is a secondary reference, while `schemas`
  owns the published `wbol.xsd`.
- **Implemented runtime behavior, security, and connector execution:**
  `webspinner` documentation and code.
- **Reusable domain module requirements:** the module itself in `webbaselets`.
- **Migration behavior:** `migration` documentation and code.
- **Assistant behavior and data boundaries:** `assistant` documentation and
  code, together with the runtime integration documentation in `webspinner`.
- **Project purpose and governance:** `project` mission and governance.

If authoritative sources conflict, do not silently choose or synchronize
them. Identify the conflict, cite both sources, and raise it for human
resolution. The private training corpus is not an authority for public
repositories; knowledge cards should cite their primary source.
