---
title: The directory
description: The directory the operator declares for a tenant, its name and its domains, and the rules a person it creates is held to.
---

# The directory

The directory of a tenant is declared by the operator of the instance, one at most, by its name and the domains it
answers for, in `BEFFROI_DIRECTORIES` ([the directory of the tenant](../../operators/scim/directories.md#declaring-it)):

``` dotenv
BEFFROI_DIRECTORIES='{"Entra ID":{"domains":["acme.example"]}}'
```

A directory the environment does not declare does not exist. The instance refuses a second directory, a name no
author can hold, a directory without a domain and a domain that is no name of the DNS when the service that reads the
declaration is built, which nothing in the instance builds yet ([what its declaration is held
to](../../operators/scim/directories.md#what-its-declaration-is-held-to)).

!!! note "No person names a directory yet"

    No endpoint creates a person for a directory: its token and the resources it writes are [not
    built](index.md#what-is-built). What follows is what the core holds a person a directory creates to.

## Its name

The name is plain text of 1 to 255 characters, never blank. It is what a person reads on the page of their account
beside each field the directory holds, "Held by the directory Entra ID", what the administration API writes as
their source, `{"kind": "directory", "name": "Entra ID"}`, and what the [journal](../people/journal.md#who-did-it)
names it by when it is the author of an act, `{"kind": "directory", "name": "Entra ID"}` as well.

**The name is the identity of the directory, and never changes.** Each person it creates names it as their source,
so a directory declared under another name is another directory, and the persons of the first are held by no
declared one.

## Its domains

An address a directory gives a person it creates is verified when its domain is one of the directory's, whole, and
unverified otherwise: a subdomain, another domain, or a domain no reading of the DNS takes. The person confirms an
unverified address on the page of their account, and the write sends no confirmation. A phone number it gives is
never verified.

## A person it creates

| Rule | What it says |
|---|---|
| The source | The directory, by its name, holding the address, and the claims of the profile, the phone number and the postal address it said ([the source](../people/users.md#the-source-that-created-a-person)) |
| The subject | Drawn opaque, from nothing the directory sent |
| The username and the address | A username or an address another person of the tenant holds, of any source, as a mailbox or as a username, is refused, never taken over |
| The address afterwards | Held by nobody else: no local person is created with it nor given it, and the administration API answers such a write `409` ([the address](../people/users.md#the-address)) |
| What it holds | Its own: a manual description of a held claim is refused, naming the directory, at the console, through the administration API and on the page of the account |
| The act | `person.created`, whose author is the directory |

Whether the person is enabled is no claim the directory holds: an administrator disables a person of a directory as
any other ([a disabled user](../people/users.md#a-disabled-user)). A membership a directory gives is taken back by
that directory alone ([groups](../people/groups.md#a-member-is-added-here)).
