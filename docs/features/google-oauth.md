# Feature Design: Add Google Login

## Summary

Add **Continue with Google** as an alternative signup and login method. This feature should let users create an account, log into an existing account, and automatically link Google to an existing email/password account when the Google email matches an existing user email.

## Problem

New users currently need to create an account with email and password. This creates friction and adds password-management burden. Existing users may also prefer faster login through a trusted identity provider.

## Goals

* Allow new users to sign up with Google.
* Allow existing users to log in with Google.
* Automatically link a Google account to an existing account by email.
* Preserve the existing session, user, permissions, and onboarding systems.
* Keep Google login isolated from the core user/player state.

## Non-Goals

* Do not replace existing email/password login.
* Do not request access to Gmail, Drive, Calendar, or other Google APIs.
* Do not introduce enterprise SSO/SAML.
* Do not redesign the full authentication system.
* Do not support multiple Google accounts linked to one user in this version.

## Product Behavior

### Entry Points

Add a **Continue with Google** button to:

* Signup page
* Login page
* Account settings → Connected accounts

### Flow

1. User clicks **Continue with Google**.
2. User completes Google authentication.
3. Backend validates the Google identity response.
4. Backend receives Google account identity, email, email verification status, and profile data if available.
5. Backend checks whether this Google account is already linked.
6. Backend checks whether a user already exists with the Google email.
7. Backend either logs the user in, creates a new user, or links Google to an existing user.

### Case 1: Google Account Already Linked

If the Google account already exists in `google_oauth`:

* Find the linked user.
* Start a normal app session.
* Redirect the user to the app.

### Case 2: Existing User Email Matches Google Email

If no Google account is linked yet, but a user exists with the same email:

* Automatically link the Google account to the existing user.
* Store the Google account identifier.
* Start a normal app session.

This means an existing email/password user can later log in using Google without creating a duplicate account.

### Case 3: No Existing User

If there is no existing user with the Google email:

* Create a new user in `users`.
* Store the player/user state in `users`.
* Store the Google login identity in `google_oauth`.
* Mark the email as verified if Google returns a verified email.
* Start a normal app session.
* Continue to the normal post-signup flow.

### Case 4: Local Signup With Email Already Used by Google OAuth

If a user tries to create a new local email/password account using an email that already belongs to a Google OAuth-only account:

* Do not create a duplicate account.
* Return an error explaining that this email is already registered with Google login.
* Ask the user to continue with Google instead.

Example message:

> This email is already registered with Google login. Please continue with Google.

## Technical Approach

Use Google’s OpenID Connect authentication flow for sign-in.

For a server-backed web app, use a backend-controlled flow where the server validates the Google identity response and creates the app session. The frontend should not be trusted as the source of identity. It can start the flow and pass the result to the backend, but the backend must validate the response before accept authorization.

### Requested Scopes

Request only:

* `openid`
* `email`
* `profile`

The `openid` scope is required for OpenID Connect. The `email` scope provides email-related claims such as `email` and `email_verified`.

No Google API access should be requested in this version.

## Existing System Touchpoints

| Area               | Change                                                                                                                               |
| ------------------ | ------------------------------------------------------------------------------------------------------------------------------------ |
| Login UI           | The **Continue with Google** button should actually start the Google login flow.                                                     |
| Signup UI          | Add **Continue with Google** as an alternative to local signup.                                                                      |
| Backend auth       | Add Google callback / token validation handler.                                                                                      |
| Backend auth       | If new local account signup uses an email already available only through OAuth, raise an error and ask user to continue with Google. |
| Database           | Separate user/player state, local auth, and Google auth into separate tables.                                                        |
| User model         | Store core player/user state separately from auth provider data.                                                                     |
| Sessions           | Reuse existing session creation logic after successful Google login.                                                                 |

## Database Design

The auth data should be separated from the core user/player state.

### `users`

Stores the core app user and player state.

| Field            | Notes                                          |
| ---------------- | ---------------------------------------------- |
| `user_id`          | Primary key in the current system              |
| `email`          | Indexed              |
| `display_name`   | Optional, may be populated from Google profile |
| `email_verified` | True if verified by local flow or Google       |
| `created_at`     | User creation time                             |
| `updated_at`     | Last update time                               |

