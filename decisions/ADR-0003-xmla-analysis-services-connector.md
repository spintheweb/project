# ADR-0003: Add Read-Only XMLA Connector for Analysis Services and DAX

- **Identifier:** ADR-0003
- **Status:** Proposed
- **Date:** 2027-01-01
- **Decision authority / approval reference:** Unresolved until approved
- **Affected repositories:** `project`, `schemas`, `webspinner`, `book`
- **Related ADRs:** [ADR-0001](./ADR-0001-wbpl-wbll-connector-schemas.md)

## Context

### Problem and requirement

Portal and webbaselet developers need to query Microsoft Analysis Services semantic models (on-premises SQL Server Analysis Services, Azure Analysis Services, and Power BI / Microsoft Fabric semantic models) using DAX and WBPL placeholders, consuming results in WBLL layouts identically to any other Webspinner data source.

From the WBOL developer's perspective, Analysis Services must be an *N*th configured connector with a query language (`dax`)—requiring no new WBOL elements, WBPL syntax, or WBLL symbols. All server location, wire transport, and service-account credential details remain in host-side `connectors.json` configuration.

### Verified facts

- `dax` is already recognized as a suggested query-language token in [`schemas/connectors.schema.json`](https://github.com/spintheweb/schemas/blob/main/connectors.schema.json) and [`webspinner/stwComponents/stwConnectors.js`](https://github.com/spintheweb/webspinner/blob/main/stwComponents/stwConnectors.js), and Studio's Connector dialog ([`webspinner/webbaselets/stwStudio.wbol`](https://github.com/spintheweb/webspinner/blob/main/webbaselets/stwStudio.wbol)) already includes `dax` in its Language suggestions and renders the generic **OAuth** tab for any saved connector.
- [`webspinner/stwComponents/stwConnectors.js`](https://github.com/spintheweb/webspinner/blob/main/stwComponents/stwConnectors.js) currently supports `api` (`http`/`https`), `mysql`, `postgres`, `mssql`, `mongodb`, `imap`, `smtp`, `node`, and `fs` (`file`). None of these execute XMLA or POST DAX queries during content `<query>` evaluation (`api` content queries only issue `GET` with JSONata transformation).
- [`webspinner/package.json`](https://github.com/spintheweb/webspinner/blob/main/package.json) already includes `@xmldom/xmldom` for XML parsing, and `stwConnectors.js` already implements OAuth 2.0 `client_credentials` token acquisition and in-memory caching (`getOAuthToken`).
- [`schemas/connectors.schema.json`](https://github.com/spintheweb/schemas/blob/main/schemas/connectors.schema.json) and [`webspinner/stwComponents/stwWBOLApi.js`](https://github.com/spintheweb/webspinner/blob/main/stwComponents/stwWBOLApi.js) currently restrict `oauth` to `http://` and `https://` connectors.
- [`schemas/wbpl.ebnf`](https://github.com/spintheweb/schemas/blob/main/wbpl.ebnf) and [`webspinner/stwComponents/stwWBPL.js`](https://github.com/spintheweb/webspinner/blob/main/stwComponents/stwWBPL.js) restrict WBPL placeholder identifiers (`Ident`) to `[a-zA-Z0-9_$.]` ending in `[a-zA-Z0-9_]`; `[` and `]` are disallowed in placeholder names.
- WBPL's default escape mode (`escape: "double"`) doubles the matching enclosing quote (`"` → `""`, `'` → `''`), which matches DAX double-quoted string literal escaping (`""`) and single-quoted table identifier escaping (`''`).
- WBPL evaluates `[...]` and `{...}` blocks containing placeholders as conditional clauses, stripping matching brackets/braces when valued.
- Analysis Services XMLA Tabular rowsets return XML-encoded column element names (e.g., `_x005B_TotalSales_x005D_`, `Date_x005B_Year_x005D_`), which decode to `[TotalSales]` and `Date[Year]`.

### Constraints

- Keep Webspinner pure Node.js with zero new native binaries or external `.NET` runtime dependencies so Linux, Windows, and Docker deployments behave consistently.
- Preserve host-side credential isolation: connector secrets stay in `connectors.json` or environment variables (`passwordEnv`, `oauth.clientSecretEnv`), never in WBOL, client scripts, or assistant prompts.
- Enforce access control through Webspinner RBV and service-account connector credentials (portal user/role authorizations in Webspinner; service account against Analysis Services), without requiring per-user delegated OAuth or `EffectiveUserName` impersonation.
- Preserve the zero-live-data boundary in [`webspinner/stwComponents/stwConnectorSchema.js`](https://github.com/spintheweb/webspinner/blob/main/stwComponents/stwConnectorSchema.js) and Studio Query Builder: schema introspection must query metadata DMVs only and never read model data rows.
- Preserve backward compatibility for all existing `connectors.json`, WBOL, WBPL, and WBLL documents.
- Require no changes to `schemas/wbol.xsd`, `schemas/wbpl.ebnf`, or `schemas/wbll.ebnf`.

### Assumptions

- On-premises SQL Server Analysis Services deployments that need to be reached by Webspinner expose an HTTP/HTTPS XMLA endpoint (Microsoft's standard IIS `msmdpump.dll` gateway or an equivalent XMLA HTTP proxy).
- Azure Analysis Services (`asazure://`) and Power BI / Microsoft Fabric XMLA endpoints (`powerbi://`) are reachable via HTTPS cluster resolution and XMLA SOAP (`text/xml`) using Microsoft Entra ID OAuth 2.0 `client_credentials` Bearer tokens.
- Exact cloud cluster-resolution endpoint paths and required HTTP headers for `asazure://` and `powerbi://` will be verified against official Microsoft XMLA/Entra ID documentation and live/mocked HTTP fixtures during implementation.

### Unresolved questions

None for architectural scope. Exact `asazure://` and `powerbi://` cluster-resolution handshake details and error-fault mappings will be confirmed during implementation testing. Explicit core-contributor approval is required before changing status to **Accepted**.

## Alternatives considered

1. **Do nothing (use the existing `node` connector):**
   - *Pros:* No schema or runtime changes.
   - *Cons:* Forces developers to wrap every DAX query in JavaScript boilerplate, violates declarative connector parity, and requires root-only `NODE_LAUNCHER` provisioning in deployed mode.
2. **Add a pure-Node read-only `xmla` connector over HTTP/HTTPS supporting `xmla://`, `xmlas://`, `asazure://`, and `powerbi://` (recommended):**
   - *Pros:* Works across Linux, Windows, and Docker using Node `fetch` and existing `@xmldom/xmldom` + `oauth` `client_credentials`; exposes Analysis Services to WBOL developers identically to SQL/MongoDB connectors; supports DAX (and MDX if configured) with WBPL expansion; supports zero-live-data DMV schema introspection in Studio Query Builder and the assistant; leaves WBOL/WBPL/WBLL untouched.
   - *Cons:* Cannot directly connect to raw binary TCP SSAS (`MS-SSAS-T`, port 2383 without `msmdpump.dll`), local Power BI Desktop instances, or Power BI Pro workspaces without XMLA endpoints enabled.
3. **Add `xmla` plus Power BI REST `executeQueries` in v1:**
   - *Pros:* Covers Power BI Pro workspaces that lack XMLA capacity.
   - *Cons:* Doubles wire-protocol surface area in v1; REST `executeQueries` cannot run `$SYSTEM.TMSCHEMA_*` DMVs for schema introspection and carries service-principal RLS and payload limits. Can be added later without breaking the `xmla` contract.
4. **Use an external `.NET` (`ADOMD.NET`) bridge process:**
   - *Pros:* Only transport capable of native `MS-SSAS-T` TCP, Windows SSPI, and local Power BI Desktop.
   - *Cons:* Introduces a `.NET` runtime dependency outside Node.js, complicates container deployments, and adds IPC/process-management security surface.

## Decision

**Proposed decision (recommendation — pending core-contributor approval):** Adopt **Alternative 2**—introduce a first-class, read-only, pure-Node `xmla` connector type in `schemas` and `webspinner`:

1. **Unified connector type and URI schemes (`type: "xmla"`):**
   Map four host-side URI schemes to `type: "xmla"` in `connectors.json` (mirroring `postgres://`/`postgresql://` and `mongodb://`/`mongodb+srv://`):
   - `xmla://` and `xmlas://` — Direct HTTP/HTTPS XMLA endpoint (e.g., on-prem SSAS via IIS `msmdpump.dll`: `xmlas://user@host/olap/msmdpump.dll;database=Sales`). `xmla://` maps to `http://`; `xmlas://` maps to `https://`.
   - `asazure://` — Azure Analysis Services (`asazure://<region>.asazure.windows.net/<server>/<database>`, or `;database=<database>`).
   - `powerbi://` — Power BI / Microsoft Fabric XMLA endpoint (`powerbi://api.powerbi.com/v1.0/myorg/<workspace>/<database>`, or `;database=<database>`).
   - Supported semicolon options: `database` (XMLA `<Catalog>`), `user` (for `xmla://`/`xmlas://` Basic auth), and `port` (for `xmla://`/`xmlas://`).
   - Query language: `language` remains an open token (`connectors.schema.json`), defaulting to `"dax"` in schema/introspection metadata when omitted or set to `"dax"` (while allowing `"mdx"` if configured).

2. **Authentication (service-account scoped):**
   - `xmla://` / `xmlas://`: Optional HTTP Basic authentication using `user` + `password` / `passwordEnv` (preferring `passwordEnv`).
   - `xmlas://`, `asazure://`, `powerbi://`: Reuse Webspinner's existing OAuth 2.0 `client_credentials` configuration (`oauth.tokenUrl`, `oauth.clientId`, `oauth.clientSecretEnv`, `oauth.clientAuthMethod`, `oauth.scope` / `oauth.resource`).
   - Plaintext `xmla://` MUST NOT allow `oauth` so Bearer tokens are never transmitted over unencrypted HTTP.
   - `oauth.csrfTokenUrl` and `etagField` remain restricted to `api` (`http://`/`https://`) connectors.
   - Cloud cluster-resolution responses (`asazure://`, `powerbi://`) MUST validate that the resolved HTTPS XMLA endpoint stays within the expected Microsoft Analysis Services / Power BI host suffix before transmitting Bearer tokens.
   - Requests run under the configured service account; Webspinner RBV remains the portal user authorization boundary (no `EffectiveUserName` forwarding in v1).

3. **Query execution, WBPL expansion, and XMLA Tabular rowset normalization:**
   - `<query>` commands expand via `WBPL(content.query, session.placeholders)` using the default `escape: "double"` mode (matching DAX `"..."` string escaping).
   - Expanded commands execute as XMLA SOAP `Execute` requests (`SOAPAction: "urn:schemas-microsoft-com:xml-analysis:Execute"`, `Content-Type: text/xml; charset=utf-8`) with `<Format>Tabular</Format>`, `<Content>Data</Content>`, and `<Catalog>...</Catalog>`.
   - Command text embedded in SOAP XML MUST be safely XML-escaped so expanded WBPL values cannot break out of `<Statement>` or inject SOAP elements.
   - Response parsing uses `@xmldom/xmldom` without external entity resolution, surfaces SOAP/XMLA `<Fault>` messages cleanly as connector errors, and extracts Tabular `<row>` elements into Webspinner's standard `{ affectedRows, fields, rows }` recordset.
   - **Column-name normalization:** Decode XMLA `_xHHHH_` escapes on column element names, then normalize brackets so WBLL layouts can reference fields via standard `@@...` WBPL identifiers:
     - `[Alias]` → `Alias` (usable as `@@Alias`)
     - `Table[Column]` → `Table.Column` (usable as `@@Table.Column`, since `.` is permitted in WBPL `IdentBody`)
     - Deduplicate colliding normalized names deterministically if a query produces duplicate column names.
   - **Read-only contract:** `supportsCrud` returns `false`; `executeAction` rejects writes with a clear `TypeError` (matching `fs`).

4. **Zero-live-data schema introspection (Studio Query Builder & Assistant):**
   - Implement DMV metadata introspection in `stwXmlaConnector.js`, wired into `stwConnectorSchema.js` and `stwStudioQueryBuilder.js`:
     - Query `$SYSTEM.TMSCHEMA_TABLES`, `$SYSTEM.TMSCHEMA_COLUMNS`, `$SYSTEM.TMSCHEMA_MEASURES`, and `$SYSTEM.TMSCHEMA_RELATIONSHIPS` (ignoring hidden/internal row-number columns where appropriate, capped by existing `maxTables` / `maxColumns` limits).
     - Map Tabular tables to `tables`, columns and measures to `columns` (distinguishing measures by type/kind), and active relationships to `foreignKeys`.
     - Studio Query Builder inserts DAX-ready references on double-click (`'Table'`, `'Table'[Column]`, `[Measure]`) and previews DAX queries in-process via `executeQueryBuilderCommand`.
   - Never execute data-reading DAX queries during schema collection.

5. **Documented WBPL ↔ DAX authoring guidance:**
   - Document in `wiki/Connectors.md` (and `book`) that developers should bind placeholders via `DEFINE VAR` when using DAX `{...}` table constructors or optional filters around `[Column]` references, avoiding WBPL `{...}`/`[...]` conditional-clause collisions.

## Rationale

- Modeling Analysis Services as a single `xmla` connector type with scheme-dispatched host URIs preserves Spin the Web's strict separation between portal authoring (WBOL/WBLL) and host infrastructure (`connectors.json`).
- Pure-Node XMLA over HTTP/HTTPS reuses `@xmldom/xmldom` and `getOAuthToken`, adding zero runtime dependencies and working identically in Docker, Linux, and Windows.
- Normalizing XMLA `[Alias]` and `Table[Column]` row keys into `Alias` and `Table.Column` solves the XMLA-to-WBLL impedance mismatch cleanly inside the connector without altering `wbpl.ebnf` or `stwWBPL.js`.
- Service-account authentication matches every other Webspinner database/API connector and keeps RBV inside Webspinner.

## Consequences

- **Benefits:**
  - Portal developers query on-prem SSAS (`msmdpump.dll`), Azure Analysis Services, and Power BI / Fabric semantic models using native DAX + WBPL and render results with any WBLL content (`table`, `chart`, `pivot`, `list`, `form`, `api`, etc.).
  - Studio Query Builder and the optional Studio assistant gain full metadata visibility (tables, columns, measures, relationships) with zero live data exposure.
  - Zero changes to `wbol.xsd`, `wbpl.ebnf`, `wbll.ebnf`, or `stwStudio.wbol`.
- **Costs and risks:**
  - On-premises SSAS installations without IIS `msmdpump.dll` (raw TCP only) and local Power BI Desktop models are not supported in v1; operators must expose `msmdpump.dll` or wait for an optional future bridge.
  - Power BI Pro workspaces without XMLA endpoints are not supported in v1 (deferred to a potential future REST `executeQueries` transport).
  - WBPL performs textual substitution rather than XMLA `<Parameters>` binding; developers must account for DAX injection when interpolating untrusted request parameters (identical to Webspinner's documented SQL connector model).
  - Large XMLA SOAP responses are buffered in memory before DOM parsing; enforcing response size and request timeout limits (`API_TIMEOUT_MS` or equivalent) is required to protect runtime memory.
- **Follow-up work:**
  - Obtain explicit core-contributor approval before changing status to **Accepted** and starting implementation.
  - Optionally evaluate Power BI REST `executeQueries` or XMLA `<Parameters>` support in a future ADR if needed.

## Compatibility implications

- **`schemas/connectors.schema.json`:** Additive, backward-compatible extension (adds `xmla`, `xmlas`, `asazure`, `powerbi` schemes to `connection.pattern` and extends the `oauth` scheme guard from `^https?://` to include `^(?:https?|xmlas|asazure|powerbi)://`). All existing `connectors.json` files remain valid. Consider bumping Connectors schema metadata/description accordingly if required by `schemas` release conventions.
- **`schemas/wbol.xsd`, `schemas/wbpl.ebnf`, `schemas/wbll.ebnf`, `schemas/wbll-catalog.json`, `schemas/wbpl-builtins.json`:** No changes; 100% compatible.
- **`webspinner`:** Additive connector type; no breaking changes to existing connectors, WBOL API routes, or Studio UI.
- **Existing portals and webbaselets:** No migration required.

## Implementation requirements

Execute only after explicit core-contributor approval of this ADR:

1. **`schemas`:**
   - Update `connectors.schema.json`: add `xmla`, `xmlas`, `asazure`, and `powerbi` schemes to `connection.pattern`; document supported `xmla` connection options (`database`, `user`, `port`); allow `oauth` on `xmlas://`, `asazure://`, and `powerbi://` while keeping `etagField` and `oauth.csrfTokenUrl` restricted to `http://`/`https://`.
2. **`webspinner`:**
   - Add `stwComponents/stwXmlaConnector.js`: XMLA SOAP `Execute` builder with XML escaping, `asazure://`/`powerbi://` cluster resolution with host-suffix validation, `@xmldom/xmldom` Tabular rowset & SOAP Fault parser, `_xHHHH_` + bracket column-name normalization, timeout/size limits, and `$SYSTEM.TMSCHEMA_*` DMV introspection.
   - Update `stwComponents/stwConnectors.js`: register `xmla`, `xmlas`, `asazure`, and `powerbi` schemes → `type: "xmla"`, parse/validate options, reuse `getOAuthToken` for `xmla` OAuth connectors, dispatch `execute()` with WBPL `escape: "double"`, and reject `executeAction` / `executeCrud` as read-only.
   - Update `stwComponents/stwWBOLApi.js`: allow `oauth` (excluding `csrfTokenUrl`) for `xmlas://`, `asazure://`, and `powerbi://` connectors; reject `oauth` on plaintext `xmla://`.
   - Update `stwComponents/stwConnectorSchema.js` and `stwComponents/stwStudioQueryBuilder.js`: add `xmla` DMV schema introspection, Query Builder tree nodes (tables, columns, measures), and DAX preview execution.
   - Synchronize `public/schemas/connectors.schema.json` via `npm run dev:tasks`.
   - Update `wiki/Connectors.md` with `xmla` configuration, URI schemes, column-name normalization, and WBPL ↔ DAX authoring guidance (`DEFINE VAR` vs. `{...}`/`[...]`).
3. **`book`:**
   - Update `part2-framework/web-spinner.tex` (and `part2-framework/wbol.tex` if connector list is enumerated there) to include the read-only `xmla` connector.
4. **`project`:**
   - Upon approval, mark this ADR **Accepted** with approval reference and add it to `project/decisions/README.md`.

## Validation requirements

- **`schemas`:** Validate `connectors.schema.json` against existing connector fixtures plus valid and invalid `xmla://`, `xmlas://`, `asazure://`, and `powerbi://` configurations (confirming `oauth` is rejected on `xmla://` and `csrfTokenUrl`/`etagField` are rejected on all `xmla` schemes).
- **`webspinner`:** Run `npm test` and `npm run dev:tasks` (schema sync), adding unit and integration tests covering:
  - URI parsing and validation for `xmla://`, `xmlas://`, `asazure://`, and `powerbi://` (options, embedded credentials redaction, `passwordEnv`, OAuth rules).
  - WBPL expansion with DAX double-quote escaping (`escape: "double"`) and XML escaping inside SOAP `<Statement>`.
  - Mocked HTTP XMLA SOAP execution: Tabular rowset parsing, `_xHHHH_` decoding, `[Alias]` → `Alias` and `Table[Column]` → `Table.Column` normalization, empty rowsets, SOAP `<Fault>` error handling, and timeout enforcement.
  - Mocked `asazure://` and `powerbi://` cluster resolution with Entra ID `client_credentials` token caching and host-suffix SSRF rejection.
  - Read-only enforcement (`supportsCrud` returns `false`, `executeAction` throws).
  - Zero-live-data DMV schema introspection in `stwConnectorSchema.js` and Studio Query Builder tree/preview in `stwStudioQueryBuilder.js`.

## Related documentation

- [`project/decisions/ADR-0001-wbpl-wbll-connector-schemas.md`](./ADR-0001-wbpl-wbll-connector-schemas.md)
- [`schemas/connectors.schema.json`](https://github.com/spintheweb/schemas/blob/main/connectors.schema.json)
- [`schemas/wbpl.ebnf`](https://github.com/spintheweb/schemas/blob/main/wbpl.ebnf)
- [`webspinner/stwComponents/stwConnectors.js`](https://github.com/spintheweb/webspinner/blob/main/stwComponents/stwConnectors.js)
- [`webspinner/stwComponents/stwConnectorSchema.js`](https://github.com/spintheweb/webspinner/blob/main/stwComponents/stwConnectorSchema.js)
- [`webspinner/stwComponents/stwStudioQueryBuilder.js`](https://github.com/spintheweb/webspinner/blob/main/stwComponents/stwStudioQueryBuilder.js)
- [`webspinner/stwComponents/stwWBOLApi.js`](https://github.com/spintheweb/webspinner/blob/main/stwComponents/stwWBOLApi.js)
- [`webspinner/wiki/Connectors.md`](https://github.com/spintheweb/webspinner/blob/main/wiki/Connectors.md)
