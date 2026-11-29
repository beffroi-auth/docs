---
title: SCIM
description: The SCIM 2.0 endpoints under /scim/v2 on the protocol plane, the switch that turns them on, what they answer while no resource of a directory is built, and the bound of a body beside the one of the web server.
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

## What it answers

Every operation answers `501`, `The provider does not serve this operation.`, once a write has read its body
within its bounds, and every answer under `/scim/v2` of a process of the protocol plane is the error document
of RFC 7644 §3.12, `application/scim+json` with `Cache-Control: no-store`, and
`Cross-Origin-Resource-Policy: same-origin` below `/scim/v2/`. A request spends the budget of the address it
comes from before its body is read, `BEFFROI_LOAD_ORIGIN_LIMIT` in a window of
`BEFFROI_LOAD_ORIGIN_INTERVAL` ([the journal and the load](../application/configuration.md#the-journal-and-the-load)),
and past it the answer is `429` with `Retry-After`. [The endpoints](../../administrators/scim/endpoints.md) say
what each route answers, and every step a body is read through.

**The body of a write is read up to 524 288 bytes**, one byte past at most, and a longer one is answered `413`
with that document. The site of `SERVER_NAME` reads a body of 2 MiB at most, `CADDY_REQUEST_BODY_MAX_SIZE` in
the image ([the web server](../application/configuration.md#the-web-server)): a body between the two bounds is
answered by the provider, and a longer one by Caddy, with a `413` that is no SCIM document. A deployment that
lowers `CADDY_REQUEST_BODY_MAX_SIZE` below 512 KiB has Caddy refuse what the provider would read.

**The provider writes no value of a parameter of the query in its logs**, neither Symfony nor Caddy
([the logs](../application/observability.md#the-logs)). What a proxy in front of the deployment logs of a
query string is set on that proxy.

## What is not built

The resources a directory writes, the persons and the groups of the tenant they stand for, the token a directory
authenticates with, discovery, and the filter of `GET /Users` and `GET /Groups` (RFC 7644 §3.4.2.2), which no
endpoint evaluates while those answer `501`: [what is built](../../administrators/scim/index.md#what-is-built).
`/Bulk` (RFC 7644 §3.7), the search by `POST` (§3.4.3) and `/Me` (§3.11) are operations the provider does not
serve, and no part of what is left to build.

[:beffroi-arrow-right: The directory of the tenant](directories.md)