### `local_authen`

Stores local email/password authentication data. Keeps as-is but make sure `email` References `users.email` and remove `user_id` column.

### `google_oauth`

Stores Google-specific account identity.

| Field            | Notes                                         |
| ---------------- | --------------------------------------------- |
| `email`          | References `users.email`                      |
| `google_sub`     | Stable Google account identifier              |
| `google_email`   | Email returned by Google at link time         |
| `email_verified` | Whether Google reported the email as verified |
| `name`           | Optional profile name from Google             |
| `picture_url`    | Optional profile picture from Google          |
| `created_at`     | When Google was linked                        |
| `last_login_at`  | Last successful Google login                  |

Recommended constraints:

* `users.email` should be unique.
* `local_authen.email` should be unique.
* `google_oauth.email` should be unique.
* `google_oauth.google_sub` should be unique.

Use `google_sub` as the permanent Google identity key. Email can be used for account matching, but `google_sub` should be used to identify the Google account after linking.

## Account Matching Rules

| Situation                                                              | Behavior                                                  |
| ---------------------------------------------------------------------- | --------------------------------------------------------- |
| `google_sub` already exists                                            | Log in linked user.                                       |
| `google_sub` does not exist, but `users.email` matches Google email    | Link Google to existing user and log in.                  |
| `google_sub` does not exist and `users.email` does not exist           | Create new user and log in.                               |
| Local signup email already exists in `users` but only has Google OAuth | Reject local signup and ask user to continue with Google. |
| Google email is not verified                                           | Do not auto-link. Reject or require manual verification.  |
| Google account is already linked to another user                       | Reject login/link attempt.                                |

## Security Requirements

* Validate Google identity response on the backend.
* Verify the token was issued by Google.
* Verify the token audience matches this app’s Google OAuth client ID.
* Verify the token has not expired.
* Verify the email is present.
* Only auto-link accounts when Google reports the email as verified.
* Use `google_sub`, not email, as the long-term Google account identifier.
* Do not store Google access tokens unless needed later.
* Store Google client secrets only in backend secret storage.
* Protect redirect-based flows against CSRF.
* Log authentication failures without storing raw tokens.
* Do not expose detailed auth failure reasons to users if they could leak account information.

## UX States

### Login / Signup Button

Button text:

> Continue with Google

### Successful Login

User is redirected into the app using the normal authenticated session behavior.

### Existing Account Auto-Linked

No extra user action is required. The user is logged in normally.

Optional message:

> Google login has been connected to your account.

### Local Signup Conflict

If the user tries to create a password account for an email that already exists as Google OAuth-only:

> This email is already registered with Google login. Please continue with Google.

### Google Login Failure

> Google sign-in failed. Please try again or use another login method.

### Google Email Not Verified

> We could not verify this Google email. Please use another login method.

## Edge Cases

* User cancels Google login.
* Google returns no email.
* Google returns an unverified email.
* Google email matches an existing user but is not verified.
* Google account is already linked to another user.
* Existing local user logs in with Google for the first time.
* Existing Google OAuth-only user tries to create a local password account.
* User changes their Google email after linking.
* User deletes or disables their app account.
* OAuth response is expired or replayed.
* OAuth client ID differs between staging and production.
* User double-clicks login or opens multiple login windows.
* Backend creates user but session creation fails.
* Database insert succeeds for `users` but fails for `google_oauth`.

## Implementation Plan

| Task                                        | Owner    | Notes                                                     |
| ------------------------------------------- | -------- | --------------------------------------------------------- |
| Configure Google OAuth app                  | Backend  | Create staging and production credentials.                |
| Add database table for `google_oauth`       | Backend  | Include unique constraint on `google_sub`.                |
| Confirm or update `local_authen` separation | Backend  | Ensure local auth is separate from `users`.               |
| Add Google auth endpoint/callback           | Backend  | Validate Google identity response.                        |
| Add account matching logic                  | Backend  | Handle linked, existing-email, and new-user cases.        |
| Add local signup conflict check             | Backend  | Prevent local signup when email is OAuth-only.            |
| Reuse session creation                      | Backend  | Successful Google login should create normal app session. |
| Add login/signup button                     | Frontend | Add button to login and signup pages.                     |
| Add connected account UI                    | Frontend | Show Google connection status in account settings.        |
| Add tests                                   | Shared   | Unit, integration, and manual QA.                         |
| Add logs/analytics                          | Shared   | Track login, signup, link, and failure cases.             |
| Roll out behind config/flag                 | Shared   | Enable internally first.                                  |

