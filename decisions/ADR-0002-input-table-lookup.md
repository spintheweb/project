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

None. All contract questions are resolved in this draft; explicit core-contributor approval is required before changing status to **Accepted**.

## Alternatives considered

1. **Keep `<datalist>` on `e()` and expand `stwCommon` modal picker + `migration` JS glue (do nothing in Webspinner runtime):**
   - *Pros:* No changes to `stwWBLL.js`, `stwClient.js`, `schemas`, or `book`.
   - *Cons:* Native `<datalist>` remains single-column and browser-inconsistent; every portal lookup requires inline WebSocket trigger JS, `data-stw-picker-map`, and `stw-picker-select` listeners for cookies/cascading; `type="tags"` requires either a separate ad-hoc JS widget or another `stwCommon` contract.
2. **Replace `<datalist>` on `e()` with an inline `connector;query` dropdown `<table>`:**
   - *Pros:* Single-symbol declarative lookup without separate table contents.
   - *Cons:* Requires a new server-side lookup dispatch/token mechanism; duplicates SQL across forms that share the same lookup (e.g., 15 callers for one participant lookup); mixes multi-line SQL with WBLL quote/semicolon escaping; loses `<content>`-level RBV and `<layout>` control.
3. **Replace `<datalist>` on `e()` with a table-content slug/UUID lookup rendering a clickable dropdown `<table>` (recommended):**
   - *Pros:* Reuses existing WBOL `<content type="table">` nodes, RBV, `<query>` CDATA, `<layout>`, `\A('data-...')`, `resolveElementDestination()`, `p()`/`q()` chaining, and `stwWS` `PATCH`; eliminates inline trigger JS and removes the `stwCommon` modal picker; shares lookups cleanly across forms; keeps inline `1;...` suggestions working with a consistent dropdown UI; composes orthogonally with `\a('multiple')` for multi-select chip inputs.
   - *Cons:* Breaks the unused `e('...;connector;query')` signature documented in `WBLL 1.0`; adds generic combobox/popover client logic to `stwClient.js`; removes `c7l3gqALNq91WR27SuDuPp7` from `stwCommon.wbol`.

## Decision

**Proposed decision (recommendation — pending final approval):** Adopt **Alternative 3** with one new `<format>` flavor (`select`), orthogonal `\a('multiple')` cardinality, explicit `\A('data-...')` row exposure, declared `p()` return-field mappings, and live `stwWS` `PATCH` reloading with sibling form context:

1. **Drop HTML `<datalist>` rendering on `e()`** and replace it with a Webspinner-managed clickable dropdown `<table>` rendered in a top-layer `popover="manual"` anchored directly below the input.
2. **Replace `e('format;name;value;connector;query')` with a table-content reference and `p()`/`q()` chaining:**
   - `e('format;name;value;1;opt1;opt2;...')` remains valid and renders a 1-column client-filtered dropdown `<table>` (preserving free-text entry).
   - `e('format;name;value;<table-slug-or-uuid>')` resolves a `type="table"` content via `resolveElementDestination()` and chains `p()` and `q()` modifiers (WBLL `ep`, `epp`, `eq`).
3. **Row-data exposure and declared `p()` return-field mapping:**
   - Lookup `<content type="table">` nodes explicitly expose selectable values on `<tr>` using standard WBLL `\A('data-itemCode="@@itemCode" data-itemDescription="@@itemDescription"')`. Omitted SQL columns are never exposed in the DOM, and standard `STWTable` cell formatting (`f('$#,##0.00')`, icons, `n()`, etc.) remains untouched inside the dropdown.
   - Clicking inside the dropdown locates `event.target.closest("tr")`, reads mapped `data-*` attributes case-insensitively (`tr.getAttribute("data-" + attr.toLowerCase())`, ignoring internal `data-stw-*`), writes `.value` (and dispatches `input` and `change`) for form controls or `.textContent` for display elements (XSS-safe), and closes/removes the popover (in single-value mode).
   - `p('localField;trDataAttr')` declares each return-field mapping (`localField ← tr[data-<trDataAttr>]`). Mappings are emitted on the input (e.g., `data-stw-map`) rather than sent as `PATCH` query parameters so they never collide with live sibling form field values.
   - **Single-value default:** If no `p()` is declared on a single-value table-backed `e()`, Webspinner enforces/defaults `p('<name>;<name>')` (maps only `tr[data-<name>]` → the input itself; undeclared attributes are never distributed).
   - **Multi-value (`\a('multiple')`) rule:** No default `p()` behavior applies; at least one `p()` must be declared. If none is declared, clicking a row does nothing.
