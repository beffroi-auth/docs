---
title: SCIM
description: Provisioning from a directory under SCIM 2.0, what an instance serves of it, the directory the operator declares, and what is not built.
---

# SCIM

SCIM 2.0 (RFC 7643, RFC 7644) is how a directory, Microsoft Entra ID or Okta among them, pushes the persons and the
groups of an organisation into a provider, keeps them in step and deactivates them the day they leave, so that
nobody creates a person by hand. Beffroi is the service provider of the protocol, the side a directory pushes to.

!!! warning "A directory cannot push anything yet"

    The endpoints are served behind their switch and read the body of a request, but none of them reads or writes a
    person or a group: the token a directory authenticates with, and the resources it writes, are not built. Every
    request is answered with an error.

## What is built

| Part | State |
|---|---|
| [The package `beffroi/scim`](../../developers/scim/package.md) | The reading of the body of a request and of its names, and the filter language of RFC 7644 §3.4.2.2 within its bounds. Its sources are in the monorepo `beffroi-auth/beffroi`, mirrored read only into `beffroi-auth/scim` |
| [The endpoints](endpoints.md) under `/scim/v2` | Served once the operator turns them on, each answering an error document: `501` for what it would do, after the body of a write is read within its bounds |
| [The directory](directory.md) | Declared by the operator, with its name and the domains it answers for. The core holds the rules of a person it creates, the source they name and the author of the act |
| [Filters](filters.md) | In the package. No endpoint reads a `filter` |
| The token of a directory | Not built: no request names a directory, and none is asked for a token |
| The resources a directory writes | Not built: creating, reading, replacing, patching, deactivating and deleting a person or a group, and the memberships it gives |
| Discovery, `/ServiceProviderConfig`, `/ResourceTypes` and `/Schemas` | Not built: each answers `501` |

## What the identity model holds already

- **A membership carries its source**, `local`, `upstream_claims` or `scim`, and an administrator takes back no
  membership a directory gave ([groups](../people/groups.md#where-a-membership-comes-from)).
- **A person names the source that created them**, a directory being one of them, and what a source holds, a
  manual description does not change ([the source](../people/users.md#the-source-that-created-a-person)).
- **A person and a group count a version and date their last change**, the values `meta.version` and
  `meta.lastModified` stand for in SCIM (RFC 7644 §3.14, RFC 7643 §3.1). No answer carries them.
- **A username is compared as RFC 7644 §5 asks of a `userName`**, by the UsernameCaseMapped profile of PRECIS
  ([the username](../people/users.md#the-username)), and a password is prepared by the OpaqueString profile it asks
  of a `password` ([passwords](../people/credentials/passwords.md#what-a-password-has-to-be)).

## What it does not do

Beffroi pushes to no other directory and is no SCIM client. Signing a person in against the identity provider of
their organisation is federation, not provisioning, and it has [its own
place](../../operators/saml/upstream-identity-providers.md) in the SAML section.
