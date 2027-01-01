# ADR-0004: Per-User Delegated OAuth 2.0 for User-Dependent Connectors

- **Identifier:** ADR-0004
- **Status:** Proposed
- **Date:** 2027-01-01
- **Decision authority / approval reference:** Unresolved until approved
- **Affected repositories:** `project`, `schemas`, `webspinner`, `book`
- **Related ADRs:** [ADR-0001](./ADR-0001-wbpl-wbll-connector-schemas.md), [ADR-0003](./ADR-0003-xmla-analysis-services-connector.md)

## Context

### Problem and requirement

Webspinner currently enforces a strict boundary between human portal authentication and backend connector authentication:

- **Portal user SSO** (`stwOidc.js`) uses OpenID Connect (Authorization Code + PKCE) solely to verify the human user and map them to a local `users.json` account for RBV. After ID token verification, the user's OAuth `access_token` is discarded.
- **Connector OAuth** (`stwConnectors.js`) supports only server-to-server OAuth 2.0 `client_credentials` (a single portal-wide service principal per connector).

While service-account authentication fits shared enterprise databases, ERP APIs, and BI models, certain connectors are **inherently user-dependent**:

- **Personal mail (`imap` and `smtp`)**: Accessing an authenticated portal user's own mailbox (for example, Microsoft 365 / Outlook or Google Workspace) requires authenticating as *that user*. Modern mail providers have deprecated or disabled Basic Auth for IMAP/SMTP in favor of OAuth 2.0 SASL **XOAUTH2**.
- **Delegated user APIs**: Some HTTPS APIs (such as Microsoft Graph `/me/...`, Google Workspace APIs, or services enforcing per-user backend ACLs) require an access token scoped to the acting human user rather than a global service principal.

Spin the Web needs a declarative, host-configured delegated OAuth mechanism so user-dependent connectors can act on behalf of the signed-in portal user without breaking RBV boundaries, leaking tokens to the client, or forcing portal-wide OIDC sign-in to request unrelated backend scopes.

### Verified facts

