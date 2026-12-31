# ADR-0002: Replace Input Datalist With Table-Backed Lookup Dropdown in `e()`

- **Identifier:** ADR-0002
- **Status:** Proposed
- **Date:** 2026-12-31
- **Decision authority / approval reference:** Unresolved until approved
- **Affected repositories:** `webspinner`, `schemas`, `book`, `migration`, `project`
- **Related ADRs:** [ADR-0001](./ADR-0001-wbpl-wbll-connector-schemas.md)

## Context

### Verified facts

- In Webspinner ([`webspinner/stwComponents/stwWBLL.js`](https://github.com/spintheweb/webspinner/blob/main/stwComponents/stwWBLL.js)), `InputSymbol` (`e('format;name;value;arity_or_connector;options_or_query')`) currently accepts either inline arity-1 suggestions (`1;opt1;opt2;...`) or a single-column `connector;query` executed once at render time, and emits an HTML `<datalist>`.
- Across `webspinner/webbaselets/stwCommon.wbol`, `webspinner/webbaselets/stwStudio.wbol`, and the `webbaselets` repository, `e()`'s datalist syntax is currently used 4 times—all inline `1;...` free-text suggestion lists (`STW_ASSISTANT_MODEL`, `OIDC_LABEL`, `OIDC_SUBJECT_CLAIM`, and `Language`) and zero `connector;query` invocations.
- `book/appendices/wbll-tokens.tex` and `schemas/wbll-catalog.json` currently document `e()`'s fourth+ arguments as arity-1 datalist choices (`1;options...` or `connector;query`).
- WBLL resource-referencing symbols (`a()`, `b()`, `o()`) already resolve portal slugs/paths and UUIDs via `resolveElementDestination()` and chain `p('key;value')` and `q('qs')` query-parameter modifiers ([`webspinner/stwComponents/stwWBLL.js`](https://github.com/spintheweb/webspinner/blob/main/stwComponents/stwWBLL.js)).
- `TextAreaSymbol` (`m('format;name;value')`) already uses `args[0]` (`format`) to select STW-native widget flavors (`wysiwyg`, `sql`, `json`, `wbll`, etc.) beyond plain HTML defaults.
- `webspinner/webbaselets/stwCommon.wbol` currently includes a reusable modal picker (`c7l3gqALNq91WR27SuDuPp7`) that opens a portal-provided `type="table"` content over `stwWS` `PATCH`, maps selected row values via `data-stw-picker-map` and `data-stw-field`, and dispatches `stw-picker-select`.
- In `migration`, migrating real KeyVisions eSite portals (e.g., `WebCSAVI`, reported in `migration/output/migration-report.md`) requires converting 14 simple `eSitePopupListResponse` pickers into verbose inline `onclick` WebSocket trigger JS plus leaving 24 `picker-manual` callers and 7 `legacy-esite-js` result tables for manual review across three families:
  1. Display-update callbacks populating sibling elements (`5063`, `5097`, `5066` -> 6 callers).
  2. Cookie-setting callbacks supporting cascading pickers (`5013`, `5014`, `5056` -> 3 callers).
  3. Multi-select tag pickers (`type="tags"` + `kvTags.add`, `5070` -> 15 callers).

### Constraints

- Role-based visibility (RBV) and query execution must remain strictly server-side; the client must never transmit raw SQL or connector names.
- `webspinner/stwScripts/stwClient.js` must remain strictly generic (no portal- or migration-specific logic).
- Database values rendered or written during selection must remain XSS-safe by default (data, not executable JavaScript or arbitrary unescaped HTML).
- Existing inline `e('format;name;value;1;...')` suggestion lists in `stwCommon.wbol` and `stwStudio.wbol` must remain valid and preserve free-text entry.
- WBOL 1.1 (`schemas/wbol.xsd`) must not require breaking XML schema changes.

### Assumptions

- Lookup result sets remain portal-authored `<content type="table">` definitions carrying their own `<query>`, `<layout>`, and `<visibility>` rules.
- Top-layer HTML Popover (`popover="manual"`) with keyboard navigation provides non-clipping dropdown rendering inside standard pages, `<dialog>` modals, and inline-edited `<table>` rows.

### Unresolved questions

The core shape (`lookup` matching `d()`, `tags` initialized from SQL-delimited pairs, and `p()`/`q()` chaining on `e()`) is established in this draft; the following contract details remain to be finalized before approval:

1. **Delimited-pair syntax and initial `lookup` label resolution:**
   - What is the canonical delimiter format for SQL-provided `(key, label)` pairs in `tags` (e.g., item delimiter and key/label separator) and the submitted wire format (delimited keys only vs. pairs)?
   - On initial render of an existing record, how should `e('lookup;...')` obtain the display label for its current key value: accepting the same delimited `key<sep>label` pair from SQL, querying the referenced lookup table server-side on render, or supporting both?
2. **Row-data exposure and cell rendering:**
   - Should clicking a row read only columns explicitly rendered/declared by the table's `<layout>` (preventing accidental exposure of omitted SQL columns), or automatically expose all query columns except the bound key column?
   - Should dropdown table cells escape HTML by default (XSS-safe), or honor `<layout>` markup as standard `STWTable` rendering does while still writing `.textContent` to sibling display targets?
3. **Dynamic cascading parameters and `stwCommon` modal picker lifecycle:**
   - For cascading lookups (where a sibling input changes client-side before submit), should live `e()` lookup requests automatically forward current sibling form field values alongside static `p()`/`q()` params, or use explicit dynamic parameter bindings?
   - Should `stwCommon`'s modal picker (`c7l3gqALNq91WR27SuDuPp7`) be retained alongside `e('lookup;...')` or deprecated once implemented?

## Alternatives considered

1. **Keep `<datalist>` on `e()` and expand `stwCommon` modal picker + `migration` JS glue (do nothing in Webspinner runtime):**
   - *Pros:* No changes to `stwWBLL.js`, `stwClient.js`, `schemas`, or `book`.
   - *Cons:* Native `<datalist>` remains single-column and browser-inconsistent; every portal lookup requires inline WebSocket trigger JS, `data-stw-picker-map`, and `stw-picker-select` listeners for cookies/cascading; `type="tags"` requires either a separate ad-hoc JS widget or another `stwCommon` contract.
2. **Replace `<datalist>` on `e()` with an inline `connector;query` dropdown `<table>`:**
   - *Pros:* Single-symbol declarative lookup without separate table contents.
   - *Cons:* Requires a new server-side lookup dispatch/token mechanism; duplicates SQL across forms that share the same lookup (e.g., 15 callers for one participant lookup); mixes multi-line SQL with WBLL quote/semicolon escaping; loses `<content>`-level RBV and `<layout>` control.
3. **Replace `<datalist>` on `e()` with a table-content slug/UUID lookup rendering a clickable dropdown `<table>` (recommended):**
   - *Pros:* Reuses existing WBOL `<content type="table">` nodes, RBV, `<query>` CDATA, `<layout>`, `resolveElementDestination()`, `p()`/`q()` chaining, and `stwWS` `PATCH`; eliminates inline trigger JS; shares lookups cleanly across forms; keeps inline `1;...` suggestions working with a consistent dropdown UI; naturally extends via `e('<format>;...')` (e.g., `tags`) to multi-select tag inputs.
   - *Cons:* Breaks the unused `e('...;connector;query')` signature documented in `WBLL 1.0`; adds generic combobox/popover client logic to `stwClient.js`; requires settling the column-binding and `tags` serialization contracts.

## Decision

**Proposed decision (recommendation — not yet approved):** Adopt **Alternative 3** with two new `<format>` widget flavors (`lookup`, `tags`) and `p()`/`q()` chaining (`ep`, `epp`, `eq`):

1. **Drop HTML `<datalist>` rendering on `e()`** and replace it with a Webspinner-managed clickable dropdown `<table>` rendered in a top-layer popover anchored to the input.
2. **Replace `e('format;name;value;connector;query')` with a table-content reference and `p()`/`q()` chaining:**
   - `e('format;name;value;1;opt1;opt2;...')` remains valid and renders a 1-column client-filtered dropdown `<table>` (preserving free-text entry).
   - `e('format;name;value;<table-slug-or-uuid>')` resolves a `type="table"` content via `resolveElementDestination()` and supports chained `p('key;value')` and `q('qs')` modifiers (WBLL `ep`, `epp`, `eq` — identical to `a()`, `b()`, and `o()`).
3. **Define three input modes via `e('<format>;...')` (`args[0]`):**
   - **Default (`""`, `text`, other HTML5 types, or numeric/date masks):** Suggestion mode (replaces `<datalist>`). Typing filters/queries the dropdown `<table>`; clicking fills the input (and any matching named sibling targets), while arbitrary typed text remains valid.
   - **`lookup` (`e('lookup;name;value;<table-slug>')`):** Strict single-select lookup matching `d()`'s key/label model. The control binds to the key field (submitting the selected key via a backing hidden input while displaying the chosen label in the visible search input). The dropdown `<table>` hides the bound key column and shows all remaining columns; clicking a row (or pressing `Enter`) updates the key, display label, and any additional matching named sibling elements in the same form/row, then dispatches `input` and `change`. Unpicked edits clear the key or revert on blur rather than submitting a stale key. Downgrades to the display label in read-only mode.
   - **`tags` (`e('tags;name;value;<table-slug>')`):** Multi-select chip/tag lookup mirroring `s()`, initialized from SQL-delimited `(key, label)` pairs. Clicking a row (or pressing `Enter`/`Space`) toggles that item on/off in the chip list (`aria-selected="true"`), updates the serialized backing field, keeps the dropdown `<table>` open, and preserves the current search filter so multiple matching rows can be toggled in one pass. Live `stwWS` `PATCH` responses re-mark any returned rows already present in the selected chips; removing a chip via its `×` unmarks the corresponding row if open. Close via `Escape`, `Tab`, or outside click. When used with `1;...` or no table source, supports free-text tag entry. Downgrades to read-only chips in non-interactive mode.
4. **Live search over existing WebSocket `PATCH`:**
   - Typing in the `<input>` sends a debounced `stwWS` `PATCH` for the resolved table content UUID with `?txt=<inputValue>` merged with chained `p()`/`q()` parameters (and sibling form context per Unresolved Question 3).
   - RBV visibility, query parameterization, and connector execution remain strictly server-side through the existing content-serving pipeline.

## Rationale

- Referencing a `type="table"` content by slug/UUID and chaining `p()`/`q()` (`epp`, `eq`) aligns `e()` directly with WBLL's existing resource-composition symbols (`a`, `b`, `o`) instead of inventing a parallel query path.
- Aligning `lookup` with `d()` and `tags` with `s()` eliminates manual `h` + `e` pairs in new WBOL and makes reusing a single table across multiple inputs in the same form unambiguous (the primary key/label columns always bind to the `e()` control itself, while extra named columns populate sibling elements).
- Initializing `tags` from SQL-delimited pairs avoids extra initial lookup round-trips and matches existing SQL unpacking patterns (such as `dbo.fnUnpackAnagrafiche` in `WebCSAVI`).
- Reserving only `lookup` and `tags` in `e('<format>;...')` mirrors `m('<format>;...')` (`wysiwyg`, `sql`, `json`, etc.), has zero collision with HTML5 input types or date/number masks, and keeps `<format>` focused on input semantics rather than presentation layout.
- For `migration`, this collapses `eSitePopupList`, `eSitePopupListResponse` (including display and cascading-cookie callbacks), and `type="tags"` / `kvTags` into declarative WBLL with zero inline picker JS.

## Consequences

- **Benefits:**
  - Declarative, zero-JS lookup and autocomplete across all Webspinner portals.
  - Shared lookups remain single-source-of-truth `<content type="table">` definitions with independent RBV.
  - Eliminates browser inconsistencies of native `<datalist>` and removes modal/trigger JS boilerplate from migrated WBOL.
- **Costs and risks:**
  - Introduces combobox/popover interaction, keyboard accessibility (ARIA combobox/listbox or grid roles, focus management), debouncing, and stale-ID handling into `stwClient.js` and base stylesheets.
  - Replacing `connector;query` with a table slug in `e()` is a breaking grammar change relative to the documented (though unused in project webbaselets) `WBLL 1.0` `e()` connector-query form.
  - Shared table contents reused across multiple inputs in the same form require unambiguous primary-column binding (see Unresolved Question 1).
- **Follow-up work and unresolved questions:**
  - Resolve Unresolved Questions 1–3 before marking this ADR **Accepted**.
  - Decide whether `stwCommon`'s modal picker (`c7l3gqALNq91WR27SuDuPp7`) is retained or deprecated once `e('lookup;...')` is implemented.

## Compatibility implications

- **WBOL 1.1 (`schemas/wbol.xsd`):** No XML schema change required.
- **WBLL (`schemas/wbll.ebnf`, `schemas/wbll-catalog.json`, `book`):**
  - Existing `e('format;name;value;1;...')` calls remain syntactically and functionally backward-compatible (upgraded from `<datalist>` to dropdown `<table>` with free-text preserved).
  - Any external portal relying on `e('format;name;value;connector;query')` is broken by substituting `<table-slug-or-uuid>` and must move the query into a `<content type="table">` node (requiring a `WBLL` version bump per ADR-0001's independent versioning policy, e.g., `WBLL 1.1`).
- **`stwCommon` modal picker:** Unaffected unless explicitly retired in a follow-up step.
- **Migration outputs:** Migrated portals targeting this feature will require the Webspinner release implementing it.

## Implementation requirements

Execute only after explicit core-contributor approval of this ADR and resolution of Unresolved Questions 1–3:

1. **`schemas`:** Update `wbll.ebnf` and `wbll-catalog.json` (bumping WBLL spec version as approved) to reflect table-slug/UUID lookup targets, `p()`/`q()` chaining (`ep`, `epp`, `eq`) on `e()`, and the `lookup` and `tags` `<format>` flavors.
2. **`webspinner`:**
   - Extend `InputSymbol` in `stwComponents/stwWBLL.js` to resolve table-content slugs/UUIDs, implement `.p()` and `.q()`, handle `lookup` (key/label separation matching `d()`) and `tags` (SQL-delimited pair parsing and read-only chip downgrade), and emit semantic attributes instead of `<datalist>`.
   - Add generic dropdown-table popover, debounced `stwWS` `PATCH`, keyboard navigation, row-click target binding, stale-key protection, and `tags` chip interaction in `stwScripts/stwClient.js` and base stylesheets; rebuild client assets (`npm run build:client` / `npm run dev:tasks`).
   - Synchronize updated `schemas` artifacts and apply the approved disposition of `c7l3gqALNq91WR27SuDuPp7` in `webbaselets/stwCommon.wbol`.
3. **`book`:** Update `part2-framework/wbll.tex` and `appendices/wbll-tokens.tex` to document table-backed `e()` lookups, `p()`/`q()` chaining (`epp`/`eq`), `lookup`, and `tags`.
4. **`migration`:** Update `src/transform/wbll.js`, `src/transform/wbol.js`, `docs/design.md`, and `docs/esite-vs-stw-diff.md` to emit `e('lookup;...;<table-path>')` and `e('tags;...;<table-path>')` with `p()`/`q()`, removing generated modal-trigger JS.
5. **`project`:** Upon approval, update `project/decisions/README.md` index and ADR status.

## Validation requirements

- **`schemas`:** Updated `wbll.ebnf` and `wbll-catalog.json` validate cleanly against all existing webbaselets (`stwCommon.wbol`, `stwStudio.wbol`, sample portals) plus new table-lookup and `tags` fixtures.
- **`webspinner`:** `npm test` passes, including unit and integration tests covering:
  - Inline `1;...` free-text dropdown behavior (preserving `stwCommon`/`stwStudio` forms).
  - Table-slug/UUID lookup resolution, RBV enforcement on target table, debounced `stwWS` `PATCH` search, and `p()`/`q()` parameter forwarding.
  - Same lookup table bound to multiple distinct inputs in one form, sibling display-element updates, cascading lookups, stale-ID handling, keyboard navigation, and popover rendering inside `<dialog>` and inline-edited table rows.
  - `tags` multi-select toggle-in-place (`aria-selected` sync across live searches, chip removal, preserved filter text) and serialization.
- **`migration`:** `npm test` passes with unit tests for all three eSite picker families; generated WBOL parses via Webspinner's `WBOL`, compiles all layouts via `STWLayout`, and passes external XSD 1.0 validation.

## Related documentation

- [`project/decisions/ADR-0001-wbpl-wbll-connector-schemas.md`](./ADR-0001-wbpl-wbll-connector-schemas.md)
- [`webspinner/stwComponents/stwWBLL.js`](https://github.com/spintheweb/webspinner/blob/main/stwComponents/stwWBLL.js)
- [`webspinner/webbaselets/stwCommon.wbol`](https://github.com/spintheweb/webspinner/blob/main/webbaselets/stwCommon.wbol)
- [`schemas/wbll-catalog.json`](https://github.com/spintheweb/schemas/blob/main/wbll-catalog.json)
- [`book/appendices/wbll-tokens.tex`](https://github.com/spintheweb/book/blob/main/appendices/wbll-tokens.tex)
- [`migration/docs/design.md`](https://github.com/spintheweb/migration/blob/main/docs/design.md)
