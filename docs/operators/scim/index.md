---
title: SCIM
description: The SCIM 2.0 endpoints under /scim/v2 on the protocol plane, the switch that turns them on, what each one answers while no resource of a directory is built, and the bounds of the body of a write.
---

# SCIM

SCIM 2.0 is how a directory pushes the persons and the groups of an organisation to a provider (RFC 7643,
RFC 7644). The application serves its endpoints under `/scim/v2`, on the protocol plane, while `BEFFROI_SCIM`
turns them on, and the tenant names the directory that pushes to it in `BEFFROI_DIRECTORIES`:
[the directory of the tenant](directories.md).

!!! warning "No resource is written or read yet"

    The endpoints are routed, and the writes read the body a request carries, but every operation answers
    `501`: no person or group is created, read, replaced, patched or deleted, no filter is evaluated, and no
    token of a directory is issued or asked for. A deployment that turns SCIM on serves the answers below to
    whoever asks.

## Turning it on

| Variable | In `.env` | What it decides |
|---|---|---|
| `BEFFROI_SCIM` | `false` | Whether the tenant serves SCIM, `true` or `false`, an empty one reading `false` |

``` dotenv
BEFFROI_SCIM=true
```

The switch is read when a process builds what it changes, so turning it on or off is a restart of the
processes and not a new image. Off, nothing of the module is built, and every path under `/scim/v2`, whatever
its method, answers `404` as a path the provider does not know, before the router reads it: such a request
spends no load budget.

On, a process of the protocol plane serves the endpoints, under `BEFFROI_PLANE` `provider` or `protocol`
([routes and planes](../application/routes-and-planes.md)). A process of the interaction plane answers every
path under `/scim/v2` `404`, as it does with SCIM off, and the administration API answers them as every path it
does not serve.

## What the endpoints answer

While SCIM is on, every answer a process of the protocol plane gives under `/scim/v2` is a SCIM document,
`application/scim+json` (RFC 7644 §8.1), with
`Cache-Control: no-store`, and `Cross-Origin-Resource-Policy: same-origin` below `/scim/v2/`. An error is the
document of RFC 7644 §3.12: `schemas`, the `status` as a string, a `scimType` where one applies, and a `detail`
written from the rule the provider applied, never from what the request carried.

| Endpoint | Method | Answer |
|---|---|---|
| `/Users`, `/Groups` | `POST` | The body read under the schema of the endpoint, [below](#the-body-of-a-write), then `501` |
| `/Users/{id}`, `/Groups/{id}` | `PUT`, `PATCH` | The body read the same way, then `501` |
| `/Users`, `/Users/{id}`, `/Groups`, `/Groups/{id}` | `GET` | `501` |
| `/Users/{id}`, `/Groups/{id}` | `DELETE` | `501` |
| `/ServiceProviderConfig`, `/ResourceTypes`, `/ResourceTypes/{name}`, `/Schemas`, `/Schemas/{urn}` | `GET` | `501` |
| `/Bulk`, `/.search`, `/Users/.search`, `/Groups/.search`, `/Me` | Any | `501` |

A `501` says `The provider does not serve this operation.` The provider answers the rest of what reaches
`/scim/v2` with a document of the same shape:

| Status | When | Its `detail` |
|---|---|---|
| `404` | A path under `/scim/v2` that names no endpoint, `/scim/v2` itself among them, and a path that ends with a slash, as no endpoint of RFC 7644 §3.2 does | `Not Found` |
| `405` | A method the endpoint does not serve, with the `Allow` of those it serves (RFC 9110 §15.5.6) | `Method Not Allowed` |
| `429` | The budget of the address the request comes from is spent, with a `Retry-After` ([attempts and budgets](../application/security.md#attempts-and-budgets)) | `Too many requests were sent to this provider; this one was not served. Try again after the delay the Retry-After header gives.` |
| `500` | Anything else that failed | `The provider failed to serve this request.` |

## The body of a write

A `POST`, a `PUT` or a `PATCH` reads its body before it answers `501`, in this order, and the first rule a
body breaks is the answer: nothing after it is read.

| What is read | What passes | Refused with |
|---|---|---|
| `Content-Type` | `application/scim+json` or `application/json`, read without case, with `charset` as the one parameter, once, its value `utf-8`. A body sent without a type is read as `application/scim+json` (RFC 7644 §3.8) | `415` |
| `Content-Encoding` | None, empty, or `identity`: a body is never inflated | `415`, with `Accept-Encoding: identity` (RFC 9110 §12.5.3) |
| Its length | 524 288 bytes, read one byte past at most | `413` (RFC 9110 §15.5.14) |
| Its shape, before anything is decoded | 8 levels of arrays and objects, 16 384 values, 1 000 elements in an array, 100 names in an object | `413` |
| Its syntax | JSON (RFC 8259), no object holding a name twice (RFC 7493 §2.3), an object at the top, in UTF-8 | `400` `invalidSyntax` |
| Its names | Each the name of an attribute (RFC 7643 §2.1) or `$ref`, in printable US-ASCII, compared without ASCII case, no two of an object naming one attribute | `400` `invalidSyntax` |
| The schemas its names carry | `User`, its `EnterpriseUser` extension and `Group`, the three schemas the provider serves (RFC 7644 §3.10) | `400` `invalidValue` |

The site of `SERVER_NAME` reads a body of 2 MiB at most, `CADDY_REQUEST_BODY_MAX_SIZE` in the image
([the web server](../application/configuration.md#the-web-server)), so a body between the two bounds is
answered by the provider with the document above, and a longer one by Caddy, with a `413` that is no SCIM
document.

The provider writes no value of a parameter of the query in its logs, neither Symfony nor Caddy
([the logs](../application/observability.md#the-logs)). What a proxy in front of the deployment logs of a
query string is set on that proxy.

## What is not built

- **The resources.** The `User` and `Group` resources a directory creates, reads, replaces, patches and deletes,
  and the persons and groups of the tenant they stand for.
- **The token of a directory** (RFC 7644 §2), and the load budget a directory spends.
- **Discovery**: `/ServiceProviderConfig`, `/ResourceTypes` and `/Schemas` (RFC 7644 §4) answer `501` like
  the rest.
- **The filter** of `GET /Users` and `GET /Groups` (RFC 7644 §3.4.2.2), which no endpoint evaluates while
  those answer `501`.

`/Bulk` (RFC 7644 §3.7), the search by `POST` (§3.4.3) and `/Me` (§3.11) are operations the provider does
not serve, and no part of what is left to build.

[:beffroi-arrow-right: The directory of the tenant](directories.md)
