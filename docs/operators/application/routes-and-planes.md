---
title: Routes and planes
description: Where the routes are imported, the planes their names carry, and restricting a process to its planes.
---

# Routes and planes

Every route of the provider is declared on its controller, in `src/Controller/`, one action per class, and
its name carries its plane: `beffroi_protocol_*` for what a client or a resource server calls,
`beffroi_interaction_*` for what a browser reads. The administration API of the tenant is a third plane,
`beffroi_administration_*`, whose controllers are in `src/Administration/Controller/` and which a process of its
own serves. `BEFFROI_PLANE` restricts a process to its planes, so that a provider can serve the protocol on
machines a browser never reaches, from the same build.

## Importing the routes

``` yaml title="config/routes/beffroi.yaml"
beffroi:
    resource: '../beffroi/routes.php'
```

`config/beffroi/routes.php` routes the controllers of `src/Controller/` by their attributes, and the
application imports it with no prefix.

**The issuer is an origin.** Every endpoint the provider announces is located under the origin of the issuer
and the path the router gives it, never under the `Host` of the request. The application imports its routes at
the root, and the issuer of its tenant is an origin with no path. An issuer with a path is refused where the
application reads the tenant of its configuration: `beffroi:tenant:synchronize` refuses it, and so does every
request that reads the tenant. The issuer `https://example.com/idp` gives:

``` text
The issuer "https://example.com/idp" carries a path: the issuer of a tenant is an origin, the routes of the provider being served at its root.
```

A proxy that serves the provider under a path does not change that. Symfony reads the prefix a proxy forwards in
`X-Forwarded-Prefix` only when `SYMFONY_TRUSTED_HEADERS` names it, and the router then writes every path under
that prefix, where an issuer that is an origin does not make clients look: the first request that needs the
endpoints is refused. Behind such a proxy, the issuer `https://example.com` gives:

``` text
The discovery document is served at "https://example.com/idp/.well-known/openid-configuration" but the issuer "https://example.com" makes clients look for it at "https://example.com/.well-known/openid-configuration" (OIDC Discovery section 4.1): mount the routes of the provider under the path of the issuer.
```

The metadata of both SAML roles are held to the same rule, and refused the same way.

**The root is not a route of the provider.** No route of `config/beffroi/routes.php` is `/`. The application,
whose issuer is an origin, sends `/` to the home of the account with a route of its own,
`beffroi_interaction_home` in `config/routes/home.yaml`, whose name carries the interaction plane, so a process
that serves the protocol alone answers it `404` like every page meant for a browser.

!!! warning "The routes are imported by name, never through `routing.controllers`"

    The `routing.controllers` resource Symfony 8.2 offers routes every service that carries a `#[Route]`
    attribute, whatever file imports it and with no prefix. It would put the endpoints of the conformance
    tools below in every environment.
    The application does not use it: each file of `config/routes/` names the resource it imports.

### Two files for development only

The application holds two more files of routes, which `config/beffroi/routes.php` does not import: the
endpoints the FIDO Conformance Tools drive, and the endpoint the OpenID conformance suite answers a backchannel
request with when nobody is there to answer it. They are not an API of the product. The application imports
them in development only, each under a prefix of its own, and its image carries neither:

``` yaml title="config/routes/fido_conformance.yaml"
when@dev:
    beffroi_fido_conformance:
        resource: '../beffroi/routes/fido-conformance.php'
        prefix: /fido/conformance
```

``` yaml title="config/routes/ciba_conformance.yaml"
when@dev:
    beffroi_ciba_conformance:
        resource: '../beffroi/routes/ciba-conformance.php'
        prefix: /ciba/conformance
```

Their names, `beffroi_fido_conformance_*` and `beffroi_ciba_conformance_approval`, carry no plane.

## The planes

| Plane | Route names | Who calls it | What is on it |
|---|---|---|---|
| Protocol | `beffroi_protocol_*` | A client or a resource server, server to server | The discovery document and the RFC 8414 metadata, the JWK Set, the token, UserInfo, introspection, revocation, pushed authorization, device authorization, backchannel authentication and registration endpoints, the metadata of both SAML roles, and the endpoints of [SCIM](../scim/index.md) under `/scim/v2` while `BEFFROI_SCIM` turns them on |
| Interaction | `beffroi_interaction_*` | A browser, with a person in front of it | The pages and the redirections a browser follows, and what those pages fetch: the authorization endpoint, the login, the consent, the logout, the device page, third party initiated login, the pages a ticket opens, where a person poses a passkey, a new password or an authenticator application without a session, the choice of a language and of a theme, the pages of the account and the archive they hand over as a file, the options of a passkey ceremony in JSON, the scripts the pages load, and the SAML services a browser carries messages to |
| Administration | `beffroi_administration_*` | A client of the administration API, with the token of an administrator of the tenant | The tenant and the contact it gives its people, its clients and deleting one that registered itself, its initial access tokens, its signing keys, the keys that sign its mail, the statistics and the health of the instance, its groups and their members, a page at a time, and the people of the tenant: finding, creating, changing, disabling and enabling one, their sessions that have not ended, one past its expiry included, and ending one, revoking a credential, their journal, the applications they agreed to and taking a consent back, and the tickets that let a person pose a passkey, a new password or an authenticator application |

