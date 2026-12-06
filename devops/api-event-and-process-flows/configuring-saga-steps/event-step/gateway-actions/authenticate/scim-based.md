---
description: >-
  These actions provide a SCIM 2.0 client (RFC 7643, RFC 7644) for provisioning
  users, groups and any other resource type of a SCIM service provider.
---

# SCIM Based

Standard user management actions are mapped to SCIM `Users` requests, while SCIM actions give direct access to any resource type, membership, bulk and discovery operations.

Requests are sent through the rest system configured on the handler, which holds the provider's base URL and authentication. Provider errors are returned with their HTTP status and a `detail` holding `status`, `scimType` and `detail` from the SCIM error response:

| Status    | Message                                        |
| --------- | ---------------------------------------------- |
| 404       | Resource not found                             |
| 409       | Resource already exists                        |
| 412       | Resource has changed (`version` did not match) |
| 401, 403  | SCIM provider denied the request               |
| 501       | SCIM provider does not support the request     |
| other 4xx | SCIM provider rejected the request             |
| 5xx       | SCIM provider failed                           |

The provider's raw response is only logged and never returned to the caller. A provider that can not be reached is reported as 502.

### User Management Actions

Users are returned by applying the handler's user pattern on the SCIM user, leaving out fields without a value. Default user pattern:

```
{"id": id, "data": {"profile": {"username": userName, "email": (emails[?primary].value | [0]) || emails[0].value, "firstname": name.givenName, "lastname": name.familyName, "name": displayName || name.formatted, "externalId": externalId}, "access": {"disabled": active == `false`, "roles": roles[].value || `[]`, "groups": groups[].display || `[]`}}}
```

#### UserRegister

Creates a user with `username`, optional `password`, `profile` and `access` details, and returns the created user's id as `user_id`. The user is created with `active` set to `false` when the handler's `initial.disabled` is `true`. `profile` and `access` are mapped as described in UserSetProfile and UserSetAccess. Register behaves the same way.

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
  "title": "SCIM Based UserRegister action eventMeta fields",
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

#### UserList

