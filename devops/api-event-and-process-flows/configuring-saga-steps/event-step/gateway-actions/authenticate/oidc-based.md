---
description: >-
  These actions provide an OpenID Connect confidential client (backend for
  frontend), where the frontend handles browser redirects and posts the
  authorization code back for token exchange.
---

# OIDC Based

The browser only carries the authorization code and an opaque state, while the client secret, PKCE verifier and identity provider tokens stay on the server side. Back channel OAuth 2.0 grants (password, client credentials and token exchange) can also be enabled on the handler.

Request fields described below are read from the input element of the event payload.

### OIDC Based Actions

#### OidcRequest

Builds an Authorization Code + PKCE request for the identity provider's `authorize` endpoint. Accepts optional `relay_state`, `passive` (`true` to request silent re-authentication with `prompt=none`, without any IdP UI) and `force_authn` (`true` to force the user to re-enter credentials with `prompt=login`) in the request.

Returns `redirect_url` for the frontend to navigate to, together with an opaque `oidc_state` value, which must be sent back unchanged with the IdP callback. Passive requests are marked in this state as session extensions. As the state carries the PKCE verifier when it is signed instead of stored, it should be kept in an HttpOnly cookie and never placed in a URL.

Only available when `authorization_code` is listed in the handler's `login.grants`.

{% tabs %}
{% tab title="Table" %}
| Field         | Definition                               | Example | Default |
| ------------- | ---------------------------------------- | ------- | ------- |
| Input Element | Json path for the input in event payload | auth    | -       |
{% endtab %}

{% tab title="JSON Schema" %}
```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "OIDC Based OidcRequest action eventMeta fields",
  "type": "object",
  "properties": {
    "eventMeta": {
      "type": "object",
      "properties": {
        "inputElement": {
          "type": "string",
          "definition": "Json path for the input in event payload",
          "example": "auth",
          "default": null
        }
      }
    }
  }
}
```
{% endtab %}
{% endtabs %}

#### OidcLogoutRequest

Builds the RP-initiated logout URL for the identity provider's `end_session_endpoint`. Accepts optional `id_token` (sent as `id_token_hint`) and `relay_state` (sent as `post_logout_redirect_uri`, which must be registered at the IdP).

Returns `redirect_url` for the frontend to navigate to. Local session cleanup is not performed by this action and should be handled by the session handler. Rejected as not implemented if the provider does not publish an `end_session_endpoint`.

{% tabs %}
{% tab title="Table" %}
| Field         | Definition                               | Example | Default |
| ------------- | ---------------------------------------- | ------- | ------- |
| Input Element | Json path for the input in event payload | auth    | -       |
{% endtab %}

{% tab title="JSON Schema" %}
```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "OIDC Based OidcLogoutRequest action eventMeta fields",
  "type": "object",
  "properties": {
    "eventMeta": {
      "type": "object",
      "properties": {
        "inputElement": {
          "type": "string",
          "definition": "Json path for the input in event payload",
          "example": "auth",
          "default": null
        }
      }
    }
  }
}
```
{% endtab %}
{% endtabs %}

#### Login