[:beffroi-arrow-right: Every route, with its method and path](../../developers/reference/endpoints.md)

What tells the planes apart is the name and nothing else. A route is of the protocol plane because its name
starts `beffroi_protocol_`, so a route the provider gains is in its plane by being routed, and a route whose
name starts with none of the three prefixes belongs to no plane. Every route the image serves carries one; the routes of no plane
are the ones a development stack adds, the endpoints of the conformance tools above among them.

## Restricting a process to its planes

| `BEFFROI_PLANE` | What the process serves |
|---|---|
| `provider` | The interaction and protocol planes, and the routes of no plane, never the administration API. The default when the variable is not set, and what `.env` says |
| `interaction` | The routes of the interaction plane, and the routes of no plane |
| `protocol` | The routes of the protocol plane, and the routes of no plane |
| `administration` | The administration API alone: the process routes a request to the API and to nothing else. It is the value the worker of `/etc/frankenphp/administration.Caddyfile` sets, and that worker keeps it whatever `BEFFROI_PLANE` the container sets |

The variable is read by the process and not compiled into the container, so one build serves the first three. A
process of the administration, whose routes differ, compiles its own container beside theirs.
The processes of those three import the same routes and declare the same firewalls; what differs between the process that
serves the browsers and the one that serves the clients is one variable of its environment, which the second
sets to:

``` dotenv
BEFFROI_PLANE=protocol
```

**A route of the other plane answers `404`** in a process of the interaction or of the protocol plane, the answer
an unknown path gets, and the exception says why:

``` text
The route "beffroi_interaction_login" belongs to a plane this process does not serve (BEFFROI_PLANE=protocol).
```

The refusal is made once the router has named the route and before the firewall reads anything, so a
request refused for its plane opens no session and is not counted against the load budget of its origin. A
route of no plane, an endpoint of the conformance tools on a development stack, is never refused. A process of
the administration routes no request to the other planes: their paths are paths the API does not serve, which
it answers like any other once it has read the token of the request.

**A value that is none of the four refuses every request of the process**, the routes of no plane included.
A plane nobody spelled right is not `provider`.

## What every route of a plane carries

Being of a plane is also what decides what the provider puts around a route.

- **The budget of its origin.** Every request to a route of any plane is counted against the address it
  comes from, before the firewall, and refused with `429` once the budget is spent.
  [Attempts and budgets](security.md#attempts-and-budgets) says how much and in which shape.
- **The headers of a page.** Every page the provider renders on the interaction plane carries
  `X-Frame-Options: DENY`, `Content-Security-Policy: frame-ancestors 'none'`, `Referrer-Policy: no-referrer`
  and a `Cache-Control` that says `no-store`. The policy is a floor, which the application replaces with the
  one `config/packages/nelmio_security.yaml` writes, and [the pages](pages.md#the-headers-of-a-page) say what a
  page adds to it.
- **The rule of a post from another site**, which is read on the interaction plane alone.
  [Security](security.md#a-post-from-another-site) says which posts it reaches.

The application answers CORS on six endpoints, from `config/packages/nelmio_cors.yaml`: the discovery
documents, the JWK Set, the token endpoint, UserInfo, revocation and the pushed authorization request, to any
origin and never with credentials. No other route carries a CORS header.

## A second origin for the clients that present a certificate

A deployment whose TLS listener asks for a client certificate on a host of its own names that host in
`BEFFROI_MTLS_ORIGIN`, which the application reads into `mutual_tls.origin`, and the endpoints are located a
second time under it, with the same paths (RFC 8705 §5):

``` dotenv
BEFFROI_MTLS_ORIGIN=https://mtls.op.example.com
```

The discovery document announces six of them in `mtls_endpoint_aliases`: the token, UserInfo, introspection,
revocation, pushed authorization request and device authorization endpoints. The issuer does not change: an alias
is another way to the same provider, not another provider. With no origin named, the provider serves no mutual TLS:
the document announces no alias, neither `tls_client_auth` nor `self_signed_tls_client_auth` is wired, and no token
is bound to a certificate. With an origin, `tls_client_auth` is wired only while
`BEFFROI_MTLS_CERTIFICATE_AUTHORITIES` names the authorities whose certificates the provider accepts for it
([TLS and the hosts](deployment.md#tls-and-the-hosts)). A deployment whose listener writes the certificate in
`SSL_CLIENT_CERT` on the host of the issuer itself, which the site of `SERVER_NAME` never does, names that host.

[:beffroi-arrow-right: Mutual TLS](../../developers/oidc/sender-constrained/mutual-tls.md)