- [`webspinner/stwComponents/stwOidc.js`](https://github.com/spintheweb/webspinner/blob/main/stwComponents/stwOidc.js) implements OIDC Authorization Code + PKCE (`S256`) and discards `tokenDoc.access_token` after optional `userinfo_endpoint` retrieval.
- [`webspinner/stwComponents/stwSession.js`](https://github.com/spintheweb/webspinner/blob/main/stwComponents/stwSession.js) stores sessions purely in process memory (`Map` keyed by `sessionId`), rotates sessions on authentication events, and expires sessions on `SESSION_TIMEOUT` or 30 s after the last WebSocket closes.
- [`webspinner/stwComponents/stwConnectors.js`](https://github.com/spintheweb/webspinner/blob/main/stwComponents/stwConnectors.js) and [`schemas/connectors.schema.json`](https://github.com/spintheweb/schemas/blob/main/connectors.schema.json) currently allow only `oauth.type: "client_credentials"` on `http://`/`https://` API connectors.
- [`webspinner/stwComponents/stwMailConnector.js`](https://github.com/spintheweb/webspinner/blob/main/stwComponents/stwMailConnector.js) uses `imapflow` (`^1.0.191`) and `nodemailer` (`^10.6.1`), both of which natively support OAuth 2.0 XOAUTH2 (`auth: { user, accessToken }` in `imapflow`; `auth: { type: "OAuth2", user, accessToken }` in `nodemailer`) without adding new npm dependencies.
- [`webspinner/stwComponents/stwMailConnector.js`](https://github.com/spintheweb/webspinner/blob/main/stwComponents/stwMailConnector.js) currently requires a single static `user` and `password`/`passwordEnv` configured in `connectors.json` (shared mailbox model, documented in [`webspinner/deployment/README.md`](https://github.com/spintheweb/webspinner/blob/main/deployment/README.md)).

### Constraints

- **Token confidentiality**: Delegated access tokens and refresh tokens MUST NEVER be exposed to browsers (no cookies, DOM, client JS, or WBPL `@`/`@@` placeholders), WBOL files, logs, or the Studio AI assistant.
- **RBV remains authoritative**: Delegated OAuth supplies the backend identity for a connector call; it MUST NEVER bypass Webspinner RBV or grant access to elements hidden from the user's local roles.
- **Strict session/user isolation**: A delegated token belongs exclusively to the authenticated portal user/session that authorized it. `guest` and `ai_agent` sessions MUST NEVER initiate or use delegated OAuth connectors, and IMAP/SMTP connections MUST NEVER be pooled across users.
- **Least-privilege consent**: Portal OIDC sign-in MUST stay scoped to authentication (`openid profile email`); backend connector scopes MUST be requested per connector only when the user authorizes that connector.
- **TLS required**: Delegated OAuth tokens MUST ONLY be transmitted over encrypted transports (`https://`, `imaps://`, `smtps://`, or STARTTLS-enforced `smtp://`; never plaintext `http://`).
- **Backward compatibility**: Existing `client_credentials` API connectors and static-credential shared-mailbox `imap`/`smtp` connectors MUST continue working unchanged.
- **Zero WBOL/WBPL/WBLL grammar changes**: From a WBOL developer's perspective, a delegated connector remains a standard `<query connector="...">` / action connector.

### Assumptions

- Users authorizing a delegated connector are already authenticated in Webspinner (via either local `users.json` credentials or Enterprise OIDC SSO).
- Target OAuth 2.0 providers support standard Authorization Code Flow with PKCE (`S256`) and standard `refresh_token` grants when offline/renewal scopes are configured.
- For `imap`/`smtp` XOAUTH2, the mailbox address (`user`) is derived from a verified server-side source (the OAuth provider's verified ID token/userinfo email or the user's provisioned `users.json` `email`), never from untrusted request parameters.

### Unresolved questions

Explicit human decisions are needed on the following points before marking this ADR **Accepted**:

1. **Refresh-token persistence across sessions:** Should v1 store delegated tokens **strictly in memory per session** (zero disk secrets; user re-authorizes after session expiry or server restart), or support **optional encrypted-at-rest refresh tokens** keyed by `(userId, connectorId)` using a host master key (e.g., `STW_TOKEN_ENCRYPTION_KEY`, AES-256-GCM)?
2. **Unauthorized-connector UX in `<query>`:** When a signed-in user loads a page containing a delegated connector they have not yet authorized, should Webspinner:
   - (a) return an empty recordset with a standard session/content status placeholder (so the WBLL `<layout>` renders a localized link to `/stw/auth/connector/<id>/login`), or
   - (b) surface a standard runtime authorization error/banner automatically?
3. **v1 eligible connector types:** Should v1 enable `oauth.type: "authorization_code"` for `imap`, `smtp`, and `api` (`https://`) only, or also include `xmla` (if [ADR-0003](./ADR-0003-xmla-analysis-services-connector.md) is accepted)?

## Alternatives considered

1. **Do nothing (keep `client_credentials` and shared mailbox passwords only):**
   - *Pros:* No per-user token lifecycle, consent endpoints, or storage security surface.
   - *Cons:* Cannot support personal user mailboxes via IMAP/SMTP on Microsoft 365 or Google Workspace (where Basic Auth is disabled), and cannot support delegated per-user APIs.
2. **Request all connector scopes during portal OIDC sign-in (single session token):**
   - *Pros:* Single login prompt.
   - *Cons:* Violates least privilege (every user is asked to consent to every backend scope regardless of RBV roles); breaks when portal SSO uses a different IdP/audience than a backend connector (e.g., Entra ID portal login + Gmail or external SaaS); cannot work for local-password users.
3. **Per-connector OAuth 2.0 `authorization_code` (+ PKCE) with isolated per-user server-side token store (recommended):**
   - *Pros:* Works for both local-password and OIDC SSO portal users; enforces per-connector least-privilege consent; supports heterogeneous IdPs (Entra ID, Outlook `consumers`, Google, third-party OAuth); reuses `imapflow` and `nodemailer` native XOAUTH2 with zero new dependencies; keeps service-account `client_credentials` intact for shared connectors.
   - *Cons:* Introduces interactive connector authorization routes (`/stw/auth/connector/:id/*`), per-user token refresh/expiry handling, and an explicit unauthorized-connector UI state.
4. **Microsoft Entra ID On-Behalf-Of (OBO) flow derived from portal OIDC sign-in:**
   - *Pros:* Silent token exchange for Entra-backed downstream services in single-tenant Microsoft environments.
   - *Cons:* Vendor-specific to Entra ID; requires retaining an incoming portal OAuth token/assertion and exposing an Entra custom API scope; does not work for local-password users, non-Entra IdPs, or personal `@outlook.com` / Google accounts. Could be considered later as an optional extension.

## Decision

**Proposed decision (recommendation — pending core-contributor approval and resolution of open questions):** Adopt **Alternative 3**—extend Webspinner's connector OAuth model with a per-user `authorization_code` flow alongside existing `client_credentials`:

1. **Connector schema (`schemas/connectors.schema.json`):**
   - Generalize `oauth` into a discriminated union keyed by `oauth.type`:
     - `"client_credentials"` — existing server-to-server flow (unchanged).
     - `"authorization_code"` — new per-user delegated OAuth 2.0 Authorization Code + PKCE (`S256`) flow:
       - `authorizeUrl` (required HTTPS URL without credentials/fragments)
       - `tokenUrl` (required HTTPS URL without credentials/fragments)
       - `clientId` (required non-empty string)
       - `clientSecretEnv` (optional `envVarName` for confidential clients; PKCE `S256` is always enforced regardless)
       - `clientAuthMethod` (`"client_secret_post"` default or `"client_secret_basic"`)
       - `scope` (required space-separated scope string; mutually exclusive with `resource`)
       - `redirectUri` (optional explicit HTTPS callback URL; defaults to `<origin>/stw/auth/connector/<id>/callback`)
       - `loginHintSource` (optional `"email"` | `"none"`, default `"email"` — passes the local user's `users.json` `email` as OAuth `login_hint` for UX convenience only)
       - `userInfoUrl` (optional HTTPS endpoint used when mailbox identity is not present in an ID token)
       - `csrfTokenUrl` (API connectors only, unchanged)
   - Allow `oauth.type: "authorization_code"` on `https://` (`api`), `imaps://` (`imap`), and TLS-enforced `smtp://` / `smtps://` (`smtp`) (plus HTTPS `xmla` schemes if approved under ADR-0003). Reject `authorization_code` on plaintext `http://` and `xmla://`.
   - When an `imap` or `smtp` connector configures `oauth.type: "authorization_code"`, make static `user`, `from` (SMTP), and `password`/`passwordEnv` optional in `connection` because the authenticated user's verified mailbox address and XOAUTH2 token are resolved per session.

2. **Interactive per-user connector authorization routes (`webspinner`):**
   - `GET /stw/auth/connector/:id/login` — requires an authenticated session excluding `guest` and `ai_agent` (`401`/`403` otherwise); validates connector `:id` uses `oauth.type: "authorization_code"`; generates PKCE `code_verifier`/`code_challenge` (`S256`), `state`, and optional `nonce`; validates same-origin `returnTo`; redirects (`302`) to `authorizeUrl`.
   - `GET /stw/auth/connector/:id/callback` — validates `state` (constant-time) and expiry, exchanges `code` + `code_verifier` at `tokenUrl`, extracts verified mailbox identity (when needed by `imap`/`smtp`), stores the token server-side scoped to the current user/session, and redirects (`303`) to `returnTo`.
   - `POST /stw/auth/connector/:id/disconnect` — CSRF-protected (`stwActionToken` or same-origin verification); removes the current user's stored delegated token for connector `:id`.
   - Never rotate away or weaken existing session security; clear all session-bound delegated tokens on logoff, session expiration, and connector configuration reload/deletion.

3. **Token management and refresh (`stwConnectors.js`):**
   - Maintain per-user delegated tokens separately from the shared `client_credentials` cache, keyed by `(sessionId, connectorId)` (or `(userId, connectorId)` if encrypted persistence is approved in Question 1).
   - Refresh expiring access tokens automatically (60 s safety margin) using a coalesced per-key refresh promise when a `refresh_token` is available; on `invalid_grant` or refresh failure, evict the stored token and signal re-authorization required.
   - Expose no raw token values to WBPL, client scripts, `/wbol/connectors`, logs, or the AI assistant.

4. **IMAP and SMTP XOAUTH2 execution (`stwMailConnector.js`):**
   - When `configuration.oauth?.type === "authorization_code"`, resolve the current session's delegated access token and verified mailbox address (`accountEmail`):
     - `imapflow`: pass `auth: { user: accountEmail, accessToken }` over mandatory TLS.
     - `nodemailer`: pass `auth: { type: "OAuth2", user: accountEmail, accessToken }` over mandatory TLS/STARTTLS, sending `from` as `accountEmail` (or an explicitly configured allowed sender matching the user).
   - Reject execution cleanly if the session has no authorized token (never fall back to another user's token or a static credential).

5. **API connector delegated execution (`stwConnectors.js`):**
   - When an `api` connector uses `oauth.type: "authorization_code"`, resolve the current session's delegated access token instead of `client_credentials` and attach `Authorization: Bearer <accessToken>` on content queries and write actions.

6. **Studio and assistant zero-live-data boundary:**
   - `stwConnectorSchema.js` and the AI assistant continue reporting only static connector metadata (`fields`/`actions` for `imap`/`smtp`, `host` for `api`) and NEVER use delegated user tokens to inspect personal mailboxes or user-private data.
   - Studio Query Builder executes preview commands under the authenticated developer's own delegated token only when that developer explicitly authorized the connector for their own session.

## Rationale

- Keeping portal OIDC sign-in decoupled from per-connector delegated OAuth preserves least privilege, supports mixed identity providers (e.g., corporate Entra ID login alongside Gmail or Outlook mailboxes, or local-password accounts), and keeps RBV strictly local in `users.json`.
- Leveraging `imapflow` and `nodemailer`'s built-in XOAUTH2 support delivers modern Microsoft 365 and Google Workspace mail connectivity with zero additional npm dependencies.
- Using a discriminated `oauth.type` union in `schemas/connectors.schema.json` extends the existing connector contract cleanly without breaking any existing `client_credentials` configurations.

## Consequences

- **Benefits:**
  - Enables genuine per-user IMAP/SMTP mail portals (Microsoft 365, Outlook.com, Google Workspace) without obsolete Basic Auth passwords.
  - Enables per-user delegated HTTPS APIs where backends require user-scoped authorization.
  - Preserves existing service-account `client_credentials` connectors unchanged.
- **Costs and risks:**
  - Introduces new OAuth callback/state endpoints and per-user token refresh/revocation paths that require rigorous CSRF, open-redirect, and session-isolation testing.
  - If encrypted-at-rest refresh tokens are adopted (Question 1), operators must manage a host encryption key (`STW_TOKEN_ENCRYPTION_KEY`) and key rotation/revocation procedures.
  - Users must complete an initial consent step per delegated connector (and re-authorize on token revocation or—if session-only—on new sessions).
- **Follow-up work:**
  - Resolve the three open questions above and obtain explicit core-contributor approval before marking this ADR **Accepted**.

## Compatibility implications

- **`schemas/connectors.schema.json`:** Backward-compatible extension. Existing `oauth` objects with `"type": "client_credentials"` remain valid; new `"type": "authorization_code"` objects are added via `oneOf`. Consider bumping Connectors schema version metadata per `schemas` conventions.
- **`schemas/wbol.xsd`, `schemas/wbpl.ebnf`, `schemas/wbll.ebnf`:** No changes required.
- **`webspinner`:** Additive routes (`/stw/auth/connector/:id/*`) and connector auth mode; existing password-based `imap`/`smtp` and `client_credentials` `api` connectors remain unchanged.
- **Existing portals and webbaselets:** No migration required; `stwCommon.wbol`'s mail page can optionally be updated in a follow-up to display a "Connect mailbox" action when bound to a delegated mail connector.

## Implementation requirements

Execute only after resolving open questions and obtaining explicit core-contributor approval:

1. **`schemas`:**
   - Update `connectors.schema.json` to define `oauthAuthorizationCode` alongside `oauthClientCredentials` under `oauth` (`oneOf`), allow `authorization_code` on `https://`, `imaps://`, `smtp://`, and `smtps://`, and document optional `user`/`from` for delegated `imap`/`smtp` connectors.
2. **`webspinner`:**
   - Add delegated OAuth state/token manager and `/stw/auth/connector/:id/login`, `/callback`, `/disconnect` routes in `stwComponents/stwDelegatedOAuth.js` (wired into `stwHttpHandler.js` and `stwSessionLifecycle.js`).
   - Update `stwComponents/stwConnectors.js` and `stwComponents/stwWBOLApi.js` to parse, validate, redact, and dispatch `oauth.type: "authorization_code"` (including optional `user`/`from` on delegated `imap`/`smtp` and Studio OAuth form support).
   - Update `stwComponents/stwMailConnector.js` to authenticate `imapflow` and `nodemailer` with XOAUTH2 using the current session's delegated access token and verified mailbox address.
   - Update `webbaselets/stwStudio.wbol` Connector **OAuth** tab to support selecting `client_credentials` vs. `authorization_code` and editing `authorizeUrl` / `redirectUri` / `loginHintSource`.
   - Synchronize `public/schemas/connectors.schema.json` via `npm run dev:tasks`.
   - Update `wiki/Security.md`, `wiki/Connectors.md`, and `deployment/README.md`.
3. **`book`:**
   - Update `part2-framework/web-spinner.tex` and `part2-framework/wbol.tex` to document per-user delegated OAuth and XOAUTH2 mail connectors once implemented.
4. **`project`:**
   - Upon approval, mark this ADR **Accepted** with approval reference and add it to `project/decisions/README.md`.

## Validation requirements

- **`schemas`:** Validate `connectors.schema.json` against existing fixtures plus valid/invalid `authorization_code` configurations (verifying rejection on `http://`, rejection of `csrfTokenUrl` on `imap`/`smtp`, and mutual exclusion of `password`/`passwordEnv` when not used).
- **`webspinner`:** Run `npm test` and `npm run dev:tasks`, adding unit and integration tests covering:
  - Authorization Code + PKCE (`S256`) initiation, `state` verification, open-redirect rejection, and code exchange.
  - Rejection of `guest` and `ai_agent` sessions on all `/stw/auth/connector/:id/*` endpoints.
  - Strict cross-session isolation (Session A's token is never readable or usable by Session B).
  - Automatic coalesced token refresh, `invalid_grant` eviction, disconnect cleanup, and session-logoff/timeout token purge.
  - Mocked `imapflow` and `nodemailer` XOAUTH2 authentication using the verified user mailbox address and access token.
  - Mocked delegated `api` Bearer requests and unauthorized-connector error handling.
  - Redaction of delegated OAuth settings/tokens in `/wbol/connectors`, WBPL placeholders, and `stwConnectorSchema.js`.

## Related documentation

- [`project/decisions/ADR-0001-wbpl-wbll-connector-schemas.md`](./ADR-0001-wbpl-wbll-connector-schemas.md)
- [`project/decisions/ADR-0003-xmla-analysis-services-connector.md`](./ADR-0003-xmla-analysis-services-connector.md)
- [`schemas/connectors.schema.json`](https://github.com/spintheweb/schemas/blob/main/connectors.schema.json)
- [`webspinner/stwComponents/stwOidc.js`](https://github.com/spintheweb/webspinner/blob/main/stwComponents/stwOidc.js)
- [`webspinner/stwComponents/stwConnectors.js`](https://github.com/spintheweb/webspinner/blob/main/stwComponents/stwConnectors.js)
- [`webspinner/stwComponents/stwMailConnector.js`](https://github.com/spintheweb/webspinner/blob/main/stwComponents/stwMailConnector.js)
- [`webspinner/wiki/Security.md`](https://github.com/spintheweb/webspinner/blob/main/wiki/Security.md)
- [`webspinner/wiki/Connectors.md`](https://github.com/spintheweb/webspinner/blob/main/wiki/Connectors.md)