Exchanges credentials for tokens with the grant given in `grant_type` (or the handler's `login.grant` when missing). Only grants listed in the handler's `login.grants` are accepted:

| Grant                | Request fields                                                                                                                                                          |
| -------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `authorization_code` | `code`, `state` (both from the IdP callback) and `oidc_state` (returned by OidcRequest). `error` and `error_description` from the callback are rejected as unauthorized |
| `password`           | `username`, `password` and optional `scope`                                                                                                                             |
| `client_credentials` | `client_id`, `client_secret` of the calling client and optional `scope`. The caller authenticates as itself, not with the handler's client                              |
| `token_exchange`     | `subject_token`, optional `subject_token_type` (access token by default), `requested_token_type`, `audience` (comma separated), `subject_issuer` and `scope` (RFC 8693) |

For the authorization code grant, `state` must match the one sealed in `oidc_state`, the state can be used only once (when stored with `state.state`) and expires after the handler's `state.ttl`. The id\_token is validated for signature, issuer, audience, expiry and nonce. If `oidc_state` belongs to a passive request, the call is treated as a session extension, and `expected_user_id` must be provided and match the user of the new tokens. This value should be set by the flow from the verified session, and not taken from the client request. A failed silent re-authentication (`login_required`, `interaction_required`) is rejected as unauthorized, so the flow can fall back to an interactive login.

Returns the result of applying the login pattern on the validated identity, which has the following fields: `userId`, `subject`, `idp`, `mode` (`login` or `refresh`), `grant`, `expiresAt` (in milliseconds), `roles`, `claims` (id\_token claims, enriched with `userinfo` when enabled on the system), `access` (access token claims, when it is a JWT) and `tokens` (`id_token`, `access_token`, `expires_in`, `refresh_token`). For client credentials, and for other grants that return no id\_token, the identity is built from the access token. The identity provider's rejection reason is only logged, and callers receive a generic unauthorized error.

Default login pattern:

```
{"user": {"id": userId, "roles": roles}, "profile": {"username": subject, "email": claims.email, "name": claims.name}, "oidc": {"subject": subject, "idp": idp, "mode": mode, "grant": grant, "sid": claims.sid, "expiresAt": expiresAt}, "tokens": tokens}
```

{% tabs %}
{% tab title="Table" %}
| Field         | Definition                               | Example | Default |
| ------------- | ---------------------------------------- | ------- | ------- |
| Input Element | Json path for the input in event payload | auth    | -       |
{% endtab %}

{% tab title="JSON Schema" %}
```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "OIDC Based Login action eventMeta fields",
  "type": "object",
  "properties": {
    "eventMeta": {
      "type": "object",
      "properties": {
        "inputElement": {
          "type": "string",
          "definition": "Json path for the input in event payload",
          "example": "auth",
          "default": null
        }
      }
    }
  }
}
```
{% endtab %}
{% endtabs %}

With event metadata parameters as:

{% tabs %}
{% tab title="Table" %}
| Parameter     | Definition                                                                 | Example                                                    | Default               |
| ------------- | -------------------------------------------------------------------------- | ---------------------------------------------------------- | --------------------- |
| Login Pattern | JMESPath pattern applied on the validated identity, overriding the handler | {"user": {"id": userId, "roles": roles}, "tokens": tokens} | Handler login.pattern |
{% endtab %}

{% tab title="JSON Schema" %}
```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "OIDC Based Login action eventMeta.parameters",
  "type": "object",
  "properties": {
    "eventMeta": {
      "type": "object",
      "properties": {
        "parameters": {
          "type": "object",
          "properties": {
            "loginPattern": {
              "type": "string",
              "definition": "JMESPath pattern applied on the validated identity, overriding the handler",
              "example": "{\"user\": {\"id\": userId, \"roles\": roles}, \"tokens\": tokens}",
              "default": null
            }
          }
        }
      }
    }
  }
}
```
{% endtab %}
{% endtabs %}

#### Refresh

Refreshes tokens with the `refresh_token` grant as a back channel call, without any browser round trip. Accepts `refresh_token`, optional `scope` (the scope granted at login is kept when missing) and optional `expected_user_id`. The identity provider re-evaluates the user on every refresh, so a disabled account loses access at its next refresh.

Returns the same output as Login, with `mode` set to `refresh` and `grant` set to `refresh_token`. If the provider returns no id\_token on refresh, the user is taken from the access token, or from `userinfo` when the access token is opaque. When `expected_user_id` is provided, it is only compared with the refreshed user and the call is rejected on mismatch; it is never used to decide who the user is.

{% tabs %}
{% tab title="Table" %}
| Field         | Definition                               | Example | Default |
| ------------- | ---------------------------------------- | ------- | ------- |
| Input Element | Json path for the input in event payload | auth    | -       |
{% endtab %}

{% tab title="JSON Schema" %}
```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "OIDC Based Refresh action eventMeta fields",
  "type": "object",
  "properties": {
    "eventMeta": {
      "type": "object",
      "properties": {
        "inputElement": {
          "type": "string",
          "definition": "Json path for the input in event payload",
          "example": "auth",
          "default": null
        }
      }
    }
  }
}
```
{% endtab %}
{% endtabs %}

With event metadata parameters as:

{% tabs %}
{% tab title="Table" %}
| Parameter     | Definition                                                                 | Example                                                    | Default               |
| ------------- | -------------------------------------------------------------------------- | ---------------------------------------------------------- | --------------------- |
| Login Pattern | JMESPath pattern applied on the validated identity, overriding the handler | {"user": {"id": userId, "roles": roles}, "tokens": tokens} | Handler login.pattern |
{% endtab %}

{% tab title="JSON Schema" %}
```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "OIDC Based Refresh action eventMeta.parameters",
  "type": "object",
  "properties": {
    "eventMeta": {
      "type": "object",
      "properties": {
        "parameters": {
          "type": "object",
          "properties": {
            "loginPattern": {
              "type": "string",
              "definition": "JMESPath pattern applied on the validated identity, overriding the handler",
              "example": "{\"user\": {\"id\": userId, \"roles\": roles}, \"tokens\": tokens}",
              "default": null
            }
          }
        }
      }
    }
  }
}
```
{% endtab %}
{% endtabs %}

#### Validate

Validates the provided `access_token` and/or `id_token`, rejecting the call as unauthorized when they are not valid. Unlike other handlers, tokens are verified and not only parsed:

* id\_tokens are validated against the provider JWKS for signature, issuer, audience and expiry
* access tokens are validated locally against the JWKS (`tokenValidation=jwks`), or with the provider's introspection endpoint (`tokenValidation=introspection`), which also detects revoked and opaque tokens
* access tokens must be meant for this application: their audience must include the system's `accessTokenAudience`, or without it, the client must be the audience, `azp` or `client_id` of the token
* id\_tokens sent as access tokens are rejected
* when both tokens are provided, they must belong to the same subject

Expired tokens are rejected with `Token not active`, other invalid tokens with `Token not valid`.

{% tabs %}
{% tab title="Table" %}
| Field         | Definition                               | Example | Default |
| ------------- | ---------------------------------------- | ------- | ------- |
| Input Element | Json path for the input in event payload | auth    | -       |
{% endtab %}

{% tab title="JSON Schema" %}
```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "OIDC Based Validate action eventMeta fields",
  "type": "object",
  "properties": {
    "eventMeta": {
      "type": "object",
      "properties": {
        "inputElement": {
          "type": "string",
          "definition": "Json path for the input in event payload",
          "example": "auth",
          "default": null
        }
      }
    }
  }
}
```
{% endtab %}
{% endtabs %}

#### Resolve

Validates tokens the same way as Validate and returns the user they belong to, by applying the resolve pattern on the validated identity (same fields as Login, without `tokens` and `grant`, and with `mode` set to `validate`).

Default resolve pattern:

```
{"user": {"id": userId, "roles": roles}}
```

{% tabs %}
{% tab title="Table" %}
| Field         | Definition                               | Example | Default |
| ------------- | ---------------------------------------- | ------- | ------- |
| Input Element | Json path for the input in event payload | auth    | -       |
{% endtab %}

{% tab title="JSON Schema" %}
```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "OIDC Based Resolve action eventMeta fields",
  "type": "object",
  "properties": {
    "eventMeta": {
      "type": "object",
      "properties": {
        "inputElement": {
          "type": "string",
          "definition": "Json path for the input in event payload",
          "example": "auth",
          "default": null
        }
      }
    }
  }
}
```
{% endtab %}
{% endtabs %}

With event metadata parameters as:

{% tabs %}
{% tab title="Table" %}
| Parameter       | Definition                                                                 | Example                                                         | Default                 |
| --------------- | -------------------------------------------------------------------------- | --------------------------------------------------------------- | ----------------------- |
| Resolve Pattern | JMESPath pattern applied on the validated identity, overriding the handler | {"user": {"id": userId, "roles": roles}, "email": claims.email} | Handler resolve.pattern |
{% endtab %}

{% tab title="JSON Schema" %}
```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "OIDC Based Resolve action eventMeta.parameters",
  "type": "object",
  "properties": {
    "eventMeta": {
      "type": "object",
      "properties": {
        "parameters": {
          "type": "object",
          "properties": {
            "resolvePattern": {
              "type": "string",
              "definition": "JMESPath pattern applied on the validated identity, overriding the handler",
              "example": "{\"user\": {\"id\": userId, \"roles\": roles}, \"email\": claims.email}",
              "default": null
            }
          }
        }
      }
    }
  }
}
```
{% endtab %}
{% endtabs %}

#### Logout

Revokes the provided `refresh_token` and/or `access_token` at the identity provider's revocation endpoint (RFC 7009), revoking the refresh token first. Revocation errors are logged without failing the call, so a briefly unreachable identity provider does not block logout. Rejected as not implemented if the provider does not publish a `revocation_endpoint`.

This action does not end the user's session at the identity provider; use OidcLogoutRequest for that, and the session handler for local sessions.

{% tabs %}
{% tab title="Table" %}
| Field         | Definition                               | Example | Default |
| ------------- | ---------------------------------------- | ------- | ------- |
| Input Element | Json path for the input in event payload | auth    | -       |
{% endtab %}

{% tab title="JSON Schema" %}
```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "OIDC Based Logout action eventMeta fields",
  "type": "object",
  "properties": {
    "eventMeta": {
      "type": "object",
      "properties": {
        "inputElement": {
          "type": "string",
          "definition": "Json path for the input in event payload",
          "example": "auth",
          "default": null
        }
      }
    }
  }
}
```
{% endtab %}
{% endtabs %}

#### UserGet

Returns the profile of the owner of the provided `access_token` from the identity provider's `userinfo` endpoint, as `{"id": userId, "data": {"profile": claims, "access": {}}}`. As `userinfo` is bound to the token, a user can only read their own profile, and requesting another user's id is rejected as forbidden.

{% tabs %}
{% tab title="Table" %}
| Field          | Definition                                | Example  | Default |
| -------------- | ----------------------------------------- | -------- | ------- |
| Input Element  | Json path for the input in event payload  | auth     | -       |
| Output Element | Json path for the output in event payload | $.result | -       |
| Output Pattern | JMESPath pattern for returned user        | {user:@} | -       |
{% endtab %}

{% tab title="JSON Schema" %}
```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "OIDC Based UserGet action eventMeta fields",
  "type": "object",
  "properties": {
    "eventMeta": {
      "type": "object",
      "properties": {
        "inputElement": {
          "type": "string",
          "definition": "Json path for the input in event payload",
          "example": "auth",
          "default": null
        },
        "outputElement": {
          "type": "string",
          "definition": "Json path for the output in event payload",
          "example": "$.result",
          "default": null
        },
        "outputPattern": {
          "type": "string",
          "definition": "JMESPath pattern for returned user",
          "example": "{user:@}",
          "default": null
        }
      }
    }
  }
}
```
{% endtab %}
{% endtabs %}

#### Unsupported Actions

Register and user management actions (UserRegister, UserList, UserSetProfile, UserSetCredential, UserSetAccess, UserDelete) are not supported, as users are managed by the identity provider (use SCIM Based actions for provisioning). UserLogout is not supported, as the handler can not log out on behalf of a user.
