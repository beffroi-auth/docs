---
title: The SCIM package
description: beffroi/scim, the SCIM 2.0 module of the provider, what it holds today, how it reads a request and a filter, the bounds it holds them to, and its ports.
---

# The SCIM package

`beffroi/scim` is the SCIM 2.0 module of the provider: the service provider of RFC 7643 and RFC 7644 for the
directory a deployment declares, which pushes the persons and the groups of a tenant to the identity core. It sits
beside `beffroi/oidc` and `beffroi/saml`, at their level, and is pure PHP like them.

| Package | Namespace | Requires | Repository |
|---|---|---|---|
| `beffroi/scim` | `Beffroi\Scim` | PHP 8.4 or later, `ext-intl` for the normalization of Unicode, `ext-mbstring` for its full case folding, and `beffroi/core` of the same version | [beffroi-auth/scim](https://github.com/beffroi-auth/scim), read only |

No release carries it yet, so it is not on Packagist: it lives on the branch `0.2.x` of the monorepo and of its
mirror.

!!! warning "Half built"

    The package reads the body of a request and its names, writes the error document of RFC 7644 §3.12, and
    holds the whole filter language of RFC 7644 §3.4.2.2 with its bounds, answered through two ports. It holds
    no token of a directory, no resource, no read, no write, no pagination and no discovery document yet. Every
    route of `/scim/v2` therefore answers an error, `501` for an operation:
    [the endpoints of SCIM](../../administrators/scim/endpoints.md) say which, and [SCIM](../../administrators/scim/index.md)
    what a tenant can do with it today.

## Where it sits

``` mermaid
graph RL
  app["beffroi/beffroi<br/><small>the application</small>"] --> scim["beffroi/scim"]
  app --> oidc["beffroi/oidc"]
  app --> saml["beffroi/saml"]
  scim --> core["beffroi/core"]
  oidc --> core
  saml --> core
```

It depends on the core, its use cases included, and never on `beffroi/oidc` nor on `beffroi/saml`, nor they on
it. Its four layers are those of the other packages of the provider, `Domain` (with `Exception`), `Port`,
`Application` and `Bridge`. They see the layers of the core, the PSR interfaces, `psr/clock` and the `Uid`
component of Symfony, and nothing else: nothing of HTTP, of Doctrine or of another module. No layer of the core or
of another module sees them. Deptrac fails the build otherwise.

It knows no HTTP object. The application reads the request and hands the module its `Content-Type`, its
`Content-Encoding` and the stream of its body; the module gives back a `ScimAnswer`, a status, a JSON document
and its headers, which the application writes. Every answer is `application/scim+json` (RFC 7644 §8.1) with
`Cache-Control: no-store` (RFC 9111 §5.2.2.5), and no header handed to an answer replaces either.

The law of the package is [`spec/scim.md`](https://github.com/beffroi-auth/beffroi/blob/0.2.x/src/scim/spec/scim.md):
its invariants, the mapping of every attribute of `User`, `EnterpriseUser` and `Group` onto the identity model,
the processing rules of every operation with their section of RFC 7643 or RFC 7644, and its limits. The code
conforms to it, and the parts it describes beyond what is listed here are not built.

## Reading a body

`RequestBody::read()` reads a body in this order, and the first rule refused answers its error, the body left
unread past it.

| Step | Class | What it holds | Refused with |
|---|---|---|---|
| The type | `MediaType` | `application/scim+json` or `application/json`, read without case (RFC 9110 §8.3.1); `charset` the one parameter, once, its value `utf-8` quoted or not (RFC 9110 §5.6.6, §8.3.2); a body without a type is read as `application/scim+json` (RFC 7644 §3.8) | `415` |
| The coding | `ContentCoding` | No `Content-Encoding`, an empty one or `identity`, read without case: a body is never inflated (RFC 9110 §8.4) | `415`, with `Accept-Encoding: identity` (RFC 9110 §12.5.3) |
| The bytes | `BodyLength` | 524 288 bytes at most, read from the stream one byte past the bound at most | `413` (RFC 9110 §15.5.14) |
| The structure | `JsonStructure` | One pass over the bytes, strict to RFC 8259, before `json_decode()` builds anything: 8 levels of nesting, 16 384 values, 1 000 elements in an array, 100 names in an object | `413` past a bound |
| | | A name an object holds twice once its escapes are decoded (RFC 7493 §2.3), so that `{"op":"add","op":"remove"}` holds `op` twice | `400 invalidSyntax` |
| The document | `JsonDocument` | `json_decode()` at a depth of 9, its objects kept as objects; bytes that are not JSON in UTF-8, or a top level that is not an object | `400 invalidSyntax` |
| The names | `BodyNames`, `Schemas` | Each name an `ATTRNAME` of RFC 7643 §2.1 or `$ref`, in US-ASCII and folded by ASCII alone, with an optional sub-attribute and an optional URN prefix (RFC 7644 §3.10). The prefix resolves against the URNs of the `User`, `EnterpriseUser` and `Group` schemas, the longest first. The names of an object resolve under the base schema of the endpoint, those of the container of the extension under the extension | `400 invalidSyntax` for a name outside that grammar, `paſſword` or a KELVIN SIGN among them, and for what begins with `urn:` and is no URN of RFC 8141 §2; `400 invalidValue` for a URN of a schema the provider does not serve |
| | | Two names of one object that resolve to one attribute, to an attribute and one of its sub-attributes, or to a schema and one of its attributes, such as `userName` beside its URN form | `400 invalidSyntax` |

A refusal is a `ScimRefusedException`, which carries the `ScimError` it answers and the headers that go with it.
The `detail` of an error is the rule refused, written by the module, and never a value the request carried.

## The filter

The filter language is the whole of RFC 7644 §3.4.2.2: the attribute operators of Table 3, the logical operators of
Table 4, grouping and value paths, under the grammar of Figure 1 and in its order of operations. `ResourceFilter`
answers a filter for one directory and one resource type, `User` or `Group`, and gives back the identifiers it
matches, in the order the resources were created, a page at a time (`FilteredResourcesInterface`).

**How it is read.** `FilterBounds` counts the filter before it is parsed. `FilterParser` reads it by recursive
descent, the operators and the logical words without case, `true`, `false` and `null` in lower case, a string and
a number as RFC 8259 writes them, and one space wherever Figure 1 writes `SP`. A name is resolved as the names of a
body are, a name without a URN being an attribute of the base schema, then of the extension. A complex
multi-valued attribute named alone stands for its `value`; a singular complex attribute, `manager eq "…"`, and a
value path followed by a sub-attribute, the form of a `PATCH` path, are refused. So is `password` under every name it
resolves from, and the attributes the provider keeps no value of, `members.display` and `manager.displayName`.
Each refusal answers `400 invalidFilter`.

**How a value compares**, by the type of its attribute:

| Type | Compared by |
|---|---|
| A case exact string, a reference | Its octets (RFC 7643 §2.3.7) |
| A case insensitive string | The canonical caseless match of The Unicode Standard §3.13 (D145), `NFD(toCasefold(NFD(x)))` with the full case folding of `mbstring`; `co`, `sw` and `ew` find no occurrence that a combining mark follows, so that `e` is no substring of `é` |
| `userName` | Its form under the UsernameCaseMapped profile of PRECIS (RFC 8265 §3.3), the one the core compares usernames by; a value the profile refuses names nobody |
| `emails.value` | Equal by the fold of an address of the core, `EmailAddressFold`; its other operators compare its caseless form |
| A dateTime | In time, an `xsd:dateTime` with an offset to UTC and a year of four digits (RFC 7643 §2.3.5) |
| A binary value | The octets its base64 encodes, the trailing padding optional (RFC 7643 §2.3.6) |

`eq null` matches an attribute with no value and `ne null` one with a value; any other comparison on an attribute
with no value matches nothing, `ne` included, and so does one on a value its attribute cannot hold. A string of a
filter in which more than 30 non-starters follow one another once in NFKD, outside the Stream-Safe Text Format of
UAX #15 §13, is refused with `400 invalidFilter`.

**How it is answered.** A filter whose every comparison the database answers, under any `and`, `or` and `not`, is
answered by the index whole. The comparisons the database answers are the equalities on an identifier or an
attribute an index keeps, and the comparisons on the columns kept in clear, `meta.created`, `meta.lastModified` and,
for a person, `active`; `spec/scim.md` section 6.8 lists them. Any other filter is evaluated in memory, one candidate
at a time: the candidates are counted first, then opened, compared and dropped one after the other, every
comparison of the filter made on every candidate and every value whatever the others answer. A bound is counted on
what the database keeps in clear and on the identifiers, never on a personal value, and an equality on an address
or a membership neither counts nor narrows the candidates opened.

On `/Users`, a filter that compares anything but `id`, `externalId` or `userName` by `eq` or `pr` makes each person
it matches an act of that person, whatever page is read (`FilteredResourcesInterface::acts()`); a refusal past a
bound names, in `ScimRefusedException::$acts`, each person it opened before it.

## The bounds of a filter

Past each bound, the filter answers `400`, with `invalidFilter` for the first three and `tooMany` for the others
(RFC 7644 §3.4.2.1, §3.12).

| Bound | Value |
|---|---|
| The length of a filter | 4 096 bytes, counted before it is parsed |
| Its nesting | 10 levels, one for each parenthesis and each bracket |
| Its terms | 100 attribute expressions |
| The candidates evaluated in memory | 1 000 resources of the directory |
| The persons a filter on `/Users` may match when it compares anything beyond an identifier | 1 000, counted before the first act |
| The values compared in memory | 100 000: the candidates times the values each comparison reads, and the memberships, counted by the database before a candidate is opened |
| The bytes folded in memory | 4 194 304, the case insensitive strings, the addresses and the usernames, counted on each candidate before one of its values is folded |

An equality on an address or on a membership alone, `emails.value eq "…"`, therefore answers `400 tooMany` on a
directory of more than 1 000 persons, and beside an identifier on any: the bound is counted on the persons, since
counting it on the address would read the address. This departs from RFC 7644 §3.12, Table 9.

## The ports

| Port | Methods | What it answers |
|---|---|---|
| `ResourceIndexInterface` | `count`, `countValues`, `page` | What the database answers of a filter, on the resources of the directory that asks and never a deleted one: how many resources meet a condition, how many memberships they hold, and a page of their identifiers in the order of their creation. An index compares `ComparableInterface::equalityForm()`, the form the memory compares, so that a filter has one answer whichever serves it; an attribute the adapter does not answer is a defect, thrown as a `LogicException` |
| `ResourceCandidatesInterface` | `open` | The resources a filter evaluates in memory, opened one at a time with the attributes the filter reads, the password never among them |
| `UsernameFormInterface` | `enforced` | The form two usernames are compared by, null for one the profile refuses; `PrecisUsernames` implements it on the profile of the core |

The bridge holds `InMemoryResources`, which answers both resource ports, for tests and for an integration of one's
own. The application wires neither port yet, since no route reads a resource.
