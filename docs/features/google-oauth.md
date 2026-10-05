# Feature Design: Google Sign-In

## Summary

Add **Continue with Google** as an alternative way to create an account or sign in. The first release supports Flutter Web. A later mobile flow may use a platform Google credential, but must use the same backend identity and account-linking rules.

This is pre-release development: existing user data does not need to remain compatible. Database migrations and account tables may be reshaped to establish the target model directly.

## Goals

- Allow users to sign up and sign in with Google.
- Preserve local email/password sign-in.
- Keep app sessions backend-issued and use the existing session shape.
- Store provider credentials separately from core user/player state.
- Allow an authenticated local user to explicitly connect Google to their account.

## Non-goals

- Replacing local email/password authentication.
- Mobile Google sign-in in this release.
- Gmail, Drive, Calendar, or other Google API access.
- Enterprise SSO/SAML or support for multiple Google identities per user.
- Password recovery, email verification for local accounts, or Google-account management.

## Product behavior

### Entry points

- **Continue with Google** on the sign-in and registration screens. A new Google identity creates an account; a previously linked identity signs in.
- An authenticated **Connect Google** action in account settings for explicitly linking Google to the current account.

### Sign-in and signup

1. For sign-in, the browser navigates to the backend's Google sign-in start endpoint. For account linking, the app makes an authenticated POST to obtain an authorization URL, then navigates to that URL; browser navigation cannot attach the app's bearer token.
2. The backend redirects to Google's OpenID Connect authorization endpoint.
3. Google returns to the backend callback. The backend validates the response and resolves the Google subject (`sub`) to an account.
4. On success, the backend redirects only to its configured frontend callback with a short-lived, single-use opaque exchange code. The code is not an app session token.
5. The Flutter Web callback exchanges that code with the backend and receives the standard backend-issued `{ sessionToken, userId, expiresAt }` response.
6. The app stores and uses the session through its existing authenticated flow.

The app must never treat a Google credential or authorization code as an app session.

### Account matching and linking

| Situation | Behavior |
|---|---|
| The Google `sub` is already linked | Sign in the linked user, regardless of later changes to the Google email. |
| The `sub` is not linked and no user has the verified Google email | Create a user and Google identity record atomically, then sign in. |
| The verified Google email matches an existing local account | Do not auto-link. Require the user to sign in locally and explicitly connect Google from account settings. |
| An authenticated user explicitly connects Google | Link only if Google reports a verified email matching that user's account email and the `sub` is not linked elsewhere. |
| The email or `sub` is already associated with a different user | Reject the operation without changing either account. |
| Google email is missing or unverified | Reject signup/linking; do not create an account or change a link. |
| Local signup uses an email already on an account | Reject duplicate account creation with a safe, actionable message. |

Email matching is only for initial account resolution. The stable relationship key is `user_id`; the stable Google identity key is `sub`. A verified Google email by itself is not proof that an existing, unverified local email belongs to the Google user.

## Technical approach

Use a backend-controlled OpenID Connect authorization-code flow for web. Do not accept frontend-provided identity claims as proof of identity.

- Use server-configured client ID, client secret, callback URL, and exact frontend success URL. Never accept an arbitrary return URL from the caller.
- Generate and validate one-time `state` and `nonce`; use PKCE with `S256` for the authorization-code exchange. Bind login state to a short-lived `HttpOnly`, `SameSite=Lax` cookie. For explicit linking, return the expected state with the authorization URL and require the Flutter Web callback to compare it with per-tab `sessionStorage` before exchanging the code.
- Validate signature, issuer, audience, expiry, nonce, subject, email presence, and `email_verified` on the backend.
- Consume callback state and exchange codes once, expire them promptly, and do not place app session tokens in URLs. The callback response must be non-cacheable and use `Referrer-Policy: no-referrer`; the app removes callback parameters from browser history immediately.
- Use only the `openid`, `email`, and `profile` scopes. Do not request or retain Google API access tokens.
- The explicit account-link flow requires the existing app session and a verified Google email matching that user's account email.
- Keep provider verification/account resolution separate from the web transport so a later mobile credential flow can reuse it.

### Web endpoints