4. **Define orthogonal selection mode (`args[0]`) and cardinality (`\a('multiple')`):**
   - **Default (`""`, `text`, other HTML5 types, or numeric/date masks):** Free-text suggestion mode (replaces `<datalist>`). Typing filters/queries the dropdown `<table>`; clicking distributes declared `p()` mappings, while arbitrary typed text remains valid. With `\a('multiple')`, supports multi-value free-text chip/tag entry (optionally assisted by `1;...` or table suggestions).
   - **`select` (`e('select;name;value;<table-slug>')`):** Strict selection mode (emits `<input type="text">` with semantic attributes, never `<input type="select">`). Supports both visible-code + sibling-description forms (`e('select;itm;@@itemCode;/selections/items')p('itm;itemCode')p('desc;itemDescription')e(';desc;@@itemDescription')\a('readonly')`) and hidden-ID + visible-label forms (`h('id;@@id')e('select;name;@@name;/selections/customers')p('id;id')p('name;name')`) directly from normal SQL columns without hidden-input generation or SQL pair packing. Unpicked edits clear mapped sibling targets or revert on blur to prevent submitting stale values. Downgrades to the field's display value in read-only mode.
   - **`select` + `\a('multiple')` (`e('select;name;value;<table-slug>')\a('multiple')`):** Multi-select chip/tag lookup matching `s()`'s comma-separated wire format (initial `raw.split(",")`, submitted `.join(",")`, read-only downgrade to comma-separated chips/values) and reusing `u()`'s `\a('multiple')` convention. Requires at least one `p()` (no default; if omitted, row clicks are a no-op). Each declared `p('localField;trDataAttr')` target maintains a parallel comma-separated list (supporting both single-target CSV like `e('select;items;@@items;/selections/items')p('items;itemCode')\a('multiple')` and paired hidden-key + visible-label CSV like `h('ids;@@ids')e('select;names;@@names;/selections/people')p('ids;id')p('names;name')\a('multiple')`, toggling or removing index `i` across all mapped targets in lockstep). Clicking a row (or pressing `Enter`/`Space`) toggles that item on/off in the chip list (`aria-selected="true"`), updates all mapped CSV fields, keeps the popover open, and preserves `txt` so multiple matching rows can be toggled in one pass. Live `stwWS` `PATCH` responses re-mark any returned rows already present in the selected chips; removing a chip via its `×` unmarks the corresponding row if open. Close via `Escape`, `Tab`, or outside click.
5. **Live search and cascading parameters over existing WebSocket `PATCH`:**
   - Interacting or typing in the `<input>` sends a debounced `stwWS` `PATCH` for the resolved table content UUID, merging current sibling form field values (matching `stwfilter`) + static `q(...)` parameters + `txt=<inputValue>`.
   - RBV visibility, query parameterization, and connector execution remain strictly server-side through the existing content-serving pipeline.
6. **Remove `stwCommon` modal picker:** Remove `c7l3gqALNq91WR27SuDuPp7` from `webspinner/webbaselets/stwCommon.wbol` once `e('select;...')` is implemented and migrated callers are updated.

## Rationale

