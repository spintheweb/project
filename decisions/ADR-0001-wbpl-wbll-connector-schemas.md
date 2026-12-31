# ADR-0001: Publish WBPL, WBLL, and Connector Schemas in `schemas`

- **Identifier:** ADR-0001
- **Status:** Accepted
- **Date:** 2026-12-31
- **Decision authority / approval reference:** Approved by Giancarlo Trevisan (project maintainer / core contributor) on 2026-12-31
- **Affected repositories:** `schemas`, `webspinner`, `book`, `migration`, `assistant`, `project`
- **Related ADRs:** None

## Context

### Verified facts
- The [`schemas`](https://github.com/spintheweb/schemas) repository currently publishes only [`wbol.xsd`](https://github.com/spintheweb/schemas/blob/main/wbol.xsd) (WBOL 1.1, XSD 1.0-compatible, `Apache-2.0`) at `https://spintheweb.org/schemas/wbol.xsd` ([`schemas/README.md`](https://github.com/spintheweb/schemas/blob/main/README.md)).
- `wbol.xsd` validates WBOL XML structure (`<webbase>`, `<area>`, `<webbaselet>`, `<page>`, `<content>`, prefixed UUIDs, `key`/`keyref` integrity), while `<layout>` and `<query>` text bodies remain opaque strings to XSD ([`schemas/AGENTS.md`](https://github.com/spintheweb/schemas/blob/main/AGENTS.md)).
- WBPL (`@placeholder`, `@@field`, `[...]` / `{...}` optional clauses, `...` value lists, escaping) and WBLL (`l(...)`, `e(...)`, `b(...)`, `p(...)`, `t(...)`, `\a(...)`, `\s(...)`, `\n`, masks, etc.) are documented in prose in [`book`](https://github.com/spintheweb/book) (`part2-framework/wbpl.tex`, `part2-framework/wbll.tex`, `appendices/wbll-tokens.tex`) and implemented in `webspinner` (`stwComponents/stwWBPL.js`, `stwComponents/stwWBLL.js`).
- Webspinner connector configurations (`CONNECTORS`, default `.data/connectors.json`) are validated in runtime code (`stwComponents/stwConnectors.js` and `stwComponents/stwWBOLApi.js`), with no published machine-readable JSON Schema.
- Downstream consumers—`webspinner` (Studio and runtime), `migration`, `assistant` (and `training`), and external editors/validators—currently have no single machine-readable contract for WBPL syntax, WBLL syntax/symbol vocabulary, or `connectors.json` structure.

### Constraints
- `wbol.xsd` must remain XSD 1.0-compatible and must not be overloaded with brittle regexes attempting to parse WBPL or WBLL.
- All published artifacts in `schemas` must comply with the repository's `Apache-2.0` license.
- `schemas` must not encode unapproved runtime designs or silently diverge from `book` and `webspinner` ([`project/architecture/repository-map.md`](../architecture/repository-map.md)).

### Assumptions
- Publishing machine-readable grammars and schemas under `https://spintheweb.org/schemas/` will remain static-file hosting via GitHub Pages.
- W3C EBNF is preferred over ISO/IEC 14977 EBNF for concise character classes and alignment with XML/XSD conventions.

### Unresolved questions
None remaining before approval. The following choices have been settled for review:
1. **Versioning policy:** Independent versions per artifact family (`WBPL 1.0`, `WBLL 1.0`, `Connectors 1.0`), decoupled from `WBOL 1.1`.
2. **JSON Schema dialect:** JSON Schema Draft `2020-12` (`https://json-schema.org/draft/2020-12/schema`) for `connectors.schema.json` and any catalog meta-schemas.
3. **Webspinner sync scope:** `webspinner` mirrors the new `schemas` artifacts alongside `wbol.xsd` (via its schema sync task, e.g., `npm run dev:tasks`) so runtime tooling, Studio, and tests consume the synchronized copies.

## Alternatives considered

1. **Keep `schemas` XML-only (`wbol.xsd` only — do nothing):**
   - *Pros:* Zero additional cross-repository synchronization overhead.
   - *Cons:* WBPL, WBLL, and `connectors.json` lack machine-readable contracts; Studio, Migration, Assistant, and external tools must infer rules from Webspinner implementation code.
2. **Add formal EBNF grammars only (`wbpl.ebnf`, `wbll.ebnf`):**
   - *Pros:* Compact, language-neutral syntactic authority with low maintenance cost.
   - *Cons:* Captures syntax only; cannot express semantic vocabularies (which WBLL symbols and `\s(...)` keys apply per `<content type="...">`, built-in `@@stw*` placeholders) or validate `connectors.json`.
3. **Add formal EBNF grammars + semantic JSON catalogs + `connectors.schema.json` (two-phase adoption):**
   - *Pros:* Separates lexical/syntactic grammar (EBNF) from semantic vocabulary (JSON catalogs) and covers host connector configuration (`connectors.schema.json`). Directly consumable by linters, Studio editors, Migration, and Assistant grounding.
   - *Cons:* Requires disciplined synchronization with `webspinner` and `book` when WBLL symbols, settings, or connector fields evolve.

## Decision

**Accepted decision:** Adopt **Alternative 3** in two phases in the [`schemas`](https://github.com/spintheweb/schemas) repository under `Apache-2.0`, published under `https://spintheweb.org/schemas/`:

- **Phase 1 — Formal syntax grammars (W3C EBNF):**
  - `wbpl.ebnf` (`WBPL 1.0`, `https://spintheweb.org/schemas/wbpl.ebnf`): formal grammar for WBPL placeholders, value lists, optional `[...]` / `{...}` clauses, and escaping.
  - `wbll.ebnf` (`WBLL 1.0`, `https://spintheweb.org/schemas/wbll.ebnf`): formal grammar for WBLL tokens, quoted/escaped arguments, modifiers (`\a(...)`, `\s(...)`, `\n`, `\t`), masks, and layout structure.
- **Phase 2 — Semantic catalogs and connector schema (JSON / JSON Schema Draft 2020-12):**
  - `wbll-catalog.json` (`WBLL 1.0`, `https://spintheweb.org/schemas/wbll-catalog.json`): machine-readable registry of WBLL symbols, modifiers, and `\s(...)` setting keys, mapped to applicable `<content type="...">` values.
  - `wbpl-builtins.json` (`WBPL 1.0`, `https://spintheweb.org/schemas/wbpl-builtins.json`): machine-readable registry of reserved built-in `@@stw*` placeholders and their scope/semantics.
  - `connectors.schema.json` (`Connectors 1.0`, JSON Schema Draft `2020-12`, `https://spintheweb.org/schemas/connectors.schema.json`): JSON Schema for Webspinner `connectors.json` files (covering supported connection URI schemes/options, `language`, `description`, `password` / `passwordEnv` mutual exclusion, `etagField`, and OAuth `client_credentials` configuration, without embedding live secrets).
- **Versioning and Webspinner synchronization:**
  - Each specification family versions independently (`WBPL 1.0`, `WBLL 1.0`, `Connectors 1.0`) rather than tying minor/major bumps to `WBOL 1.1`.
  - `webspinner` synchronizes the new artifacts alongside `wbol.xsd` into its public schema directory (via `npm run dev:tasks`), keeping local runtime, Studio, and test validation aligned with `schemas`.

**Authority boundaries:**
- `schemas` owns the published machine-readable contracts (`wbol.xsd`, `wbpl.ebnf`, `wbll.ebnf`, `wbll-catalog.json`, `wbpl-builtins.json`, `connectors.schema.json`).
- `book` remains the authoritative prose and educational specification for WBOL, WBPL, and WBLL.
- `webspinner` remains the authoritative implementation for runtime execution, security, and RBV enforcement. Any discrepancy discovered between `book` and `webspinner` during authoring must be flagged for human resolution rather than silently reconciled.

## Rationale

- Separating syntax (`*.ebnf`) from semantic catalogs (`*.json`) keeps each artifact small, readable, and fit for purpose, avoiding the anti-pattern of encoding a non-XML DSL inside XSD regexes.
- Adding `connectors.schema.json` gives operators, Studio, and editors immediate validation and autocompletion for `connectors.json` files while keeping credentials out of WBOL.
- Delivering Phase 1 before Phase 2 allows early validation of the core WBPL/WBLL grammars against real webbaselets before locking down catalog structures.

## Consequences

- **Benefits:**
  - Single published machine-readable reference for WBOL, WBPL, WBLL, and connector configuration.
  - Enables automated linting/testing in `webspinner` and `migration`, richer editor support in Studio and IDEs, and grounded validation for `assistant`.
- **Costs and risks:**
  - Adds maintenance coupling: new WBLL symbols, `\s(...)` settings, built-in `@@stw*` placeholders, or connector fields in `webspinner` must be reflected in `schemas` and `book`.
  - Risk of schema/runtime drift if CI validation does not test `schemas` artifacts against real webbaselets and connector fixtures.
- **Follow-up work:**
  - Obtain explicit core-contributor approval and update `project/decisions/README.md` and `project/architecture/repository-map.md`.
  - Update `schemas/README.md` and `schemas/AGENTS.md` to document the new artifacts, independent version metadata, and validation steps.
  - Update `webspinner` schema synchronization (`tasks/dev.js` / public schema path) and test suite once approved.

## Compatibility implications

- **WBOL 1.1 / `wbol.xsd`:** No breaking changes; `wbol.xsd` is untouched.
- **Existing `.wbol` and `connectors.json` files:** Additive only. `wbpl.ebnf`, `wbll.ebnf`, and `connectors.schema.json` must validate all existing valid webbaselets (`stwCommon.wbol`, `stwStudio.wbol`, `.sample/webbase.wbol`, `.data/webbase.wbol`) and supported `connectors.json` configurations without false-positive rejections.
- **Migration / rollback:** Purely additive files in `schemas`; consumers adopt them incrementally.

## Implementation requirements

Execute only after explicit core-contributor approval of this ADR:

1. **`schemas` (Phase 1):** Author `wbpl.ebnf` and `wbll.ebnf` against `book` and `webspinner` (`stwWBPL.js`, `stwWBLL.js`); update `schemas/README.md` and `schemas/AGENTS.md`.
2. **`schemas` (Phase 2):** Author `wbll-catalog.json`, `wbpl-builtins.json`, and `connectors.schema.json`; document validation usage in `schemas/README.md`.
3. **`project`:** Update `project/architecture/repository-map.md` (and `project/decisions/README.md` index upon approval) to reflect the expanded scope of `schemas`.
4. **`webspinner`:** Synchronize `wbpl.ebnf`, `wbll.ebnf`, `wbll-catalog.json`, `wbpl-builtins.json`, and `connectors.schema.json` alongside `wbol.xsd` in the schema sync task (`npm run dev:tasks`), and add automated test coverage validating `stwCommon.wbol`, `stwStudio.wbol`, `.sample/webbase.wbol`, and connector fixtures against the synchronized schemas.
5. **`book`, `migration`, `assistant`:** Link to the published schema URLs and adopt validation/grounding incrementally in follow-up changes.

## Validation requirements

- **`schemas`:**
  - `wbol.xsd` continues to pass XSD 1.0 validation (`xmllint --noout --schema wbol.xsd <file.wbol>`).
  - `wbpl.ebnf` and `wbll.ebnf` are checked with a grammar parser/validator against all WBPL/WBLL expressions extracted from `webspinner/webbaselets/stwCommon.wbol`, `webspinner/webbaselets/stwStudio.wbol`, `webspinner/.sample/webbase.wbol`, and `webspinner/.data/webbase.wbol`.
  - `connectors.schema.json` passes meta-schema validation and validates positive and negative connector fixtures matching `webspinner`'s `validateConnector` rules.
  - `wbll-catalog.json` and `wbpl-builtins.json` are valid JSON and cross-checked against `stwWBLL.js`, `stwWBPL.js`, and `book/appendices/wbll-tokens.tex`.
- **`webspinner`:** `npm test` passes with the new schema-conformance tests enabled.

## Related documentation

- [`schemas/README.md`](https://github.com/spintheweb/schemas/blob/main/README.md) and [`schemas/wbol.xsd`](https://github.com/spintheweb/schemas/blob/main/wbol.xsd)
- [`project/architecture/repository-map.md`](../architecture/repository-map.md)
- [`project/decisions/README.md`](./README.md)
- [`book/part2-framework/wbpl.tex`](https://github.com/spintheweb/book/blob/main/part2-framework/wbpl.tex)
- [`book/part2-framework/wbll.tex`](https://github.com/spintheweb/book/blob/main/part2-framework/wbll.tex)
- [`book/appendices/wbll-tokens.tex`](https://github.com/spintheweb/book/blob/main/appendices/wbll-tokens.tex)
- [`webspinner/wiki/Connectors.md`](https://github.com/spintheweb/webspinner/blob/main/wiki/Connectors.md)