Lists users with a `filter` (a SCIM filter such as `userName sw "j"`) or `search` (text matched with `co` against the handler's `user.searchAttribute`) in the input. `skip` and `limit` parameters are converted to SCIM `startIndex` (counted from 1) and `count`.

{% tabs %}
{% tab title="Table" %}
| Field          | Definition                                | Example         | Default |
| -------------- | ----------------------------------------- | --------------- | ------- |
| Input Element  | Json path for the input in event payload  | parameters      | -       |
| Output Element | Json path for the output in event payload | $.users         | -       |
| Output Pattern | JMESPath pattern for list of users        | {userList:list} | -       |
{% endtab %}

{% tab title="JSON Schema" %}
```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "SCIM Based UserList action eventMeta fields",
  "type": "object",
  "properties": {
    "eventMeta": {
      "type": "object",
      "properties": {
        "inputElement": {
          "type": "string",
          "definition": "Json path for the input in event payload",
          "example": "parameters",
          "default": null
        },
        "outputElement": {
          "type": "string",
          "definition": "Json path for the output in event payload",
          "example": "$.users",
          "default": null
        },
        "outputPattern": {
          "type": "string",
          "definition": "JMESPath pattern for list of users",
          "example": "{userList:list}",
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
| Parameter | Definition                      | Example | Default |
| --------- | ------------------------------- | ------- | ------- |
| skip      | Number of records to skip       | 10      | -       |
| limit     | Max number of records to return | 10      | -       |
{% endtab %}

{% tab title="JSON Schema" %}
```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "SCIM Based UserList action eventMeta.parameters",
  "type": "object",
  "properties": {
    "eventMeta": {
      "type": "object",
      "properties": {
        "parameters": {
          "type": "object",
          "properties": {
            "skip": {
              "type": "string",
              "definition": "Number of records to skip",
              "example": "10",
              "default": null
            },
            "limit": {
              "type": "string",
              "definition": "Max number of records to return",
              "example": "10",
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

#### UserGet

Returns the user with the given id, after applying the user pattern.

{% tabs %}
{% tab title="Table" %}
| Field          | Definition                                | Example  | Default |
| -------------- | ----------------------------------------- | -------- | ------- |
| Input Element  | Json path for the input in event payload  | user     | -       |
| Output Element | Json path for the output in event payload | $.result | -       |
| Output Pattern | JMESPath pattern for returned user        | {user:@} | -       |
{% endtab %}

{% tab title="JSON Schema" %}
```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "SCIM Based UserGet action eventMeta fields",
  "type": "object",
  "properties": {
    "eventMeta": {
      "type": "object",
      "properties": {
        "inputElement": {
          "type": "string",
          "definition": "Json path for the input in event payload",
          "example": "user",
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

#### UserSetProfile

Changes profile details of a given user id. Fields are mapped to SCIM attributes as follows, and any other field is sent as the SCIM attribute of the same name (e.g. `phoneNumbers`, `externalId` or an extension schema urn):

| Field       | SCIM attribute                                     |
| ----------- | -------------------------------------------------- |
| `username`  | `userName`                                         |
| `email`     | `emails` (as the single primary email)             |
| `firstname` | `name.givenName`                                   |
| `lastname`  | `name.familyName`                                  |
| `name`      | `displayName` when a string, `name` when an object |

`groups` can not be changed on a user, as it is read only in SCIM; use ScimAddMembers and ScimRemoveMembers instead.

Changes are sent as a single PATCH replace operation, or with the handler's `update.method` set to `put`, by reading the user, merging the changes and replacing it (for providers without PATCH support).

{% tabs %}
{% tab title="Table" %}
| Field         | Definition                                               | Example                            | Default |
| ------------- | -------------------------------------------------------- | ---------------------------------- | ------- |
| Input Element | Json path for the input in event payload                 | user                               | -       |
| Input Pattern | JMESPath pattern for converting input into a user record | {id:id, data: {profile: profile\}} | -       |
{% endtab %}

{% tab title="JSON Schema" %}
```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "SCIM Based UserSetProfile action eventMeta fields",
  "type": "object",
  "properties": {
    "eventMeta": {
      "type": "object",
      "properties": {
        "inputElement": {
          "type": "string",
          "definition": "Json path for the input in event payload",
          "example": "user",
          "default": null
        },
        "inputPattern": {
          "type": "string",
          "definition": "JMESPath pattern for converting input into a user record",
          "example": "{id:id, data: {profile: profile}}",
          "default": null
        }
      }
    }
  }
}
```
{% endtab %}
{% endtabs %}

#### UserSetCredential

Sets the `password` of a given user id (or the field named by `credential_type`). Calls without a password are rejected.

{% tabs %}
{% tab title="Table" %}
| Field         | Definition                                               | Example                                  | Default |
| ------------- | -------------------------------------------------------- | ---------------------------------------- | ------- |
| Input Element | Json path for the input in event payload                 | user                                     | -       |
| Input Pattern | JMESPath pattern for converting input into a user record | {id:id, data: {credential: credential\}} | -       |
{% endtab %}

{% tab title="JSON Schema" %}
```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "SCIM Based UserSetCredential action eventMeta fields",
  "type": "object",
  "properties": {
    "eventMeta": {
      "type": "object",
      "properties": {
        "inputElement": {
          "type": "string",
          "definition": "Json path for the input in event payload",
          "example": "user",
          "default": null
        },
        "inputPattern": {
          "type": "string",
          "definition": "JMESPath pattern for converting input into a user record",
          "example": "{id:id, data: {credential: credential}}",
          "default": null
        }
      }
    }
  }
}
```
{% endtab %}
{% endtabs %}

#### UserSetAccess

Sets access details of a given user id. `disabled` is mapped to SCIM `active`, and `roles` (a list of role names or `{"value": ...}` objects) replaces all SCIM `roles` of the user, where an empty list removes all roles. Other fields are mapped the same way as UserSetProfile.

{% tabs %}
{% tab title="Table" %}
| Field         | Definition                                               | Example                          | Default |
| ------------- | -------------------------------------------------------- | -------------------------------- | ------- |
| Input Element | Json path for the input in event payload                 | user                             | -       |
| Input Pattern | JMESPath pattern for converting input into a user record | {id:id, data: {access: access\}} | -       |
{% endtab %}

{% tab title="JSON Schema" %}
```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "SCIM Based UserSetAccess action eventMeta fields",
  "type": "object",
  "properties": {
    "eventMeta": {
      "type": "object",
      "properties": {
        "inputElement": {
          "type": "string",
          "definition": "Json path for the input in event payload",
          "example": "user",
          "default": null
        },
        "inputPattern": {
          "type": "string",
          "definition": "JMESPath pattern for converting input into a user record",
          "example": "{id:id, data: {access: access}}",
          "default": null
        }
      }
    }
  }
}
```
{% endtab %}
{% endtabs %}

#### UserDelete

Deletes the user with the given id at the provider.

{% tabs %}
{% tab title="Table" %}
| Field         | Definition                                       | Example  | Default |
| ------------- | ------------------------------------------------ | -------- | ------- |
| Input Element | Json path for the input in event payload with id | user     | -       |
| idPath        | Json path for the id field in input element      | username | id      |
{% endtab %}

{% tab title="JSON Schema" %}
```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "SCIM Based UserDelete action eventMeta fields",
  "type": "object",
  "properties": {
    "eventMeta": {
      "type": "object",
      "properties": {
        "inputElement": {
          "type": "string",
          "definition": "Json path for the input in event payload with id",
          "example": "user",
          "default": null
        },
        "idPath": {
          "type": "string",
          "definition": "Json path for the id field in input element",
          "example": "username",
          "default": null
        }
      }
    }
  }
}
```
{% endtab %}
{% endtabs %}

### SCIM Actions

Parameters of SCIM actions can be provided either as event metadata parameters or as fields of the same name in the input. Resource ids are read from the input, with the `idPath` of the event. Results are added to the output payload after applying the output pattern.

#### ScimGet

Returns the resource of type `resource` with the given id.

{% tabs %}
{% tab title="Table" %}
| Field          | Definition                                                                      | Example      | Default |
| -------------- | ------------------------------------------------------------------------------- | ------------ | ------- |
| Input Element  | Json path for the input in event payload                                        | request      | -       |
| Input Pattern  | JMESPath pattern applied on the input before it is used                         | {data: body} | -       |
| Output Pattern | JMESPath pattern applied on the result before it is added to the output payload | {result: @}  | -       |
{% endtab %}

{% tab title="JSON Schema" %}
```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "SCIM Based ScimGet action eventMeta fields",
  "type": "object",
  "properties": {
    "eventMeta": {
      "type": "object",
      "properties": {
        "inputElement": {
          "type": "string",
          "definition": "Json path for the input in event payload",
          "example": "request",
          "default": null
        },
        "inputPattern": {
          "type": "string",
          "definition": "JMESPath pattern applied on the input before it is used",
          "example": "{data: body}",
          "default": null
        },
        "outputPattern": {
          "type": "string",
          "definition": "JMESPath pattern applied on the result before it is added to the output payload",
          "example": "{result: @}",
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
| Parameter          | Definition                                              | Example         | Default               |
| ------------------ | ------------------------------------------------------- | --------------- | --------------------- |
| resource           | SCIM resource type the action is about                  | Groups          | Handler user.resource |
| attributes         | Comma separated attributes to return                    | userName,emails | -                     |
| excludedAttributes | Comma separated attributes to leave out of the response | groups          | -                     |
{% endtab %}

{% tab title="JSON Schema" %}
```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "SCIM Based ScimGet action eventMeta.parameters",
  "type": "object",
  "properties": {
    "eventMeta": {
      "type": "object",
      "properties": {
        "parameters": {
          "type": "object",
          "properties": {
            "resource": {
              "type": "string",
              "definition": "SCIM resource type the action is about",
              "example": "Groups",
              "default": null
            },
            "attributes": {
              "type": "string",
              "definition": "Comma separated attributes to return",
              "example": "userName,emails",
              "default": null
            },
            "excludedAttributes": {
              "type": "string",
              "definition": "Comma separated attributes to leave out of the response",
              "example": "groups",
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

#### ScimList

Queries resources of type `resource`, and returns `list`, `total`, `startIndex` and `itemsPerPage` from the SCIM ListResponse. `skip` and `limit` can be used instead of `startIndex` (counted from 1) and `count`. With `search` set to `post`, the query is sent as a SearchRequest to `/.search`, for filters too long or too sensitive to include in a URL.

{% tabs %}
{% tab title="Table" %}
| Field          | Definition                                                                      | Example      | Default |
| -------------- | ------------------------------------------------------------------------------- | ------------ | ------- |
| Input Element  | Json path for the input in event payload                                        | request      | -       |
| Input Pattern  | JMESPath pattern applied on the input before it is used                         | {data: body} | -       |
| Output Pattern | JMESPath pattern applied on the result before it is added to the output payload | {result: @}  | -       |
{% endtab %}

{% tab title="JSON Schema" %}
```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "SCIM Based ScimList action eventMeta fields",
  "type": "object",
  "properties": {
    "eventMeta": {
      "type": "object",
      "properties": {
        "inputElement": {
          "type": "string",
          "definition": "Json path for the input in event payload",
          "example": "request",
          "default": null
        },
        "inputPattern": {
          "type": "string",
          "definition": "JMESPath pattern applied on the input before it is used",
          "example": "{data: body}",
          "default": null
        },
        "outputPattern": {
          "type": "string",
          "definition": "JMESPath pattern applied on the result before it is added to the output payload",
          "example": "{result: @}",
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
| Parameter          | Definition                                              | Example                 | Default               |
| ------------------ | ------------------------------------------------------- | ----------------------- | --------------------- |
| resource           | SCIM resource type the action is about                  | Groups                  | Handler user.resource |
| filter             | SCIM filter for the resources to return                 | displayName eq "Admins" | -                     |
| startIndex         | Index of the first result, counted from 1               | 11                      | -                     |
| count              | Max number of results to return                         | 10                      | -                     |
| sortBy             | Attribute to sort results by                            | userName                | -                     |
| sortOrder          | Sort order: ascending or descending                     | descending              | -                     |
| attributes         | Comma separated attributes to return                    | userName,emails         | -                     |
| excludedAttributes | Comma separated attributes to leave out of the response | groups                  | -                     |
| search             | Set to post for querying with POST /.search             | post                    | -                     |
{% endtab %}

{% tab title="JSON Schema" %}
```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "SCIM Based ScimList action eventMeta.parameters",
  "type": "object",
  "properties": {
    "eventMeta": {
      "type": "object",
      "properties": {
        "parameters": {
          "type": "object",
          "properties": {
            "resource": {
              "type": "string",
              "definition": "SCIM resource type the action is about",
              "example": "Groups",
              "default": null
            },
            "filter": {
              "type": "string",
              "definition": "SCIM filter for the resources to return",
              "example": "displayName eq \"Admins\"",
              "default": null
            },
            "startIndex": {
              "type": "string",
              "definition": "Index of the first result, counted from 1",
              "example": "11",
              "default": null
            },
            "count": {
              "type": "string",
              "definition": "Max number of results to return",
              "example": "10",
              "default": null
            },
            "sortBy": {
              "type": "string",
              "definition": "Attribute to sort results by",
              "example": "userName",
              "default": null
            },
            "sortOrder": {
              "type": "string",
              "definition": "Sort order: ascending or descending",
              "example": "descending",
              "default": null
            },
            "attributes": {
              "type": "string",
              "definition": "Comma separated attributes to return",
              "example": "userName,emails",
              "default": null
            },
            "excludedAttributes": {
              "type": "string",
              "definition": "Comma separated attributes to leave out of the response",
              "example": "groups",
              "default": null
            },
            "search": {
              "type": "string",
              "definition": "Set to post for querying with POST /.search",
              "example": "post",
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

#### ScimCreate

Creates a resource of type `resource` from `data` in the input (or the input itself when `data` is missing), and returns the created resource. The core User or Group schema is added when `schemas` is missing for the users and groups resources; other resource types must name their own schemas.

{% tabs %}
{% tab title="Table" %}
| Field          | Definition                                                                      | Example      | Default |
| -------------- | ------------------------------------------------------------------------------- | ------------ | ------- |
| Input Element  | Json path for the input in event payload                                        | request      | -       |
| Input Pattern  | JMESPath pattern applied on the input before it is used                         | {data: body} | -       |
| Output Pattern | JMESPath pattern applied on the result before it is added to the output payload | {result: @}  | -       |
{% endtab %}

{% tab title="JSON Schema" %}
```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "SCIM Based ScimCreate action eventMeta fields",
  "type": "object",
  "properties": {
    "eventMeta": {
      "type": "object",
      "properties": {
        "inputElement": {
          "type": "string",
          "definition": "Json path for the input in event payload",
          "example": "request",
          "default": null
        },
        "inputPattern": {
          "type": "string",
          "definition": "JMESPath pattern applied on the input before it is used",
          "example": "{data: body}",
          "default": null
        },
        "outputPattern": {
          "type": "string",
          "definition": "JMESPath pattern applied on the result before it is added to the output payload",
          "example": "{result: @}",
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
| Parameter          | Definition                                              | Example         | Default               |
| ------------------ | ------------------------------------------------------- | --------------- | --------------------- |
| resource           | SCIM resource type the action is about                  | Groups          | Handler user.resource |
| attributes         | Comma separated attributes to return                    | userName,emails | -                     |
| excludedAttributes | Comma separated attributes to leave out of the response | groups          | -                     |
{% endtab %}

{% tab title="JSON Schema" %}
```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "SCIM Based ScimCreate action eventMeta.parameters",
  "type": "object",
  "properties": {
    "eventMeta": {
      "type": "object",
      "properties": {
        "parameters": {
          "type": "object",
          "properties": {
            "resource": {
              "type": "string",
              "definition": "SCIM resource type the action is about",
              "example": "Groups",
              "default": null
            },
            "attributes": {
              "type": "string",
              "definition": "Comma separated attributes to return",
              "example": "userName,emails",
              "default": null
            },
            "excludedAttributes": {
              "type": "string",
              "definition": "Comma separated attributes to leave out of the response",
              "example": "groups",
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

#### ScimReplace

Replaces the resource of type `resource` with the given id with `data` in the input, and returns the resource.

{% tabs %}
{% tab title="Table" %}
| Field          | Definition                                                                      | Example      | Default |
| -------------- | ------------------------------------------------------------------------------- | ------------ | ------- |
| Input Element  | Json path for the input in event payload                                        | request      | -       |
| Input Pattern  | JMESPath pattern applied on the input before it is used                         | {data: body} | -       |
| Output Pattern | JMESPath pattern applied on the result before it is added to the output payload | {result: @}  | -       |
{% endtab %}

{% tab title="JSON Schema" %}
```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "SCIM Based ScimReplace action eventMeta fields",
  "type": "object",
  "properties": {
    "eventMeta": {
      "type": "object",
      "properties": {
        "inputElement": {
          "type": "string",
          "definition": "Json path for the input in event payload",
          "example": "request",
          "default": null
        },
        "inputPattern": {
          "type": "string",
          "definition": "JMESPath pattern applied on the input before it is used",
          "example": "{data: body}",
          "default": null
        },
        "outputPattern": {
          "type": "string",
          "definition": "JMESPath pattern applied on the result before it is added to the output payload",
          "example": "{result: @}",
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
| Parameter          | Definition                                                                                 | Example         | Default               |
| ------------------ | ------------------------------------------------------------------------------------------ | --------------- | --------------------- |
| resource           | SCIM resource type the action is about                                                     | Groups          | Handler user.resource |
| version            | Resource version (ETag) sent as If-Match, to reject the change if the resource has changed | W/"3"           | -                     |
| attributes         | Comma separated attributes to return                                                       | userName,emails | -                     |
| excludedAttributes | Comma separated attributes to leave out of the response                                    | groups          | -                     |
{% endtab %}

{% tab title="JSON Schema" %}
```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "SCIM Based ScimReplace action eventMeta.parameters",
  "type": "object",
  "properties": {
    "eventMeta": {
      "type": "object",
      "properties": {
        "parameters": {
          "type": "object",
          "properties": {
            "resource": {
              "type": "string",
              "definition": "SCIM resource type the action is about",
              "example": "Groups",
              "default": null
            },
            "version": {
              "type": "string",
              "definition": "Resource version (ETag) sent as If-Match, to reject the change if the resource has changed",
              "example": "W/\"3\"",
              "default": null
            },
            "attributes": {
              "type": "string",
              "definition": "Comma separated attributes to return",
              "example": "userName,emails",
              "default": null
            },
            "excludedAttributes": {
              "type": "string",
              "definition": "Comma separated attributes to leave out of the response",
              "example": "groups",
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

#### ScimPatch

Changes the resource of type `resource` with the given id, and returns the resource when the provider sends it back. `data` in the input can be either:

* an object of attributes to replace
* a list of patch operations (e.g. `[{"op": "add", "path": "emails", "value": [...]}]`)
* a full PatchOp message with `Operations`

{% tabs %}
{% tab title="Table" %}
| Field          | Definition                                                                      | Example      | Default |
| -------------- | ------------------------------------------------------------------------------- | ------------ | ------- |
| Input Element  | Json path for the input in event payload                                        | request      | -       |
| Input Pattern  | JMESPath pattern applied on the input before it is used                         | {data: body} | -       |
| Output Pattern | JMESPath pattern applied on the result before it is added to the output payload | {result: @}  | -       |
{% endtab %}

{% tab title="JSON Schema" %}
```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "SCIM Based ScimPatch action eventMeta fields",
  "type": "object",
  "properties": {
    "eventMeta": {
      "type": "object",
      "properties": {
        "inputElement": {
          "type": "string",
          "definition": "Json path for the input in event payload",
          "example": "request",
          "default": null
        },
        "inputPattern": {
          "type": "string",
          "definition": "JMESPath pattern applied on the input before it is used",
          "example": "{data: body}",
          "default": null
        },
        "outputPattern": {
          "type": "string",
          "definition": "JMESPath pattern applied on the result before it is added to the output payload",
          "example": "{result: @}",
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
| Parameter          | Definition                                                                                 | Example         | Default               |
| ------------------ | ------------------------------------------------------------------------------------------ | --------------- | --------------------- |
| resource           | SCIM resource type the action is about                                                     | Groups          | Handler user.resource |
| version            | Resource version (ETag) sent as If-Match, to reject the change if the resource has changed | W/"3"           | -                     |
| attributes         | Comma separated attributes to return                                                       | userName,emails | -                     |
| excludedAttributes | Comma separated attributes to leave out of the response                                    | groups          | -                     |
{% endtab %}

{% tab title="JSON Schema" %}
```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "SCIM Based ScimPatch action eventMeta.parameters",
  "type": "object",
  "properties": {
    "eventMeta": {
      "type": "object",
      "properties": {
        "parameters": {
          "type": "object",
          "properties": {
            "resource": {
              "type": "string",
              "definition": "SCIM resource type the action is about",
              "example": "Groups",
              "default": null
            },
            "version": {
              "type": "string",
              "definition": "Resource version (ETag) sent as If-Match, to reject the change if the resource has changed",
              "example": "W/\"3\"",
              "default": null
            },
            "attributes": {
              "type": "string",
              "definition": "Comma separated attributes to return",
              "example": "userName,emails",
              "default": null
            },
            "excludedAttributes": {
              "type": "string",
              "definition": "Comma separated attributes to leave out of the response",
              "example": "groups",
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

#### ScimDelete

Deletes the resource of type `resource` with the given id.

{% tabs %}
{% tab title="Table" %}
| Field         | Definition                                              | Example      | Default |
| ------------- | ------------------------------------------------------- | ------------ | ------- |
| Input Element | Json path for the input in event payload                | request      | -       |
| Input Pattern | JMESPath pattern applied on the input before it is used | {data: body} | -       |
{% endtab %}

{% tab title="JSON Schema" %}
```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "SCIM Based ScimDelete action eventMeta fields",
  "type": "object",
  "properties": {
    "eventMeta": {
      "type": "object",
      "properties": {
        "inputElement": {
          "type": "string",
          "definition": "Json path for the input in event payload",
          "example": "request",
          "default": null
        },
        "inputPattern": {
          "type": "string",
          "definition": "JMESPath pattern applied on the input before it is used",
          "example": "{data: body}",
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
| Parameter | Definition                                                                                 | Example | Default               |
| --------- | ------------------------------------------------------------------------------------------ | ------- | --------------------- |
| resource  | SCIM resource type the action is about                                                     | Groups  | Handler user.resource |
| version   | Resource version (ETag) sent as If-Match, to reject the change if the resource has changed | W/"3"   | -                     |
{% endtab %}

{% tab title="JSON Schema" %}
```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "SCIM Based ScimDelete action eventMeta.parameters",
  "type": "object",
  "properties": {
    "eventMeta": {
      "type": "object",
      "properties": {
        "parameters": {
          "type": "object",
          "properties": {
            "resource": {
              "type": "string",
              "definition": "SCIM resource type the action is about",
              "example": "Groups",
              "default": null
            },
            "version": {
              "type": "string",
              "definition": "Resource version (ETag) sent as If-Match, to reject the change if the resource has changed",
              "example": "W/\"3\"",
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

#### ScimAddMembers

Adds `members` in the input (a list of resource ids or `{"value": ...}` objects) to the group with the given id.

{% tabs %}
{% tab title="Table" %}
| Field          | Definition                                                                      | Example      | Default |
| -------------- | ------------------------------------------------------------------------------- | ------------ | ------- |
| Input Element  | Json path for the input in event payload                                        | request      | -       |
| Input Pattern  | JMESPath pattern applied on the input before it is used                         | {data: body} | -       |
| Output Pattern | JMESPath pattern applied on the result before it is added to the output payload | {result: @}  | -       |
{% endtab %}

{% tab title="JSON Schema" %}
```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "SCIM Based ScimAddMembers action eventMeta fields",
  "type": "object",
  "properties": {
    "eventMeta": {
      "type": "object",
      "properties": {
        "inputElement": {
          "type": "string",
          "definition": "Json path for the input in event payload",
          "example": "request",
          "default": null
        },
        "inputPattern": {
          "type": "string",
          "definition": "JMESPath pattern applied on the input before it is used",
          "example": "{data: body}",
          "default": null
        },
        "outputPattern": {
          "type": "string",
          "definition": "JMESPath pattern applied on the result before it is added to the output payload",
          "example": "{result: @}",
          "default": null
        }
      }
    }
  }
}
```
{% endtab %}
{% endtabs %}

#### ScimRemoveMembers

Removes `members` in the input (a list of resource ids or `{"value": ...}` objects) from the group with the given id.

{% tabs %}
{% tab title="Table" %}
| Field          | Definition                                                                      | Example      | Default |
| -------------- | ------------------------------------------------------------------------------- | ------------ | ------- |
| Input Element  | Json path for the input in event payload                                        | request      | -       |
| Input Pattern  | JMESPath pattern applied on the input before it is used                         | {data: body} | -       |
| Output Pattern | JMESPath pattern applied on the result before it is added to the output payload | {result: @}  | -       |
{% endtab %}

{% tab title="JSON Schema" %}
```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "SCIM Based ScimRemoveMembers action eventMeta fields",
  "type": "object",
  "properties": {
    "eventMeta": {
      "type": "object",
      "properties": {
        "inputElement": {
          "type": "string",
          "definition": "Json path for the input in event payload",
          "example": "request",
          "default": null
        },
        "inputPattern": {
          "type": "string",
          "definition": "JMESPath pattern applied on the input before it is used",
          "example": "{data: body}",
          "default": null
        },
        "outputPattern": {
          "type": "string",
          "definition": "JMESPath pattern applied on the result before it is added to the output payload",
          "example": "{result: @}",
          "default": null
        }
      }
    }
  }
}
```
{% endtab %}
{% endtabs %}

#### ScimBulk

Sends several operations in one request to `/Bulk`, and returns the BulkResponse. `data` in the input can be a list of bulk operations or a full BulkRequest message. The provider must support bulk operations, which can be checked with ScimDiscover.

{% tabs %}
{% tab title="Table" %}
| Field          | Definition                                                                      | Example      | Default |
| -------------- | ------------------------------------------------------------------------------- | ------------ | ------- |
| Input Element  | Json path for the input in event payload                                        | request      | -       |
| Input Pattern  | JMESPath pattern applied on the input before it is used                         | {data: body} | -       |
| Output Pattern | JMESPath pattern applied on the result before it is added to the output payload | {result: @}  | -       |
{% endtab %}

{% tab title="JSON Schema" %}
```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "SCIM Based ScimBulk action eventMeta fields",
  "type": "object",
  "properties": {
    "eventMeta": {
      "type": "object",
      "properties": {
        "inputElement": {
          "type": "string",
          "definition": "Json path for the input in event payload",
          "example": "request",
          "default": null
        },
        "inputPattern": {
          "type": "string",
          "definition": "JMESPath pattern applied on the input before it is used",
          "example": "{data: body}",
          "default": null
        },
        "outputPattern": {
          "type": "string",
          "definition": "JMESPath pattern applied on the result before it is added to the output payload",
          "example": "{result: @}",
          "default": null
        }
      }
    }
  }
}
```
{% endtab %}
{% endtabs %}

#### ScimDiscover

Returns what the provider supports, based on `type`: `config` for ServiceProviderConfig, `resourceTypes` for ResourceTypes or `schemas` for Schemas. For resource types and schemas, an id can be given to return a single one.

{% tabs %}
{% tab title="Table" %}
| Field          | Definition                                                                      | Example      | Default |
| -------------- | ------------------------------------------------------------------------------- | ------------ | ------- |
| Input Element  | Json path for the input in event payload                                        | request      | -       |
| Input Pattern  | JMESPath pattern applied on the input before it is used                         | {data: body} | -       |
| Output Pattern | JMESPath pattern applied on the result before it is added to the output payload | {result: @}  | -       |
{% endtab %}

{% tab title="JSON Schema" %}
```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "SCIM Based ScimDiscover action eventMeta fields",
  "type": "object",
  "properties": {
    "eventMeta": {
      "type": "object",
      "properties": {
        "inputElement": {
          "type": "string",
          "definition": "Json path for the input in event payload",
          "example": "request",
          "default": null
        },
        "inputPattern": {
          "type": "string",
          "definition": "JMESPath pattern applied on the input before it is used",
          "example": "{data: body}",
          "default": null
        },
        "outputPattern": {
          "type": "string",
          "definition": "JMESPath pattern applied on the result before it is added to the output payload",
          "example": "{result: @}",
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
| Parameter | Definition                                           | Example | Default |
| --------- | ---------------------------------------------------- | ------- | ------- |
| type      | Discovery endpoint: config, resourceTypes or schemas | schemas | config  |
{% endtab %}

{% tab title="JSON Schema" %}
```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "SCIM Based ScimDiscover action eventMeta.parameters",
  "type": "object",
  "properties": {
    "eventMeta": {
      "type": "object",
      "properties": {
        "parameters": {
          "type": "object",
          "properties": {
            "type": {
              "type": "string",
              "definition": "Discovery endpoint: config, resourceTypes or schemas",
              "example": "schemas",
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

#### Unsupported Actions

Login, Refresh, Validate, Logout and UserLogout are not supported, as SCIM does not sign users in or issue tokens (use an authentication handler such as OIDC Based or SAML Based for these).
