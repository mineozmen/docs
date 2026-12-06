---
description: >-
  A gateway channels defines path segment(s) mappings to systems for
  distributing requests across different runners.
---

# Gateway Channels

<figure><img src="../../../.gitbook/assets/image (156).png" alt="Gateway Channel UI"><figcaption><p>Gateway Channel UI</p></figcaption></figure>

All channels share the following settings:

* **Target:** Path segment(s) representing this channel (e.g. /api/crud).
* **System:** Id of the gateway system that communicates for this channel. As an alternative, system parameters can be defined on the channel as well.
* **Method:** Method for communicating through the gateway system (e.g. POST).
* **Gateways:** List of gateway ids which are allowed to communicate with this system.

## Channel Authentication

Authentication requirements for a channel are defined with the following settings:

* **Auth Token:** Id of the gateway token to use for user authentication
* **Anonymous Token:** Id of the gateway token to use for guest identification
* **Can Audit All:** Whether all paths should allow auditing
* **Can Stop All:** Whether all paths should allow stopping at any step during audit
* **Paths:** Customized authentication settings for different paths on the channel:
  * **Path:** Path segment for customization (e.g. product). \* is used as a wildcard meaning all paths. \[path]/\* is used to allow all subpaths of a given path.
  * **Is Public:** Whether path can be accessed without authentication
  * **Is Disabled:** Whether the path is disabled for access (useful for temporarily disabling paths without removing them)
  * **Log Detail as Info:** Whether request payload details should be logged as "Info" level instead of "Trace" (useful for temporarily logging details on select paths for debugging)
  * **Return Error Payload:** Whether response should include error payload details even when the log level does not allow it (useful for non-sensitive endpoints)
  * **Can Audit:** Whether path should return details on execution step inputs and outputs for auditing/debugging purposes (using rierino-audit-path header for requests)
  * **Access Token Verification Required:** Whether gateway can rely on its own tokens for authentication, or it should ask authentication server for each request
  * **Methods:** Customized authentication settings for different call methods on the channel:
    * **Method:** Name of the method (e.g. GET). \* is used as a wildcard meaning all methods.
    * **Accessing Roles:** List of user roles which are allowed access for this method (e.g. admin). Leaving this list empty or including \* as a role allows access for all users regardless of their roles.
    * **Is Public:** Whether the method can be called without authentication (to override Path configuration)
    * **Linkable:** Whether secure links can be created for this method (to override Path configuration)
  * **Secure Link:** Secure link policy of the channel

## Path Aliases

Aliases map incoming paths to endpoints on a channel. You can use them to rename or shorten API endpoints (e.g. `/landing` → `/GenerateLandingPage`) or to serve fixed content directly from the gateway. Routing is internal: the request is forwarded to `/api/request/{channelId}{target}` without an HTTP redirect, so the client's URL stays the same.

Each alias has these fields:

* **Alias**: The path to match. It can be an exact path (e.g. `/landing`) or a path pattern with variables and wildcards (e.g. `/products/{id}`, `/docs/**`).
* **Target**: The path to forward to on this channel, starting with `/` (e.g. `/GenerateLandingPage`). The original query parameters are kept. For pattern aliases, each path variable is also added as a query parameter (e.g. `/products/123` → `/GetProduct?id=123`). Query parameters are used because every endpoint accepts them, while body formats vary.
* **Request Header Map**: Pairs of header name and JMESPath expression. They transform incoming headers and payload into new headers before the request is forwarded:
  * The expression is evaluated against `{"value": "<incoming header value>"}`. Only the first value of the header is used.
  * The original header is removed. Each field of the resulting object is added as a new header, so a single expression can produce several headers.
  * If the expression returns null, the header is just dropped. If the request doesn't have the header, nothing happens.
  * Example: `"API-key": "{ \"Authorization\": join(' ', ['API-key', value]) }"` turns `API-key: abc` into `Authorization: API-key abc`.
* **Request Payload Map:** Similar to request header map, modifies incoming payload and header into new payload to be forwarded.
* **Response Header Map**: Allows mapping of payload & headers in backend response into new headers.
* **Response Payload Map**: Allows mapping of payload & headers in backend response into new payload elements.
* **Static Content**: Text to return directly instead of forwarding (e.g. for constant `.well-known` endpoints). The response is `200 OK` with `Content-Length` set, and HEAD requests get only the headers. The Header Map is not applied to static responses.
* **Static Content Type**: The content type for static content (e.g. `application/json`, `text/plain; charset=utf-8`). It defaults to `application/json`, and an invalid value also falls back to `application/json`. The charset in the content type is used to encode the content, with UTF-8 as the default.

In addition to the path configurations, channels allow configuring method specific (e.g. GET, POST) override of all these parameters.

## Secure Links

Secure links let a user share a predefined call on a channel (or a file system) with others, such as a download, an approval or a form submission sent by email. When claimed, the link makes the call as the user who created it, with the method, path, query, headers and body fixed at creation. Links are tokens signed (and by default encrypted) with the channel's gateway token keys, so their contents can not be changed or, when encrypted, read by holders.

