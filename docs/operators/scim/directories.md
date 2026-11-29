---
title: The directory of the tenant
description: The directory that pushes the persons and the groups of the tenant by SCIM, declared by BEFFROI_DIRECTORIES with its name and its domains, and the rules its declaration is held to.
---

# The directory of the tenant

A directory is the source of the persons it creates: Entra ID, Okta or the directory of another product,
which pushes the persons and the groups of an organisation to the tenant by [SCIM](index.md). The tenant has
one at most, and the deployment declares it in its environment, under the name a person reads and with the
domains of the addresses it answers for.

!!! warning "Nothing a directory writes is served yet"

    The declaration is read and held to its rules, and no endpoint of SCIM writes a resource yet: no person
    and no group of the tenant has a directory for source until the writes of a directory are built.

## Declaring it

| Variable | In `.env` | What it decides |
|---|---|---|
| `BEFFROI_DIRECTORIES` | `{}` | The directory that pushes to the tenant, one at most, keyed by its name, with the domains it answers for. `{}`, none |

``` dotenv
BEFFROI_DIRECTORIES='{"Entra ID":{"domains":["acme.example"]}}'
```

The variable is a JSON document of the shape of [`directories`](../reference/configuration.md#directories) in
the configuration tree, as the other lists the environment carries are, and an empty one is no JSON document.

| Part | What it is |
|---|---|
| The name, the key | What the person reads on the pages of their account beside what the directory holds of them, and in their journal beside what it did. Plain text of 255 characters at most, never blank, kept exactly as written |
| `domains` | The e-mail domains the directory answers for, one at least. Each is a name of the DNS of two labels at least, of letters, digits and hyphens, read without case, a name outside ASCII written as its A-label. A domain is the whole part of an address after its `@`, and no name under it: `acme.example` does not answer for `eu.acme.example` |

The domains decide whether an address the directory gives a person is verified, and the name is what the
person and the journal read: [the directory](../../administrators/scim/directory.md) says what a person it
creates is held to.

## The name is the identity

**The name is never changed.** Each person a directory creates names it as their source, by that name. A
directory declared under another name is another directory, and the persons of the first are then held by a
name nothing declares.

## What its declaration is held to

Four declarations are refused: a second directory, a name that is blank or not plain text, a directory without
a domain, its `domains` missing or empty, and a domain that is no name of the DNS. Each refusal says the rule
it applies, as:

``` text
The tenant "default" declares 2 directories, and a tenant has one at most: the directory of another product replaces it, and its persons move to it with their "sub".
```

The declaration is held to its rules when the service that reads it is built. No service of the image reads it
yet, the writes of a directory not being built: a value that breaks one of them does not stop the image from
starting, and no request meets it.

[:beffroi-arrow-right: The configuration](../application/configuration.md#scim)