- Modeling `e()p()q()` directly after `o()p()q()` and `stwfilter` (live `PATCH` reload with sibling form field context + `q()` + `txt`) eliminates parallel query mechanisms and handles cascading lookups declaratively with zero cookie or event-listener JS.
- Using standard WBLL `\A('data-...')` on `<tr>` plus declared `p('localField;trDataAttr')` mappings keeps `<layout>` as the strict data-exposure boundary, separates raw data from formatted table display (`f('$#,##0.00')`), avoids hidden-input magic for single-select forms, and makes reusing one lookup table across multiple inputs in the same form unambiguous.
- Enforcing `p('<name>;<name>')` when omitted on single-value inputs prevents unintended writes to sibling fields, while requiring explicit `p()` on `\a('multiple')` prevents accidental no-schema toggles.
- Reserving only `select` in `e('<format>;...')` and reusing standard HTML `\a('multiple')` (matching `u()\a('multiple')` and `s()`) yields an orthogonal 2×2 matrix with zero collision against HTML5 input types or date/number masks.
- Removing `c7l3gqALNq91WR27SuDuPp7` avoids maintaining two overlapping picker mechanisms in `webspinner` and `migration`.

## Consequences

- **Benefits:**
  - Declarative, zero-JS lookup, sibling auto-fill, cascading search, and multi-select chips across all Webspinner portals.
  - Shared lookups remain single-source-of-truth `<content type="table">` definitions with independent RBV and explicit `\A('data-...')` row projection.
  - Eliminates browser inconsistencies of native `<datalist>` and removes the `stwCommon` modal picker and modal-trigger JS boilerplate from migrated WBOL.
- **Costs and risks:**
  - Introduces combobox/popover interaction, keyboard accessibility (ARIA combobox/listbox or grid roles, focus management), debouncing, and stale-target handling into `stwClient.js` and base stylesheets.
  - Replacing `connector;query` with a table slug in `e()` is a breaking grammar change relative to the documented (though unused in project webbaselets) `WBLL 1.0` `e()` connector-query form.
  - Removing `c7l3gqALNq91WR27SuDuPp7` from `stwCommon.wbol` is a breaking change for any portal or migration output that explicitly targets that modal picker UUID.
  - Forwarding all sibling form fields on live `PATCH` requests (matching `stwfilter`) means lookup requests include current form values in query parameters; lookup queries should bind only the parameters they expect and forms containing sensitive fields (e.g., passwords) must exclude `type="password"` inputs from lookup `PATCH` serialization.
- **Follow-up work:**
  - Obtain explicit core-contributor approval before marking this ADR **Accepted** and beginning cross-repository implementation.

## Compatibility implications

