<!--
   Copyright 2026 UCP Authors

   Licensed under the Apache License, Version 2.0 (the "License");
   you may not use this file except in compliance with the License.
   You may obtain a copy of the License at

       http://www.apache.org/licenses/LICENSE-2.0

   Unless required by applicable law or agreed to in writing, software
   distributed under the License is distributed on an "AS IS" BASIS,
   WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
   See the License for the specific language governing permissions and
   limitations under the License.
-->

# Identity Linking Capability

* **Capability Name:** `dev.ucp.common.identity_linking`
* **Schema:** `https://ucp.dev/schemas/common/identity_linking.json`

## Overview

The Identity Linking capability enables a **platform** to obtain authorization
to perform actions on behalf of a **buyer** on a **business**'s (relying
party) site.

This linkage is foundational for buyer-authenticated commerce experiences:
accessing loyalty benefits, personalized offers, saved addresses, wishlists,
and order history. Capabilities without identity linking still operate at
public or agent-authenticated access levels — identity linking upgrades the
experience, it does not gate it.

**This specification uses
[OAuth 2.0](https://datatracker.ietf.org/doc/html/rfc6749){ target="_blank" }**
as the authentication mechanism. When a buyer's identity has already been
established with an external identity provider, this specification uses the
[OAuth Identity and Authorization Chaining](https://datatracker.ietf.org/doc/html/draft-ietf-oauth-identity-chaining-08){ target="_blank" }
pattern to propagate that identity across trust boundaries — enabling a
platform to obtain business-issued tokens without a new browser-based OAuth
flow.

### Participants

| UCP Role | Identity Role | Description |
| :------- | :------------ | :---------- |
| **Identity Provider (IdP)** | Identity Provider | Authenticates buyers and issues tokens. May be the business itself or an external service. |
| **Business** | Relying Party (RP) | Validates IdP assertions and issues its own tokens to authorize buyer operations. |
| **Platform** | User Agent | Trusted intermediary that mediates IdP selection, account linking, and per-business consent on behalf of the buyer. |
| **Buyer** | Resource Owner | The person whose identity is being linked. Grants explicit consent during the OAuth authorization flow. |

### Access Levels

Identity linking upgrades capabilities to buyer-authenticated access.
Capabilities are **never** excluded from negotiation based on the presence or
absence of identity linking.

| Level | Authentication | Example |
| :---- | :------------- | :------ |
| **Public** | None | Browse a public catalog |
| **Agent-authenticated** | Platform credentials (`client_id` / `client_secret`) | Guest checkout, create a cart |
| **Buyer-authenticated** | Platform credentials + buyer identity token | Saved addresses, full order history, personalized pricing |

## General Guidelines

### For Platforms

* **MUST** authenticate using `client_id` and `client_secret`
    ([RFC 6749 §2.3.1](https://datatracker.ietf.org/doc/html/rfc6749#section-2.3.1){ target="_blank" })
    via HTTP Basic Authentication
    ([RFC 7617](https://datatracker.ietf.org/doc/html/rfc7617){ target="_blank" })
    when exchanging authorization codes for tokens.
* **MUST** include buyer identity tokens in the HTTP `Authorization` header
    using the Bearer scheme: `Authorization: Bearer <access_token>`.
* **MUST** implement the OAuth 2.0 Authorization Code flow
    ([RFC 6749 §4.1](https://datatracker.ietf.org/doc/html/rfc6749#section-4.1){ target="_blank" })
    as the account linking mechanism.
* **MUST** use PKCE
    ([RFC 7636](https://datatracker.ietf.org/doc/html/rfc7636){ target="_blank" })
    with `code_challenge_method=S256` for all authorization code exchanges.
* **MUST** validate the `iss` parameter in the authorization response
    ([RFC 9207](https://datatracker.ietf.org/doc/html/rfc9207){ target="_blank" })
    to prevent Mix-Up Attacks. If `iss` is present and does not match the
    authorization server's issuer URI (as declared in its RFC 8414 metadata),
    the platform **MUST** abort and discard the authorization response.
* **SHOULD** include a unique, unguessable `state` parameter in the
    authorization request to prevent CSRF
    ([RFC 6749 §10.12](https://datatracker.ietf.org/doc/html/rfc6749#section-10.12){ target="_blank" }).
* When `config.providers` is present in the business's identity linking
    capability, the platform **SHOULD** select a provider it supports from
    the business's advertised list (see
    [Identity Providers](#identity-providers)).
* Before initiating identity chaining with a business, the platform
    **SHOULD** offer the buyer a choice of available identity providers and
    indicate that the selected provider's identity will be shared with the
    business.
* Revocation and security events:
    * **MUST** call the business's token revocation endpoint
        ([RFC 7009](https://datatracker.ietf.org/doc/html/rfc7009){ target="_blank" })
        when a buyer initiates an unlink action on the platform side.
    * **SHOULD** revoke tokens at both layers when a buyer initiates an
        unlink action (see [Token Lifecycle](#token-lifecycle)).
    * **SHOULD** support
        [OpenID RISC Profile 1.0](https://openid.net/specs/openid-risc-1_0-final.html){ target="_blank" }
        to handle asynchronous account updates and cross-account protection
        events initiated by the business.

### For Businesses

* **MUST** implement OAuth 2.0
    ([RFC 6749](https://datatracker.ietf.org/doc/html/rfc6749){ target="_blank" }).
* **MUST** publish authorization server metadata via
    [RFC 8414](https://datatracker.ietf.org/doc/html/rfc8414){ target="_blank" }
    at `/.well-known/oauth-authorization-server`. When the business delegates
    authentication to an external identity provider, the IdP's `auth_url`
    serves as the base for RFC 8414 discovery instead.
* **MUST** populate `scopes_supported` in RFC 8414 metadata to allow platforms
    to detect scope mismatches before initiating an authorization flow.
* **MUST** return the `iss` parameter in the authorization response
    ([RFC 9207](https://datatracker.ietf.org/doc/html/rfc9207){ target="_blank" }).
* **MUST** enforce PKCE
    ([RFC 7636](https://datatracker.ietf.org/doc/html/rfc7636){ target="_blank" })
    validation at the token endpoint for all authorization code exchanges.
    Requests without a valid `code_verifier` **MUST** be rejected.
* **MUST** enforce exact string matching for the `redirect_uri` parameter
    during authorization requests to prevent open redirects and token theft.
    The `redirect_uri` in the token request **MUST** be identical to the one
    in the authorization request.
* **MUST** enforce client authentication at the token endpoint.
* **MUST** implement token revocation
    ([RFC 7009](https://datatracker.ietf.org/doc/html/rfc7009){ target="_blank" }).
    Revoking a `refresh_token` **MUST** also immediately invalidate all
    `access_token`s issued from it.
* **MUST** support revocation requests authenticated with the same client
    credentials used at the token endpoint.
* **MAY** declare trusted identity providers in `config.providers`
    (see [Identity Providers](#identity-providers)).
* Businesses **MUST** only list identity providers they explicitly trust.
* When the business lists external identity providers in `config.providers`,
    the business **MUST** support the JWT bearer assertion grant type
    ([RFC 7523](https://datatracker.ietf.org/doc/html/rfc7523){ target="_blank" })
    at its token endpoint to accept JWT authorization grants from trusted IdPs.
    The business **MUST** include
    `urn:ietf:params:oauth:grant-type:jwt-bearer` in
    `grant_types_supported` in its
    [RFC 8414](https://datatracker.ietf.org/doc/html/rfc8414){ target="_blank" } metadata.
* **SHOULD** provide an account creation flow if the buyer does not already have
    an account, or return a `continue_url` in an `identity_required` error
    response (see [Error Handling](#error-handling)) pointing to an onboarding
    flow.
* **MUST** support standard UCP scopes as defined in the
    [Scopes](#scopes) section.
* **SHOULD** implement
    [RFC 9728](https://datatracker.ietf.org/doc/html/rfc9728/){ target="_blank" }
    (HTTP Resource Metadata) to allow platforms to discover the authorization
    server associated with specific resources.
* **SHOULD** support
    [OpenID RISC Profile 1.0](https://openid.net/specs/openid-risc-1_0-final.html){ target="_blank" }
    to signal revocation and account state changes to platforms.

## Discovery

Platforms resolve business authorization server metadata using the following
**strict two-tier hierarchy**. The issuer URI used as the discovery base is
the business's domain as declared in its UCP profile.

1. **RFC 8414 (Primary):** Fetch
   `{business-domain}/.well-known/oauth-authorization-server`.
    * `2xx` response: use this metadata. Discovery complete.
    * `404 Not Found`: proceed to step 2.
    * Any other non-2xx response, network error, or timeout: **MUST** abort.
      **MUST NOT** proceed to step 2.

2. **OIDC Discovery (Fallback):** Fetch
   `{business-domain}/.well-known/openid-configuration`.
    * `2xx` response: use this metadata. Discovery complete.
    * Any non-2xx response, network error, or timeout: **MUST** abort the
      identity linking process.

Platforms **MUST NOT** silently fall through on any error other than `404` in
step 1. This prevents partial or undefined behavior when a server is
misconfigured or temporarily unavailable.

The `issuer` value in the discovered metadata **MUST** match the discovery
base URI exactly (per
[RFC 8414 §3.3](https://datatracker.ietf.org/doc/html/rfc8414#section-3.3){ target="_blank" }).
Platforms **MUST NOT** normalize (e.g., strip trailing slashes) before
comparison — the value must be a byte-for-byte match.

## Account Linking Flow

Identity linking uses the OAuth 2.0 Authorization Code flow with PKCE.

```text
Platform                              Business AS
   |                                       |
   |-- (1) Discover metadata via RFC 8414 -->|
   |<-- authorization_endpoint, token_endpoint, scopes_supported --|
   |                                       |
   |-- (2) Authorization Request --------->|
   |       response_type=code              |
   |       client_id, redirect_uri         |
   |       scope=<derived scope set>       |
   |       code_challenge (S256)           |
   |       state                           |
   |                                       |
   |       [buyer authenticates and        |
   |        grants consent at business]    |
   |                                       |
   |<-- (3) Authorization Response --------|
   |       code, state, iss                |
   |                                       |
   |  Validate: state matches, iss matches |
   |  discovered issuer URI                |
   |                                       |
   |-- (4) Token Request ----------------->|
   |       grant_type=authorization_code   |
   |       code, redirect_uri              |
   |       code_verifier                   |
   |       client_id (Basic Auth)          |
   |                                       |
   |<-- (5) Token Response ----------------|
   |       access_token, refresh_token     |
   |       token_type=Bearer, scope        |
```

**Step 2 — Scope set:** Platforms derive the authorization scope set from the
business's `config.capabilities` map (see
[Scope Derivation](#scope-derivation)).
Platforms **MUST** request only the derived scope set — not a superset.

**Step 3 — Validation:** The platform **MUST** verify that the `state`
parameter matches the value sent in step 2, and that the `iss` parameter
(if present) matches the authorization server's `issuer` URI from discovered
metadata. If either check fails, the platform **MUST** discard the
authorization response.

**Step 4 — PKCE:** The `code_verifier` **MUST** correspond to the
`code_challenge` sent in step 2. Businesses **MUST** reject token requests
where `code_verifier` is absent or does not verify against the stored
`code_challenge`.

## Identity Providers

Businesses **MAY** declare trusted identity providers in the `config.providers`
map of their `dev.ucp.common.identity_linking` capability entry. Each provider
is keyed by a reverse-domain identifier and specifies an `auth_url` for
OAuth 2.0 discovery.

When `config.providers` is absent, platforms fall back to
[RFC 8414](https://datatracker.ietf.org/doc/html/rfc8414){ target="_blank" } discovery on the
business domain — preserving the baseline behavior described above.

### Provider Configuration

Each provider entry uses OAuth 2.0 with
[RFC 8414](https://datatracker.ietf.org/doc/html/rfc8414){ target="_blank" } discovery. The only
required field is the discovery base URL:

| Field | Type | Required | Description |
| :---- | :--- | :------- | :---------- |
| `auth_url` | string (URI) | Yes | Base URL for authorization server metadata discovery. |

Platforms **MUST** discover authorization server metadata from `auth_url`
using the following resolution hierarchy:

1. **RFC 8414 (Primary)**: Append `/.well-known/oauth-authorization-server` to
   `auth_url` and fetch. If the response is `2xx`, use this metadata. If the
   response is `404 Not Found`, proceed to step 2. For any other non-2xx
   response or network error, the platform **MUST** abort — **MUST NOT**
   proceed to the fallback.
2. **OIDC Discovery (Fallback)**: Append `/.well-known/openid-configuration`
   to `auth_url` and fetch. If the response is `2xx`, use this metadata. For
   any non-2xx response or network error, the platform **MUST** abort the
   account linking process.

### Provider Discovery

The platform reads the business's `config.providers` map from the
`dev.ucp.common.identity_linking` capability entry. The platform selects a
provider it can perform account linking with (or already holds a token for).

A business **MAY** list itself as a provider entry. This represents
business-hosted OAuth using the same discovery mechanism as external providers.
When the platform selects a self-listed provider (i.e., the provider's
`auth_url` resolves to the business's own authorization server), the platform
uses the standard Authorization Code flow described in
[Account Linking Flow](#account-linking-flow) — the
[Accelerated IdP Flow](#accelerated-idp-flow) is not needed because the
business is both the identity provider and the relying party.

### Business Profile Example

```json
{
  "ucp": {
    "version": "2026-01-11",
    "capabilities": {
      "dev.ucp.common.identity_linking": [{
        "version": "2026-01-11",
        "spec": "https://ucp.dev/specification/identity-linking",
        "schema": "https://ucp.dev/schemas/common/identity_linking.json",
        "config": {
          "providers": {
            "app.example.login": {
              "auth_url": "https://accounts.example-login.app/"
            },
            "com.example.merchant": {
              "auth_url": "https://merchant.example.com/"
            }
          },
          "capabilities": {
            "dev.ucp.shopping.checkout": {},
            "dev.ucp.shopping.order": {
              "auth_required": true,
              "scopes": ["read", "manage"]
            }
          }
        }
      }]
    }
  }
}
```

In this example, the business trusts `app.example.login` as an external IdP
and also lists itself (`com.example.merchant`) as a provider for
business-hosted OAuth. Checkout has buyer-scoped features (saved addresses,
loyalty) but works without auth (guest checkout). Order requires buyer auth
and offers fine-grained sub-scopes (`read`, `manage`).

## Account Linking

Account linking is the initial OAuth flow between the platform and an identity
provider. This is a one-time operation per IdP — once complete, the token is
reusable across businesses that trust the same provider.

### Flow

1. Platform discovers `config.providers` in the business's identity linking
   capability.
2. Platform selects a provider it supports from the business's list.
3. If the platform holds no token for the selected provider, it initiates
   account linking with the preferred provider:
    * Performs [RFC 8414](https://datatracker.ietf.org/doc/html/rfc8414){ target="_blank" }
      discovery against the provider's `auth_url`.
    * Selects a grant type from the IdP's `grant_types_supported` metadata
      and executes the corresponding OAuth 2.0 flow against the discovered
      endpoints.
    * Stores the resulting access token and refresh token.

Account linking follows the OAuth mechanics described in the
[General Guidelines](#general-guidelines) — the only difference is the
authorization server is the IdP (discovered from `auth_url`), not the
business's own domain. Platforms **MAY** support additional grant types
advertised by the IdP, such as streamlined linking extensions for
server-to-server token exchange.

### Headless and Agentic Contexts

Identity providers **SHOULD** support the device authorization grant
([RFC 8628](https://datatracker.ietf.org/doc/html/rfc8628){ target="_blank" })
for platforms operating in contexts where browser redirect is impractical
(e.g., CLI agents, voice assistants). The provider advertises support via the
`grant_types_supported` field in its
[RFC 8414](https://datatracker.ietf.org/doc/html/rfc8414){ target="_blank" } metadata.

## Accelerated IdP Flow

After account linking, the platform holds a valid IdP token. When the platform
encounters a new business that trusts the same IdP, the platform chains the
buyer's identity across trust domains: it obtains a **JWT authorization
grant** from the IdP and presents it to the business's token endpoint. The
business validates the grant and issues its own access token — no browser
redirect required.

This flow implements the identity and authorization chaining pattern described
in
[draft-ietf-oauth-identity-chaining](https://datatracker.ietf.org/doc/html/draft-ietf-oauth-identity-chaining-08){ target="_blank" }.

### Flow

1. Platform discovers `config.providers` in the business's identity linking
   capability.
2. Platform selects a provider it supports and already holds a valid token for.
3. Platform requests a JWT authorization grant from the IdP via token exchange
   ([RFC 8693](https://datatracker.ietf.org/doc/html/rfc8693){ target="_blank" }) at the IdP's
   token endpoint:
    * `grant_type`: `urn:ietf:params:oauth:grant-type:token-exchange`
    * `subject_token`: the platform's existing IdP access token
    * `subject_token_type`: `urn:ietf:params:oauth:token-type:access_token`
    * `resource`: the business's authorization server issuer URI (per
      [draft-ietf-oauth-identity-chaining §3.1](https://datatracker.ietf.org/doc/html/draft-ietf-oauth-identity-chaining-08#section-3.1){ target="_blank" }).
      Platforms **MUST** use the `resource` parameter to identify the target
      business. The IdP maps this value to the `aud` claim in the resulting
      JWT authorization grant. Note: the chaining draft permits `audience` as
      an alternative, but this specification requires `resource` because the
      target is a concrete URI — not a logical audience identifier.
    * `requested_token_type`: `urn:ietf:params:oauth:token-type:jwt`
4. The IdP validates the subject token, verifies the platform is authorized
   to request a grant for the target business, and returns a short-lived JWT
   authorization grant with `issued_token_type` set to
   `urn:ietf:params:oauth:token-type:jwt`.
5. Platform presents the JWT authorization grant to the business's token
   endpoint using the JWT bearer assertion grant
   ([RFC 7523](https://datatracker.ietf.org/doc/html/rfc7523){ target="_blank" }):
    * `grant_type`: `urn:ietf:params:oauth:grant-type:jwt-bearer`
    * `assertion`: the JWT authorization grant
    * `scope`: the derived scope set from
      [Scope Derivation](#scope-derivation) (e.g.,
      `dev.ucp.shopping.checkout`)
6. The business's authorization server validates the JWT authorization grant,
   resolves the buyer identity, and issues an access token under its own
   authority.
7. Platform uses the business-issued access token for subsequent API calls
   via the `Authorization: Bearer <access_token>` header.

The platform **MUST NOT** present a raw IdP token directly to a business.
Identity chaining ensures each business issues tokens under its own authority
with the correct audience binding and scope policy.

### JWT Authorization Grant

The **JWT authorization grant** is a signed JWT
([RFC 7519](https://datatracker.ietf.org/doc/html/rfc7519){ target="_blank" }) issued by the
IdP that asserts the buyer's identity for use with a specific business. It is
not an access token — it is a short-lived credential the platform presents to
the business's authorization server to obtain one.

The JWT authorization grant **MUST** contain at minimum:

| Claim | Description |
| :---- | :---------- |
| `iss` | The IdP's issuer identifier. |
| `sub` | The buyer's identifier at the IdP. |
| `aud` | The business's authorization server issuer URI. **MUST** be restricted to a single authorization server. |
| `exp` | Expiration time. **SHOULD** be no more than 60 seconds after `iat`. |
| `iat` | Time at which the JWT was issued. |
| `jti` | Unique token identifier for replay protection. |

The IdP **MAY** include additional claims to convey authorization context,
consent records, or other information relevant to the business's token
issuance policy.

### Business Token Issuance

Upon receiving a JWT authorization grant at its token endpoint, the
business's authorization server **MUST**:

1. Validate the JWT per
   [RFC 7523 Section 3](https://datatracker.ietf.org/doc/html/rfc7523#section-3){ target="_blank" }.
2. Verify the `iss` claim identifies a provider listed in the business's
   `config.providers`.
3. Verify the `aud` claim matches the business's own authorization server
   issuer URI.
4. Verify the JWT signature using the IdP's published JWKS (`jwks_uri`).
   If the JWKS cannot be retrieved, the business **MUST** fail closed and
   reject the grant.
5. Resolve the buyer identity from the `sub` claim.
    * If the buyer has an existing account, proceed to step 6.
    * If the buyer does not have an existing account, the business **MAY**
      provision one automatically. If the business requires buyer
      interaction (e.g., terms acceptance, onboarding), it **MUST** return
      a UCP error response with a `continue_url` where the buyer can
      complete the process. After the buyer completes onboarding, the
      platform retries the grant presentation.
6. Issue an access token scoped to the requested UCP scopes.

The business **MUST** reject grants that are expired, malformed, or
previously used.

The business **MAY** perform **claims transcription** — mapping the IdP's
subject identifier to a local buyer identifier, adjusting scopes, or applying
data minimization — during token issuance. The semantics of shared claims
(e.g., how `sub` maps to a local buyer identity) are established
out-of-band between the IdP and the business when the trust relationship is
configured. This specification does not prescribe the mechanism for that
agreement.

### Chaining Error Handling

When validation fails at the business's token endpoint, the business
**MUST** return a standard OAuth error response
([RFC 6749 Section 5.2](https://datatracker.ietf.org/doc/html/rfc6749#section-5.2){ target="_blank" }).
The following table maps validation failures to error responses:

| Condition | Error | HTTP Status | Description |
| :-------- | :---- | :---------- | :---------- |
| JWT from untrusted IdP | `invalid_grant` | 400 | The `iss` claim does not match any provider in `config.providers`. |
| Audience mismatch | `invalid_grant` | 400 | The `aud` claim does not match the business's issuer URI. |
| JWT expired | `invalid_grant` | 400 | The `exp` claim indicates the grant has expired. |
| JWT signature invalid | `invalid_grant` | 400 | Signature verification against the IdP's JWKS failed. |
| JWT previously used | `invalid_grant` | 400 | The `jti` has already been consumed (replay). |
| IdP JWKS unreachable | `server_error` | 500 | Business could not retrieve the IdP's JWKS. Business **MUST** fail closed. |
| Unsupported scope | `invalid_scope` | 400 | Requested scope is not recognized or not permitted. |

When account linking fails at the IdP (standard OAuth flow), the platform
receives standard OAuth errors. If the buyer declines consent, the IdP
returns `access_denied`. The platform **SHOULD** offer alternative providers
or fall back to direct business-hosted OAuth.

### Buyer Awareness

When multiple identity providers are available, the platform **SHOULD** offer
the buyer a choice of providers. Before initiating identity chaining, the
platform **SHOULD** inform the buyer which business will receive their
identity. The mechanism varies by platform modality and is not prescribed
by this specification. Consent enforcement is the responsibility of the
IdP's token exchange policy — the IdP **MUST NOT** issue JWT authorization
grants for businesses the buyer has not authorized.

### Token Lifecycle

Identity chaining produces two independent token lifecycles. Each layer is
managed through its own OAuth endpoints, and revocation at one layer does not
automatically propagate to the other.

**Business-issued tokens.** Access tokens issued by the business follow the
business's token lifecycle. Businesses **SHOULD NOT** issue refresh tokens
in response to a JWT bearer assertion grant — doing so creates credentials
that outlive the IdP session, allowing continued access after the buyer
revokes the IdP relationship
([draft-ietf-oauth-identity-chaining §5.4](https://datatracker.ietf.org/doc/html/draft-ietf-oauth-identity-chaining-08#section-5.4){ target="_blank" }).
When the business-issued access token expires, the platform **SHOULD**
obtain a new JWT authorization grant from the IdP and re-present it to the
business. Platforms **MUST** direct revocation requests
([RFC 7009](https://datatracker.ietf.org/doc/html/rfc7009){ target="_blank" }) to the
business's endpoints as discovered via
[RFC 8414](https://datatracker.ietf.org/doc/html/rfc8414){ target="_blank" }.

**IdP tokens.** Tokens obtained during account linking follow the IdP's
token lifecycle. Platforms **MUST** direct revocation of IdP tokens to the
IdP's revocation endpoint as discovered via
[RFC 8414](https://datatracker.ietf.org/doc/html/rfc8414){ target="_blank" }.

Revoking an IdP token prevents the platform from obtaining **new** JWT
authorization grants, but does not retroactively invalidate business-issued
tokens already in circulation. Conversely, revoking a business-issued token
terminates access to that business but does not affect the platform's IdP
token or tokens issued by other businesses.

When the buyer initiates an unlink action:

* The platform **SHOULD** revoke both the IdP token (at the IdP's revocation
    endpoint) and the business-issued token (at the business's revocation
    endpoint).
* The business **MAY** independently revoke tokens it has issued — for
    example, in response to a fraud signal or account closure — without
    coordinating with the IdP.
* The IdP **MAY** independently revoke the platform's token — for example,
    when the buyer's IdP account is suspended — without coordinating with
    individual businesses.

## IdP Requirements

Identity providers listed in `config.providers` **MUST** publish
authorization server metadata via
[RFC 8414](https://datatracker.ietf.org/doc/html/rfc8414){ target="_blank" }
(`/.well-known/oauth-authorization-server`) or OpenID Connect Discovery
(`/.well-known/openid-configuration`). The metadata **MUST** include, beyond
the fields the respective specification already requires:

* `revocation_endpoint` — required to support token revocation per the
    [Token Lifecycle](#token-lifecycle) section.
* `jwks_uri` — required so businesses can verify the signature on JWT
    authorization grants issued by the IdP.
* `urn:ietf:params:oauth:grant-type:token-exchange` in
    `grant_types_supported` — required to enable the
    [Accelerated IdP Flow](#accelerated-idp-flow).

When processing token exchange requests for JWT authorization grants, the
IdP **MUST**:

* Authenticate the platform and verify it is authorized to present the
    subject token
    ([RFC 8693 Section 2.1](https://datatracker.ietf.org/doc/html/rfc8693#section-2.1){ target="_blank" }).
* Verify the target business (identified by the `resource` parameter) is a
    known relying party. The IdP **MUST** reject requests where the target
    business is unknown or not permitted by policy
    ([RFC 8693 Section 2.2.2](https://datatracker.ietf.org/doc/html/rfc8693#section-2.2.2){ target="_blank" }).
* Issue a JWT authorization grant conforming to the
    [JWT authorization grant](#jwt-authorization-grant) requirements.
* Return `issued_token_type` as `urn:ietf:params:oauth:token-type:jwt` in
    the token exchange response.

## Scopes

Scopes define the permissions an identified buyer grants to a platform for a
given capability. Whether a capability requires buyer authentication — and what
scopes govern buyer-scoped access — is a **business decision** declared in the
identity linking capability config. The same capability may require buyer auth
at one business and serve public requests at another.

### Scope Naming

Scope tokens use the **capability name** directly as the scope identifier,
reusing UCP's existing reverse-DNS naming for global uniqueness and eliminating
a separate scope namespace:

* **Coarse-grained** (no sub-scopes): the capability name is the scope.
  Example: `dev.ucp.shopping.checkout`
* **Fine-grained** (sub-scopes): the capability name with a colon-separated
  operation group. Example: `dev.ucp.shopping.order:read`,
  `dev.ucp.shopping.order:manage`

Sub-scope names are defined by each capability's own specification as named
**operation groups** — logical groupings of operations (e.g., `read` = Get /
List, `manage` = Cancel / Return). Each capability defines its own operation
group names. Sub-scope tokens **MUST** match the pattern `^[a-z][a-z0-9_]*$`.

Third-party capabilities follow the same convention using their own reverse-DNS
name: `com.example.loyalty:points`.

### Capability Scope Configuration

Businesses declare per-capability identity requirements in
`config.capabilities` of their `dev.ucp.common.identity_linking` entry:

| Field | Type | Default | Description |
| :---- | :--- | :------ | :---------- |
| *(entry absent)* | — | — | No buyer-scoped features. Capability operates at public or agent-authenticated access only. |
| `auth_required` | boolean | `false` | When `true`, business returns `identity_required` for requests without a buyer identity token. When `false`, buyer identity upgrades the experience. |
| `scopes` | string[] | *(absent)* | Sub-scope operation groups offered by this capability. When absent, the capability name is the scope. |

### Scope Derivation

Platforms derive the authorization scope set from the business's identity
linking config before initiating the account linking flow:

1. Read `config.capabilities` from the business's
   `dev.ucp.common.identity_linking` capability entry.
2. Intersect the map keys with the negotiated capability set — ignore entries
   for capabilities not present in the intersection.
3. For each remaining entry: if `scopes` is present, expand each sub-scope to
   `<capability-name>:<sub-scope>`; if absent, use the capability name alone.
4. The union of all expanded scope tokens is the authorization scope set.

If the derived scope set is empty (no capabilities in the intersection appear
in `config.capabilities`), the platform **SHOULD** skip the identity linking
flow — there are no buyer-scoped features to authorize for this business.

### Scopes and External Identity Providers

When a buyer's identity is established through an external IdP via the
[Accelerated IdP Flow](#accelerated-idp-flow), UCP scopes are requested from
the **business's** token endpoint during grant presentation — not from the
IdP during account linking.

IdP tokens carry IdP-defined scopes that authorize the platform to perform
token exchange. Businesses **MUST** include UCP scopes in their
`scopes_supported`
([RFC 8414](https://datatracker.ietf.org/doc/html/rfc8414){ target="_blank" }) metadata and
issue access tokens carrying the granted UCP scopes.

### Consent Presentation

Consent screens are rendered by the authorization server (business or IdP).
This specification does not define scope description strings — the
authorization server is responsible for presenting human-readable consent text
for the scopes it supports. Consent screens **SHOULD** group scopes by
capability rather than listing individual operations: for example, "Allow
[platform] to view your order history".

## Error Handling

### `identity_required`

When a capability is configured with `auth_required: true` and a request arrives
without a valid buyer identity token, the business **MUST** return a UCP error
response containing a message with `code: "identity_required"`.

The business **MAY** include a `continue_url` in the response body, pointing to
a URL where the buyer can complete account creation or onboarding (e.g., terms
acceptance). After the buyer completes the onboarding flow, the platform retries
account linking.

```json
{
  "messages": [
    {
      "type": "error",
      "code": "identity_required",
      "content": "Buyer identity is required to access order history.",
      "severity": "requires_buyer_review"
    }
  ],
  "continue_url": "https://merchant.example.com/onboarding?return_to=..."
}
```

## Security Considerations

* **PKCE.** PKCE (`S256`) is REQUIRED for all authorization code flows.
  Plain PKCE (`plain`) **MUST NOT** be used. Businesses **MUST** reject
  authorization code exchanges without a valid `code_verifier`.
* **Mix-Up Attack prevention.** Platforms **MUST** validate the `iss`
  parameter in the authorization response (RFC 9207). Businesses **MUST**
  return `iss` in every authorization response. Without `iss` validation,
  an attacker that controls one authorization server can redirect a
  victim's authorization code to a different server.
* **`redirect_uri` exactness.** Businesses **MUST** enforce exact string
  matching for `redirect_uri`. Partial-match or prefix-match implementations
  are a common source of open redirect and token theft vulnerabilities.
* **`issuer` exactness.** The `issuer` value in RFC 8414 metadata and the
  `iss` parameter in authorization responses **MUST** be identical
  (byte-for-byte). Platforms **MUST NOT** normalize before comparison.
  Normalization (e.g., stripping trailing slashes) is a known source of
  `iss` validation bypass.
* **Transport security.** All communication between platform, business, and
  IdP **MUST** use HTTPS with a minimum of TLS 1.2
  ([RFC 6749 §1.6](https://datatracker.ietf.org/doc/html/rfc6749#section-1.6){ target="_blank" }).
* **`scopes_supported`.** Businesses **MUST** populate `scopes_supported` in
  RFC 8414 metadata. Platforms **SHOULD** verify that the derived scope set is
  a subset of `scopes_supported` before initiating the authorization flow, to
  fail fast on scope mismatches rather than at the consent screen.
* **Token revocation.** Platforms **MUST** revoke buyer identity tokens at the
  business's revocation endpoint (RFC 7009) when a buyer unlinks their account.
  Businesses **MUST** reject subsequent requests that present revoked tokens.
* **Token scope.** IdP tokens **MUST NOT** be assumed to carry broader
  permissions than those granted during account linking consent.
* **Auth URL validation.** Platforms **SHOULD** verify that `auth_url` serves
  valid [RFC 8414](https://datatracker.ietf.org/doc/html/rfc8414){ target="_blank" } metadata
  before initiating account linking.
* **JWT grant lifetime.** JWT authorization grants **MUST** be short-lived.
  The `exp` claim **SHOULD** be no more than 60 seconds after `iat`. Short
  lifetimes limit the window for grant theft and replay.
* **JWT grant single use.** Businesses **SHOULD** enforce single-use JWT
  authorization grants by tracking the `jti` claim within the grant's
  validity window.
* **Grant replay.** Businesses **MUST NOT** store or forward JWT
  authorization grants received from platforms.

## Future Extensibility

The schema and protocol are designed to accommodate additional authentication
patterns as non-breaking extensions in future versions:

### Multi-Mechanism Negotiation (`config.mechanisms`)

A future version will allow businesses to declare support for non-OAuth
authentication mechanisms (e.g., wallet attestation, verifiable credentials)
via a `config.mechanisms` array. Each entry will carry a `type` discriminator
and mechanism-specific fields. Platforms will select the first entry whose
`type` they support, using business-preference ordering — analogous to TLS
cipher suite negotiation.

When `config.mechanisms` is present, platforms use the mechanism selection
algorithm defined in that version. When absent (as in the current version),
platforms **MUST** treat OAuth 2.0 as the implicit mechanism.

**Forward-compatibility rule for platforms:** When `config` contains fields
not defined in this version of the spec (`mechanisms` or any other future
field), platforms **MUST** ignore those fields and proceed using OAuth 2.0
with RFC 8414 discovery on the business domain, as defined here. This ensures
current platform implementations remain valid as the spec evolves.

## Examples

### Authorization Server Metadata

Example metadata hosted at `/.well-known/oauth-authorization-server` per
[RFC 8414](https://datatracker.ietf.org/doc/html/rfc8414){ target="_blank" }:

```json
{
  "issuer": "https://merchant.example.com",
  "authorization_endpoint": "https://merchant.example.com/oauth2/authorize",
  "token_endpoint": "https://merchant.example.com/oauth2/token",
  "revocation_endpoint": "https://merchant.example.com/oauth2/revoke",
  "jwks_uri": "https://merchant.example.com/oauth2/jwks",
  "scopes_supported": [
    "dev.ucp.shopping.checkout",
    "dev.ucp.shopping.order:read",
    "dev.ucp.shopping.order:manage"
  ],
  "response_types_supported": ["code"],
  "grant_types_supported": [
    "authorization_code",
    "refresh_token",
    "urn:ietf:params:oauth:grant-type:jwt-bearer"
  ],
  "code_challenge_methods_supported": ["S256"],
  "token_endpoint_auth_methods_supported": ["client_secret_basic"],
  "authorization_response_iss_parameter_supported": true,
  "service_documentation": "https://merchant.example.com/docs/oauth2"
}
```

Note: `authorization_response_iss_parameter_supported: true` advertises
RFC 9207 support. `code_challenge_methods_supported: ["S256"]` signals PKCE.
Both **MUST** be present in UCP-compliant metadata. The
`urn:ietf:params:oauth:grant-type:jwt-bearer` grant type indicates the
business accepts JWT authorization grants from trusted identity providers via
the [Accelerated IdP Flow](#accelerated-idp-flow).

### Business Profile (`/.well-known/ucp`)

A business that requires buyer identity for order management but serves
checkout without it:

```json
{
  "ucp": {
    "capabilities": {
      "dev.ucp.common.identity_linking": [{
        "version": "Working Draft",
        "spec": "https://ucp.dev/specification/identity-linking",
        "schema": "https://ucp.dev/schemas/common/identity_linking.json",
        "config": {
          "providers": {
            "app.example.login": {
              "auth_url": "https://accounts.example-login.app/"
            },
            "com.example.merchant": {
              "auth_url": "https://merchant.example.com/"
            }
          },
          "capabilities": {
            "dev.ucp.shopping.checkout": {},
            "dev.ucp.shopping.order": {
              "auth_required": true,
              "scopes": ["read", "manage"]
            }
          }
        }
      }]
    }
  }
}
```

**Reading this config:**

* `dev.ucp.shopping.checkout`: present in the map, no `auth_required` flag
  (defaults to `false`) — buyer identity upgrades the experience
  (e.g., pre-filled address) but is not required. Scope token: `dev.ucp.shopping.checkout`.
* `dev.ucp.shopping.order`: `auth_required: true` — business returns
  `identity_required` without a buyer token. Scope tokens:
  `dev.ucp.shopping.order:read`, `dev.ucp.shopping.order:manage`.
* Any capability not listed (e.g., `dev.ucp.shopping.cart`) — no
  buyer-scoped features; operates at public / agent-authenticated level only.

### End-to-End Walkthrough

**Setup:** Platform (AI shopping agent) + Business (merchant with checkout
and order capabilities).

**Negotiated capabilities:** `dev.ucp.shopping.checkout`,
`dev.ucp.shopping.order`, `dev.ucp.common.identity_linking`.

**Step 1 — Scope derivation.** Platform reads business's
`config.capabilities`:

* `dev.ucp.shopping.checkout` — scope: `dev.ucp.shopping.checkout`
* `dev.ucp.shopping.order` (scopes: `["read", "manage"]`) — scopes:
  `dev.ucp.shopping.order:read`, `dev.ucp.shopping.order:manage`

Derived scope set: `dev.ucp.shopping.checkout dev.ucp.shopping.order:read dev.ucp.shopping.order:manage`

**Step 2 — Discovery.** Platform fetches
`https://merchant.example.com/.well-known/oauth-authorization-server`,
receives `2xx`, extracts `authorization_endpoint` and `token_endpoint`.
Verifies `dev.ucp.shopping.order:read` is in `scopes_supported`.

**Step 3 — Authorization request.** Platform generates PKCE pair
(`code_verifier`, `code_challenge`), sends the buyer to:

```text
GET https://merchant.example.com/oauth2/authorize
  ?response_type=code
  &client_id=platform-client-id
  &redirect_uri=https://agent.example.com/callback
  &scope=dev.ucp.shopping.checkout dev.ucp.shopping.order:read dev.ucp.shopping.order:manage
  &code_challenge=<S256-hash>
  &code_challenge_method=S256
  &state=<random>
```

Reserved characters in `redirect_uri` and `:` in scope tokens must be
percent-encoded in the actual request; they are shown decoded here for readability.

**Step 4 — Authorization response.** Buyer authenticates and consents.
Business redirects to:

```text
https://agent.example.com/callback
  ?code=<auth-code>
  &state=<random>
  &iss=https://merchant.example.com
```

Platform validates `state` matches and `iss` equals the discovered `issuer`.

**Step 5 — Token exchange.** Platform calls token endpoint:

```http
POST https://merchant.example.com/oauth2/token
Authorization: Basic <base64(client_id:client_secret)>
Content-Type: application/x-www-form-urlencoded

grant_type=authorization_code
&code=<auth-code>
&redirect_uri=https://agent.example.com/callback
&code_verifier=<verifier>
```

Business validates `code_verifier` against stored `code_challenge`, returns:

```json
{
  "access_token": "<token>",
  "token_type": "Bearer",
  "expires_in": 3600,
  "refresh_token": "<refresh>",
  "scope": "dev.ucp.shopping.checkout dev.ucp.shopping.order:read dev.ucp.shopping.order:manage"
}
```

Platform now includes `Authorization: Bearer <token>` on subsequent requests
to buyer-authenticated capability endpoints.