Secure links are disabled by default. A link can only be created when the channel's secure link policy is enabled, and its target path (or method) is marked as **Linkable**. Paths which are disabled or require access token verification can not be linked, as links can not carry the creator's access token.

### Secure Link Settings

* **Enabled:** Whether secure links can be created for this channel
* **Default TTL:** Link lifetime in seconds, when not requested by the creator (default 3600, limited by Max TTL)
* **Max TTL:** Maximum link lifetime in seconds (default 86400)
* **Creator Roles:** User roles allowed to create links. Any user allowed to call the target can create links if empty or \* is included.
* **Allow Public:** Whether links which can be claimed by anyone, without logging in, can be created
* **Allow Unencrypted:** Whether links can be created when the auth token is signed but not encrypted, which exposes link contents (e.g. query and body) to holders
* **Encrypt Secret:** Secret value (or secret reference) of exactly 32 bytes, used for encrypting links (A256KW) instead of the auth token's encryption. This allows encrypted links on channels with signed only tokens.
* **Sign Secret:** Secret value (or secret reference) of at least 64 bytes, used for signing links (HS512) instead of the auth token's signing
* **Audience:** Audience keys which can restrict who can claim a link, in addition to built-in `ids` and `roles`, mapped to element paths of the claimant's resolved identity (e.g. `tenants` → `user.tenant`)
* **Max Body Bytes:** Maximum size of the call body a link can carry (default 8192)
* **Max URL Length:** Maximum length of claim URLs (default 3500). Longer links are claimed with POST.
* **Allow Extra:** Whether link creators can allow claimants to add query / body parameters to the call

Links require the channel to have an **Auth Token** which can sign, or a Sign Secret. Changing the channel's auth token, link secrets or disabling secure links, public links or linkable paths invalidates links created before.

### Creating Links

Links are created by calling `POST /api/secure/create` with the creator's gateway token, using the following fields:

* **method:** Method of the call (GET, POST, PUT, PATCH or DELETE)
* **path:** Gateway path of the call, starting with `/api/request/{channel}/` or `/api/file/` (e.g. `/api/request/store/GetOrder`). Full event and GraphQL endpoints can not be linked.
* **query:** Query parameters of the call, as an encoded query string or an object
* **headers:** Headers of the call, limited to `accept`, `accept-language`, `language` (lowercase language header), `if-match` and `if-none-match`
* **body:** Body of the call (not allowed for GET calls, file uploads and multipart content)
* **contentType:** Content type of the body (default `application/json`)
* **ttl:** Link lifetime in seconds (default Default TTL, can not exceed Max TTL)
* **user:** Who can claim the link, either `{"public": true}` (when Allow Public is set), or audience keys and their allowed values (e.g. `{"ids": ["u1"], "roles": ["manager"], "tenants": ["t1"]}`). Values within a key are alternatives, while all keys must match the claimant.
* **extra:** Parameters claimants can add to the call, when Allow Extra is set, as `{"query": {"override": false, "fields": [..]}, "body": {"override": false, "fields": [..]}}`. A part can also be `true` to allow any field. Matching fields keep the creator's value unless override is set, bodies are deep merged (only top level fields are checked against fields), and extras which are not allowed are dropped.

The creator must be allowed to make the call itself, and have one of the Creator Roles when defined. The response includes the link `id`, the link token as `e`, `url` and `claimMethod` to claim it with, `expiresAt` and `upload` for file upload links.

```json
{
  "method": "GET",
  "path": "/api/request/store/GetOrder",
  "query": {"id": "o-1001"},
  "ttl": 86400,
  "user": {"ids": ["customer-42"]}
}
```

### Claiming Links

Links are claimed through `/api/secure/claim`:

* Links to GET calls which fit Max URL Length are claimed with `GET /api/secure/claim?e={link}`
* Other links are claimed with POST, carrying `e` in a JSON or form body. JSON claims can add extra body parameters in a `body` field.
* File upload links are claimed with a multipart POST to the claim url, with `e` in the query and the file in the `file` part

Links to non GET calls can not be claimed with GET, so that URL prefetching (e.g. by mail scanners) can not trigger changes. Non public links require the claimant to be logged in with the channel's gateway token and to match the link's audience.

The claimed call is handled by the target endpoint as a regular request of the creator, with its own authorization, limits and file security, but without extending the creator's session or returning tokens to the claimant. Link details are added to request metadata claims as `secure_link`, so linked calls can be identified for auditing. Claims of links which are no longer valid (e.g. after a configuration change) return a generic invalid link error, while the reason is logged.

Since claims can be sent cross site (e.g. form posts), links with extras for cookie authenticated audiences should be used with SameSite cookies or header based authentication.

## Response Headers

Custom response headers can be configured for each channel as well as path & method serviced under that channel with:

* **Header Key:** Header to send
* **Header Value:** Value to send for the header

In addition to global configurations, it is possible to define path specific response headers and values.
