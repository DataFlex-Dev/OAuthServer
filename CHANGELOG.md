# Changelog

## Table of Contents
- [1.2.0](#120)
- [1.1.3](#113)
- [1.1.2](#112)
- [1.1.0](#110)

With every version, there are some improvements, the improvements are listed below per version number.
Current Version: 1.2.0


## 1.2.0
- Added revoking consent: `cOidcProviderStandard.RevokeUserConsent` removes the consent and stops its tokens and unused authorization codes. The demo has a "Connected apps" view.
- **Security:** fixed `/userinfo` and introspection accepting revoked tokens, and `/userinfo` accepting a refresh token as access token.
- **Security:** the refresh token grant now requires the user to still consent to the granted scopes, and `/userinfo` and introspection require it for access tokens issued without a refresh token.

### Action needed when upgrading
- **Consent is now enforced:** deleting a user's consent stops their refresh tokens. This includes consent cleared as part of the 1.1.3 upgrade. Tokens issued by your own code without saved consent can no longer be refreshed.
- **Custom providers, consent:** `OnGetConsentedScopesByClientId` must return the scopes based on its parameters only. The token and `/userinfo` requests have no logged-in web session.
- **Custom providers, token records:** `OnGetRefreshTokenInfo` and `OnGetRefreshTokenInfoByAccessJti` must fill `sJTI` when they find a record, otherwise its revoked flag is ignored.
- **Custom providers, revoking:** remove the consent, flag the user's refresh tokens for that client as revoked and invalidate their unused authorization codes.


## 1.1.3
- Fixed the refresh token grant not re-checking scopes: the access and ID token are now limited to the originally granted scopes that the client and the user are still allowed to have (and to the requested subset, if any).
- The new refresh token keeps the originally granted scope (RFC 6749 section 6), so a temporarily removed permission or a requested subset no longer narrows later refreshes.
- A refresh is rejected with `invalid_grant` when the client or the user is no longer allowed `offline_access`, and with `invalid_scope` when no requested scope remains.
- The token response of a refresh now contains `scope` when it differs from the originally granted scope, and the request audit logs the issued scopes.
- The hosting web application's silent session refresh (`cOidcSessionManager`) applies the same scope check.
- Added `sScope` to the `tOidcRefreshToken` struct. When calling `GenerateTokensRefreshCode` directly, set it to give the new refresh token a different scope than the access token.
- Fixed rotated refresh tokens starting a new token family, so reuse of an old refresh token did not revoke the newer ones. Tokens rotated before this version keep their separate families.
- Fixed `cOidcSessionManager.UserLogin` passing one argument too many to `GenerateTokens`, so the session key claim and the token lifetime overrides (including the session timeout without "remember me") were not applied as intended.
- Fixed the refresh token lifetime override being applied based on the ID token lifetime.
- **Security:** fixed the authorization endpoint not removing scopes the user is not authorized for. Such scopes ended up in the authorization code and in the issued grant.
- **Security:** fixed the code exchange issuing the full scope of the authorization code when none of its scopes were still allowed. It now returns `invalid_scope`.
- The code exchange also checks the client's scopes, and the refresh token keeps the scope of the authorization code (without `offline_access` when that is no longer allowed).
- Fixed the `IMPLICIT` consent audit entry recording the requested scopes instead of the granted ones. Entries written by earlier versions can list scopes that were never granted.
- Fixed `/userinfo` failing with "attempt to run uncompiled expression" on the `openid` scope check.
- Fixed POST endpoints rejecting `application/x-www-form-urlencoded;charset=UTF-8` with 415.
- Fixed `cOidcSessionManager` not being able to log a user in: the session key was not stored on a first visit, `cOidcProviderStandard` did not return the password hash, and a user without an email address got an empty login name.
- Fixed `cOidcSessionManager.UserLogin` sending `OnValidateToken` to itself, which raised an error and skipped `OnUserAuthentication`.
- Fixed `cOidcSessionManager` not revoking the token family when a used or revoked refresh token is presented.
- **Security:** fixed the loopback redirect URI check removing more than the port, so a URI such as `http://localhost:1@example.com/cb` matched a registered `http://localhost/cb`.
- **Security:** fixed `prompt=select_account` and unknown `prompt` values issuing a code without checking login and consent.
- **Security:** fixed confidential clients being able to skip PKCE by leaving out `code_verifier` after sending a `code_challenge`. A missing `code_challenge_method` now defaults to `plain`, and unknown methods are rejected for all clients.
- **Security:** fixed disabled clients still being able to use the token, introspection and revocation endpoints.

### Action needed when upgrading
- **Roles:** users now only get scopes granted by their roles or a default role, including `openid` and `offline_access`. Before upgrading, check that no client relied on a scope that no role grants.
- **Consent view:** the consent view lives in your application, so updating the library does not fix it. If yours is based on the demo's `OidcConsent.wo`, pass a new, empty array to `OnGetUserAuthorizedScopes`. The event appends to the array, so reusing the client's scope array removes nothing.
- **Stored consent:** consent saved by earlier versions can contain scopes the user was not authorized for, and would be accepted without asking if the user gets them later. Clear the stored user consent so users are asked again.
- **Existing tokens:** refresh tokens issued by earlier versions can contain such scopes too. They are only returned once the user is authorized for them; revoke those tokens if that requires new consent.


## 1.1.2
- Preserve the canonical `.well-known` handler path while normalizing a leading `~/` when generating endpoint URLs.
- Document the IIS root `web.config` adjustment from `.well-known` to `~/.well-known`, retaining the compiler-generated application and object mapping.
- Mark the demo mapping as manual so Studio preserves the IIS-specific path adjustment across recompiles.

## 1.1.0
- Introduced the OAuthServer library as a DataFlex OAuth 2.0 / OpenID Connect authorization server implementation.
- Added the `cOidcKeyStore` architecture for registering multiple key pairs, selecting an active signing key, loading PEM key material from disk, and exposing in-memory JWK/JWKS data.
- Added the provider-centered architecture with `cOidcProvider` as the abstract integration point and `cOidcProviderStandard` as the default database-backed implementation.
- Added a clean separation between key management, provider logic, login UX, consent UX, HTTP protocol handling, and well-known endpoint publishing.
- Added `cOidcHandler` as the main `cWebHttpHandler` for OAuth/OIDC requests.
- Added `cOidcWellKnownHandler` to expose `/.well-known/openid-configuration` and `/.well-known/jwks.json`.
- Added support for the authorization endpoint, token endpoint, userinfo endpoint, revocation endpoint, and introspection endpoint.
- Added support for the Authorization Code flow.
- Added PKCE support for public clients and optional PKCE support for confidential clients.
- Added support for refresh tokens through the `offline_access` scope.
- Added support for the `client_credentials` grant for confidential clients.
- Added consent handling with a dedicated consent view and persistence hooks in the provider.
- Added login flow integration with a dedicated login view and continue URL handling back into the authorize endpoint.
- Added token generation through the provider so the handler does not need direct access to the key store.
- Added ID token, access token, and refresh token generation with scope-based claim filtering.
- Added scope-to-claim mapping through provider events and structs.
- Added `cOidcClaimResolver` so developers can resolve custom claims from any application-specific data source.
- Added standard claim fallback resolution based on `OnGetUserInfo` and client metadata.
- Added JWT validation through the provider/JWT layer, including issuer and expiration checks.
- Added refresh token state persistence, reuse detection, single-token revocation, and family revocation support in the standard provider.
- Added request audit logging and consent audit logging hooks to the provider architecture.
- Added default plug-and-play objects for the key store, provider, handler, and well-known handler.
- Added `cOidcSessionManager` integration for the hosting web application, including access token validation, silent refresh behavior, cookie-based token storage, and session binding through a custom claim.
- Added OpenID discovery metadata generation based on the configured provider and handler.
- Added support for the standard scopes `openid`, `profile`, `email`, `address`, `phone`, and `offline_access`.
- Added compatibility targeting for DataFlex 26.0, with earlier versions down to 23.0 expected to be possible but not treated as the primary supported target.
