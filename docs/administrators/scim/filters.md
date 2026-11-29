---
title: Filters
status: draft
description: The filter language of RFC 7644 the SCIM package reads, and the bounds it holds a filter to. No endpoint reads a filter yet.
---

# Filters

!!! warning "No endpoint reads a filter yet"

    The package `beffroi/scim` reads and evaluates the filter language of RFC 7644 §3.4.2.2, but `GET /Users` and
    `GET /Groups` answer `501` ([the endpoints](endpoints.md)): a directory meets none of what follows. This page
    says what the package holds.

## The language

The whole of RFC 7644 §3.4.2.2: the attribute operators `eq`, `ne`, `co`, `sw`, `ew`, `pr`, `gt`, `ge`, `lt` and
`le`, the logical operators `and`, `or` and `not`, parentheses, and value paths such as
`emails[type eq "work" and value co "@example.com"]`, in the order of operations of its Figure 1. The operators are
read without case, `true`, `false` and `null` are the JSON literals in lower case, and one space stands where the
grammar writes one. An attribute name is read as a name of a body is ([the names](endpoints.md#the-body-of-a-write)),
and `password` is refused under every name, as are `members.display` and `manager.displayName`. A refused filter
answers `400` `invalidFilter`.

| A value of | Compares |
|---|---|
| A case exact string, a reference | By its octets |
| A case insensitive string | By the canonical caseless match of Unicode, so that `e` is no substring of `é` |
| `userName` | By the UsernameCaseMapped profile of PRECIS, as [a username](../people/users.md#the-username) compares; a value the profile refuses names nobody |
| An address | As [a mailbox](../people/users.md#the-address) |
| A dateTime | In time |
| A binary value | By the octets it encodes |

A comparison on an attribute that holds no value matches nothing, `ne` included.

## Its bounds

| Bound | Value | Past it |
|---|---|---|
| The length of a filter | 4 096 bytes, counted before it is parsed | `400` `invalidFilter` |
| Its nesting | 10 levels, one for each parenthesis and each bracket | `400` `invalidFilter` |
| Its attribute expressions | 100 | `400` `invalidFilter` |
| A string in it | The Stream-Safe Text Format of UAX #15 §13: no run of more than 30 non-starters, such as combining marks, once in NFKD | `400` `invalidFilter` |
| The resources a filter evaluated in memory opens, one at a time | 1 000 | `400` `tooMany` |
| The persons a filter matches when it compares anything beyond `id`, `externalId` or `userName` by `eq` or `pr` | 1 000 | `400` `tooMany` |
| The values it compares in memory | 100 000 | `400` `tooMany` |
| The bytes of the strings it folds in memory to compare them | 4 MiB | `400` `tooMany` |

**The bounds are counted on what the provider keeps in clear and on the identifiers**, never on a sealed value, so
an equality on an address or a membership narrows nothing they count. A filter on persons that compares an address
or a membership alone, `emails.value eq "…"`, is refused with `tooMany` once the directory holds more than 1 000
persons, which departs from RFC 7644 §3.12, Table 9, where `tooMany` names a filter whose results are more than the
server will process.