- **WBOL 1.1 (`schemas/wbol.xsd`):** No XML schema change required.
- **WBLL (`schemas/wbll.ebnf`, `schemas/wbll-catalog.json`, `book`):**
  - Existing `e('format;name;value;1;...')` calls remain syntactically and functionally backward-compatible (upgraded from `<datalist>` to dropdown `<table>` with free-text preserved).
  - Any external portal relying on `e('format;name;value;connector;query')` is broken by substituting `<table-slug-or-uuid>` and must move the query into a `<content type="table">` node (requiring a `WBLL` version bump per ADR-0001's independent versioning policy, e.g., `WBLL 1.1`).
- **`stwCommon` modal picker (`c7l3gqALNq91WR27SuDuPp7`):** Removed in the release implementing this ADR; existing callers must migrate to `e('select;...')`.
- **Migration outputs:** Migrated portals targeting this feature will require the Webspinner release implementing it.

## Implementation requirements

Execute only after explicit core-contributor approval of this ADR:

1. **`schemas`:** Update `wbll.ebnf` and `wbll-catalog.json` (bumping WBLL spec version as approved) to reflect table-slug/UUID lookup targets, `p()`/`q()` chaining (`ep`, `epp`, `eq`) on `e()`, the `select` `<format>` flavor, and `\a('multiple')` support.
2. **`webspinner`:**
   - Extend `InputSymbol` in `stwComponents/stwWBLL.js` to resolve table-content slugs/UUIDs, implement `.p()` (declared `data-stw-map` mappings, defaulting to `<name>=<name>` on single-value inputs and no default on `\a('multiple')`) and `.q()` (static query params), handle `select` and `\a('multiple')` (including read-only downgrade and free-text multi-value chips), and emit semantic attributes instead of `<datalist>`.
   - Add generic dropdown-table popover anchored below the input, debounced `stwWS` `PATCH` (forwarding sibling form fields excluding `type="password"` + `q()` + `txt`), keyboard navigation, `tr` `data-*` distribution via `data-stw-map`, stale-target protection, and `multiple` chip interaction in `stwScripts/stwClient.js` and base stylesheets; rebuild client assets (`npm run build:client` / `npm run dev:tasks`).
   - Synchronize updated `schemas` artifacts and remove `c7l3gqALNq91WR27SuDuPp7` from `webbaselets/stwCommon.wbol` (and update any tests referencing it).
3. **`book`:** Update `part2-framework/wbll.tex` and `appendices/wbll-tokens.tex` to document table-backed `e()` lookups, `p()`/`q()` chaining (`epp`/`eq`), `\A('data-...')` row exposure, `select`, and `\a('multiple')`.
4. **`migration`:** Update `src/transform/wbll.js`, `src/transform/wbol.js`, `docs/design.md`, and `docs/esite-vs-stw-diff.md` to emit `\A('data-...')` on lookup tables and `e('select;...;<table-path>')p(...)` / `e('select;...;<table-path>')p(...)\a('multiple')`, removing `c7l3gqALNq91WR27SuDuPp7` modal-trigger JS generation.
5. **`project`:** Upon approval, update `project/decisions/README.md` index and ADR status.

## Validation requirements

- **`schemas`:** Updated `wbll.ebnf` and `wbll-catalog.json` validate cleanly against all existing webbaselets (`stwCommon.wbol`, `stwStudio.wbol`, sample portals) plus new table-lookup and `\a('multiple')` fixtures.
- **`webspinner`:** `npm test` passes, including unit and integration tests covering:
  - Inline `1;...` free-text dropdown behavior (preserving `stwCommon`/`stwStudio` forms).
  - Table-slug/UUID lookup resolution, RBV enforcement on target table, debounced `stwWS` `PATCH` search forwarding sibling form fields (excluding password inputs) + `q()` + `txt`.
  - Declared `p()` return-field distribution from `tr` `data-*` (case-insensitive, ignoring `data-stw-*`), default `p('<name>;<name>')` on single-value inputs, and explicit no-op when `p()` is omitted on `\a('multiple')`.
  - Same lookup table bound to multiple distinct inputs in one form, sibling display-element updates, cascading lookups, stale-target handling, keyboard navigation, and popover rendering inside `<dialog>` and inline-edited table rows.
  - `multiple` chip interaction (toggle-in-place, `aria-selected` sync across live searches, chip removal, preserved `txt` filter, free-text chips, and CSV serialization).
  - Clean removal of `c7l3gqALNq91WR27SuDuPp7` from `stwCommon.wbol`.
- **`migration`:** `npm test` passes with unit tests for all three eSite picker families; generated WBOL parses via Webspinner's `WBOL`, compiles all layouts via `STWLayout`, and passes external XSD 1.0 validation.

## Related documentation

- [`project/decisions/ADR-0001-wbpl-wbll-connector-schemas.md`](./ADR-0001-wbpl-wbll-connector-schemas.md)
- [`webspinner/stwComponents/stwWBLL.js`](https://github.com/spintheweb/webspinner/blob/main/stwComponents/stwWBLL.js)
- [`webspinner/webbaselets/stwCommon.wbol`](https://github.com/spintheweb/webspinner/blob/main/webbaselets/stwCommon.wbol)
- [`schemas/wbll-catalog.json`](https://github.com/spintheweb/schemas/blob/main/wbll-catalog.json)
- [`book/appendices/wbll-tokens.tex`](https://github.com/spintheweb/book/blob/main/appendices/wbll-tokens.tex)
- [`migration/docs/design.md`](https://github.com/spintheweb/migration/blob/main/docs/design.md)
