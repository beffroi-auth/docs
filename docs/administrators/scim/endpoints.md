---
title: The endpoints
description: What an instance answers under /scim/v2, the switch that serves it, the body of a write read within its bounds, and the error document of every answer.
---

# The endpoints

The endpoints of SCIM are under `/scim/v2`, the base path ending in the version right before the endpoint (RFC 7644
§3.13), on the [protocol plane](../../operators/application/routes-and-planes.md#the-planes) of the instance, the one
its clients call server to server. None of them asks for a token, and none reads or writes a person or a group:
each answers an error.

## The switch

SCIM is off unless the operator of the instance turns it on, with `BEFFROI_SCIM` set to `true` ([the
configuration](../../operators/application/configuration.md)). Off, nothing of it is built: every path under
`/scim/v2` answers the `404` of a path the provider does not know, whatever its method, and spends no budget. A
process that does not serve the protocol plane answers them so too, as it answers any path it does not serve.

## What each route answers

| Path | Method | Answer |
|---|---|---|
| `/Users`, `/Groups` | `GET` | `501` |
| `/Users`, `/Groups` | `POST` | The body read, [below](#the-body-of-a-write), then `501` |
| `/Users/{id}`, `/Groups/{id}` | `GET`, `DELETE` | `501` |
| `/Users/{id}`, `/Groups/{id}` | `PUT`, `PATCH` | The body read, then `501` |
| `/ServiceProviderConfig`, `/ResourceTypes`, `/ResourceTypes/{name}`, `/Schemas`, `/Schemas/{urn}` | `GET` | `501` |
| `/Bulk`, `/.search`, `/Users/.search`, `/Groups/.search`, `/Me` | Any | `501`: the bulk operations (RFC 7644 §3.7), the search by `POST` (§3.4.3) and `/Me` (§3.11) are not served |

`501` says `The provider does not serve this operation.` A path under `/scim/v2` that names no endpoint, `/scim/v2`
itself and a path ending with a slash included, answers `404`, and a method an endpoint does not serve answers `405`
with `Allow`. A path is read decoded once, as the router reads it, so `/%73cim/v2/Users` is a path of SCIM.

**Every request spends the budget of its origin first**, before anything of it is read ([attempts and
budgets](../../operators/application/security.md#attempts-and-budgets)). Past it, the answer is `429` with
`Retry-After`, and `Too many requests were sent to this provider; this one was not served. Try again after the
delay the Retry-After header gives.`

## The body of a write

`POST`, `PUT` and `PATCH` read their body before they answer, step by step, and the first rule the body breaks
answers. A body that passes every step answers `501`.

| Step | Rule | Refused with |
|---|---|---|
| The type | `Content-Type` is `application/scim+json` or `application/json`, read without case, with `charset=utf-8`, quoted or not, as its one parameter; a body without a type is read as `application/scim+json` (RFC 7644 §3.8) | `415` |
| The coding | No `Content-Encoding`, or `identity`: a body is never inflated | `415`, with `Accept-Encoding: identity` (RFC 9110 §12.5.3) |
| The bytes | 524 288 bytes at most, read only once the type and the coding are accepted | `413` |
| The structure | One JSON document (RFC 8259), read before it is decoded: 8 levels of nesting, 16 384 values, 1 000 elements in an array and 100 names in an object at most, and no name twice in an object once its escapes are decoded (RFC 7493 §2.3), so `{"op":"add","op":"remove"}` is refused | `413` past a bound; `400` `invalidSyntax` for what is no JSON and for a name twice |
| The document | UTF-8, with an object at the top | `400` `invalidSyntax` |
| The names | Each name of each object, nested ones and those in arrays included, is in US-ASCII and an attribute name of RFC 7643 §2.1 or `$ref`, with an optional sub-attribute and an optional URN prefix (RFC 7644 §3.10), folded by ASCII alone; and no two names of an object name one attribute, an attribute and one of its sub-attributes, or a schema and one of its attributes | `400` `invalidSyntax` |
| The URN of a name | One of the three schemas the provider serves, `urn:ietf:params:scim:schemas:core:2.0:User`, `urn:ietf:params:scim:schemas:extension:enterprise:2.0:User` and `urn:ietf:params:scim:schemas:core:2.0:Group` | `400` `invalidValue`; `400` `invalidSyntax` for what begins with `urn:` and is no URN (RFC 8141 §2) |

The names are read one at a time, in the order of the document, each against both of the last two rows.
A name without a URN is an attribute of the schema of the endpoint, `User` on `/Users` and `Group` on `/Groups`, and
the names inside the object of an extension are attributes of that extension.

## The error document

Every answer is `application/scim+json`, with `Cache-Control: no-store` (RFC 7644 §8.1), and is the error document
of RFC 7644 §3.12:

``` json
{
  "schemas": ["urn:ietf:params:scim:api:messages:2.0:Error"],
  "status": "415",
  "detail": "The body of the request is not sent as application/scim+json or application/json in UTF-8."
}
```

`status` is a JSON string, `scimType` is there when the refusal has one, and `detail` is a sentence of the provider
that quotes nothing of the request: a refusal raised around the endpoints, a path or a method no route serves, says
its status, `Not Found` or `Method Not Allowed`. Anything else that fails is a `500`, `The provider failed to serve
this request.`