## Testing Plan

### Backend Unit Tests

* New Google user creates a `users` row and a `google_oauth` row.
* Existing `google_sub` logs into the linked user.
* Existing `users.email` auto-links to new `google_oauth`.
* Unverified Google email does not auto-link.
* Local signup is rejected if email already belongs to OAuth-only account.
* Duplicate `google_sub` cannot be inserted.
* Invalid token is rejected.
* Expired token is rejected.
* Wrong audience/client ID is rejected.

### Frontend Tests

* Login page shows **Continue with Google**.
* Signup page shows **Continue with Google**.
* Button starts the Google login flow.
* Error messages display correctly.
* User is redirected correctly after successful login.

### Integration Tests

* Signup with Google.
* Login with Google.
* Existing email/password user logs in with Google and gets auto-linked.
* Existing Google OAuth-only user attempts local signup and gets rejected.
* Failed Google login does not create a user.
* Google login creates the same type of app session as local login.

### Manual QA

* Test on desktop Chrome, Safari, and Firefox.
* Test on mobile browser.
* Test user cancelling Google login.
* Test staging OAuth credentials.
* Test production OAuth credentials before rollout.
* Test local login still works.
* Test Google login after logout.
* Test duplicate login attempts.

## Acceptance Criteria

* Users can sign up with Google.
* Users can log in with Google.
* Existing users are automatically linked by verified email.
* No duplicate account is created when email already exists.
* Google OAuth-only emails cannot create a separate local account with the same email.
* Existing local email/password login still works.
* Existing session and permission behavior is preserved.
* Google login does not request access to Gmail, Drive, Calendar, or other Google APIs.
* Invalid Google responses are rejected.
* Feature can be disabled without breaking local login.

## Rollout Plan

1. Implement behind a feature flag or config setting.
2. Enable locally.
3. Enable in staging.
4. Test with internal Google accounts.
5. Enable for production.
6. Monitor login failures, duplicate account issues, and signup conversion.
7. Keep local login available during rollout.

## Rollback Plan

* Disable the Google login button.
* Disable the backend Google login route if needed.
* Keep existing `google_oauth` rows in the database.
* Existing local login continues working.
* Google-only users may need support if the feature is disabled for a long period.

## Metrics / Logging

Track:

* Google login started
* Google login succeeded
* Google login failed
* Google signup succeeded
* Google account auto-linked
* Local signup blocked because email is OAuth-only
* Invalid Google response
* Unverified Google email rejected
* Duplicate Google account conflict

Useful logs:

* Provider: `google`
* Result: success/failure
* Failure category
* Whether user was created, linked, or logged in
* User email or internal user ID, depending on logging policy

Do not log raw OAuth tokens.

## Risks

| Risk                                                   | Mitigation                                                  |
| ------------------------------------------------------ | ----------------------------------------------------------- |
| Duplicate accounts                                     | Match by verified email before creating a new user.         |
| Wrong account auto-linked                              | Only auto-link when Google email is verified.               |
| User changes Google email                              | Use `google_sub` as the permanent identity key.             |
| OAuth-only user locked out if Google login is disabled | Keep rollback plan and consider password setup later.       |
| Misconfigured OAuth credentials                        | Use separate staging and production config.                 |
| Security issue in token validation                     | Validate token server-side and use trusted libraries.       |
| Partial database write                                 | Use transaction when creating user and Google OAuth record. |

## Open Questions

* Should Google-only users be allowed to create a password later?
* Should users be able to disconnect Google from account settings?
* If Google is the only login method, should disconnect be blocked?
* Should profile picture from Google be used in the app?
* Should we show a message when Google is auto-linked to an existing account?
* Should admin/support be able to see whether an account is local, Google, or both?