- `GET /auth/google/start?intent=login` begins sign-in and redirects to Google. The caller cannot choose a return URL.
- `POST /auth/google/start` with the current bearer app session and `{ "intent": "link" }` begins explicit linking and returns `{ "authorizationUrl": "...", "state": "..." }` for browser navigation. The app stores the expected state per tab.
- `GET /auth/google/callback` validates Google's response and redirects to the configured frontend `/auth/google/callback` route with a short-lived, single-use opaque code and the state needed for the link flow's client-side check.
- `POST /auth/google/exchange` consumes `{ "code": "..." }`. Login returns `{ "sessionToken", "userId", "expiresAt" }`; link redemption also requires the same bearer app session and returns `{ "linked": true, "userId": "..." }`.
- For account linking, the callback must not mutate account state. It may validate eligibility and store a short-lived pending identity with the one-time exchange code. Only after the frontend has validated tab state does the authenticated exchange atomically revalidate the same user/session and email, perform the link, and consume the code.
- Provider/callback failures redirect only to that configured frontend callback with an allowlisted callback error code; include state only after correlating and consuming the stored flow. Callback query codes are `google_auth_failed` (provider/OIDC failure or cancellation), `google_link_required` (a verified Google email matches an existing local account, requiring local sign-in followed by explicit linking), and `google_link_conflict` (email or identity conflict). Invalid/missing/unmatched state receives a generic backend error page with no redirect. Never return a raw provider error, email, subject, or account-existence detail to the browser.
- Exchange API failures are distinct from callback query errors: `400 INVALID_OR_EXPIRED_CODE`; `401 AUTH_MISSING_TOKEN` or `AUTH_INVALID_TOKEN` for link redemption; `403 LINK_SESSION_MISMATCH`; `409 GOOGLE_LINK_CONFLICT` if link eligibility changed after callback; and `503 GOOGLE_AUTH_UNAVAILABLE`. Conflicts detected during callback use the safe callback redirect error. Link conflicts arising between callback and exchange return the generic JSON conflict and do not modify account state.
- Callback responses must be non-cacheable and use `Referrer-Policy: no-referrer`; the frontend removes callback parameters from browser history immediately.

## Data model

Core user/player state stays in `users`. Email is a unique account attribute, not a relationship key. `users.email` may be nullable for local accounts that have not supplied one; non-null addresses are unique after normalization. The pre-release database can be migrated or reshaped without preserving existing account data.

`local_accounts` stores local authentication credentials and references `users.user_id`. `google_oauth` stores Google identity metadata and references `users.user_id`.

Required constraints:

- Unique normalized non-null `users.email`.
- Unique `local_accounts.username`.
- Unique `google_oauth.google_sub`.
- At most one Google identity linked to a user in this release.
- Foreign keys from auth-provider tables to `users.user_id`.

`google_oauth` may store the email, verification status, name, picture URL, link time, and last successful login time as provider metadata. These fields do not replace the user's primary email or user ID.

## Security and privacy

- Validate all OIDC response/token properties server-side; fail closed on missing configuration or validation errors.
- Protect redirects with state, nonce, and PKCE; make state and exchange codes short-lived and single-use.
- Use transactions for user creation, local credential creation, and Google identity linking. Linking is performed only by the authenticated code-exchange request, never by the OAuth callback.
- Enforce uniqueness in the database and handle concurrent signup/link attempts without partial records.
- Do not store Google access tokens, log raw OAuth values, or log user email in metrics.
- Return generic authentication failures where detailed responses could reveal account existence; use safe, actionable guidance for local-login/link conflicts.
- Store client secrets in deployment secrets/environment configuration, never source control.

## UX states

- Primary button label: **Continue with Google**.
- Successful login/signup: proceed through the existing authenticated session flow.
- Google identity matches an existing local email: ask the user to sign in locally, then connect Google in account settings.
- Google sign-in fails: “Google sign-in failed. Please try again or use another login method.”
- Google email is missing/unverified: “We could not verify this Google email. Please use another login method.”
- User cancels: return to the current screen without creating or changing an account.
- Account-link conflict: report that the Google account cannot be connected, without exposing another user's identity.

## Rollout

Use a temporary feature flag/config while the flow is being implemented and tested. Remove it once Google sign-in is implemented and enabled. Keep local sign-in available. Google client credentials are configured independently for local development, staging, and production.

## Acceptance criteria

- Web users can create a Google-backed account and sign in to an already linked account.
- Existing local users can explicitly link Google after authenticating locally; email-only auto-linking is not allowed.
- New-user creation and identity linking are atomic, and uniqueness prevents duplicate accounts or provider identities.
- Local sign-in continues to issue and accept the existing backend session shape.
- Invalid issuer/audience/signature/expiry/nonce, replayed responses, missing email, and unverified email are rejected without partial account creation.
- The browser callback can exchange a short-lived single-use code for a backend app session; no app session token is returned in a redirect URL.
- No Gmail/Drive/Calendar scopes or stored Google access tokens are used.
- The temporary rollout flag/config is removed after implementation and enablement.
- Tests cover account resolution, explicit linking, callback-without-mutation, state/session-binding and race conflicts at exchange, failure cases, transaction rollback, and local-auth regression.

## Test and QA plan

- Backend unit/integration tests for OIDC validation, state/nonce/PKCE, one-time exchange, account resolution, unique constraints, transaction rollback, and local auth.
- Flutter tests for sign-in/register entry points, callback exchange, success routing, cancellation, and safe error messages.
- Manual web QA on desktop Chrome, Safari, and Firefox, including cancellation, duplicate callbacks, logout/login, local-account linking, and deployment-specific OAuth credentials.
- Mobile sign-in is not part of this release.

## Future decisions

- Whether Google-only users may add a local password.
- Whether users may disconnect Google and, if so, what happens when it is their only sign-in method.
- Whether to display the Google profile picture in the app.
