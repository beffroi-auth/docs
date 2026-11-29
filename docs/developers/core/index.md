---
title: Identity core
description: 'What beffroi/core holds: tenants, users, credentials, groups, sessions and keys, who did each act, and the rules of a username, a password and an address, in pure PHP.'
---

# Identity core

`beffroi/core` is the identity model and nothing else. It knows no protocol, no HTTP, no container and no
ORM: no class in it has ever heard of OAuth, of a `Request` or of Doctrine. What it needs from the outside,
it asks for through a port.

That is what makes it testable without a kernel, and what makes the provider's identity model its own
rather than borrowed from the applications it signs people in to.

## What it holds

<div class="grid cards" markdown>

-   **[Tenants](../../operators/tenant/tenants.md)**

    ---

    The unit everything else belongs to. One issuer, one set of keys, one population of users.

-   **[Users](../../administrators/people/users.md)**

    ---

    A person, their username, their standard claims, the source that created them, the version every
    change of them raises, and the subject identifier clients know them by.

-   **[Credentials](../../administrators/people/credentials/index.md)**

    ---

    A password, a passkey, a TOTP secret, backup codes. Several per person, each one its own kind.

-   **[Authentication sessions](../../administrators/people/authentication-sessions.md)**

    ---

    What a person proved, when, and from where. What a grant reads to say `acr` and `auth_time`.

-   **[Groups](../../administrators/people/groups.md)**

    ---

    Membership, where each membership came from, declared here, asserted by an upstream provider or
    pushed by a directory, and the version every change of a group raises.

-   **[Linked identities](../../administrators/people/linked-identities.md)**

    ---

    The same person at an upstream provider, so federation does not duplicate them.

-   **[Keys](../../operators/tenant/keys.md)**

    ---

    The signing keys of the tenant, sealed by a key management service, rotated without an outage.

-   **[Personal data](../../operators/tenant/personal-data.md)**

    ---

    Sealed columns, blind indexes, and data keys that can be rewrapped while the provider runs.

</div>

## Who did it

Every act of the journal and every change of a claim names its author, of one of seven kinds: the person, an
administrator, a client, a directory, an upstream provider, an unauthenticated caller or the host. [The author of
an act](authors.md) says how each is named, written and read back.

## Where a person comes from

`UserSource` says what created a person: the tenant itself, for a local person, or a creator, a
`CreatorInterface` of one class per kind, `CreatedByAnUpstreamProvider` or `CreatedByADirectory`. A creator holds
the claims it writes, which a manual description does not change, and says whether it holds the verification of
what it holds: an upstream provider does, a directory does not. `StoredUserSource` reads a source back by the kinds
of creator the wiring holds (`CreatorKindInterface`, tagged `beffroi.creator_kind`).

A directory is [declared by the deployment](../../operators/scim/directories.md), `Directory`, with its name and the
domains it answers for, and `DirectoriesInterface` names the declared ones; a directory nothing declares does not
exist ([the directory](../../administrators/scim/directory.md)).
`DirectoryProvisioning::create()` creates a person who names a directory as source, the act naming it as author:
the address is verified only when its domain is one of the directory's, whole; the phone number is never verified;
the `sub` is drawn opaque, from nothing the directory sent; and a username or an address another person holds is
refused with `DirectoryProvisioningRefusedException`. No route calls it yet, SCIM writing no person.

An address a person of a directory or of an upstream provider holds is held by nobody else, and only two local
persons share one: `HeldAddresses` says who may hold an address, and a local creation or an administrator's
description of an address another person holds that way fails with `AddressAlreadyHeldException`. Whatever writes
an address waits for every other write of that address, in every spelling a lookup by address finds alike
(`ExclusiveAddressesInterface`).

## Usernames, passwords and addresses

| What | Rule | Where |
|---|---|---|
| A username | Prepared, enforced and compared by the UsernameCaseMapped profile of PRECIS (RFC 8265 §3.3), so that `Alice`, `ALICE` and `alice` are one person; kept as it was written. A username the profile refuses, an emoji, a symbol or a space among them, or one written right to left that breaks the Bidi Rule (RFC 5893 §2), throws `UsernameRefusedException` | `UsernameCaseMapped::enforce()`, and `comparisonForm()`, which compares a username written before the profile as written |
| A password | Prepared and enforced by the OpaqueString profile (RFC 8265 §4.2) before it is hashed and before it is verified, 4 096 bytes at most: a no-break space or an ideographic space becomes a space and a letter written with a combining accent the composed one, case and width kept; a control character, an ignorable, unassigned or private use code point throws `OpaqueStringRefusedException` | `OpaqueString::enforce()`, and `TypedPassword`, which also verifies, against a hash written before the profile, the bytes as they were typed |
| An address | A local part quoted whole compared as its unquoted spelling (RFC 5322 §3.2.4), and one quoted in part, such as `"alice".x`, no address (§3.4.1); the local part brought to Normalization Form C before it is lowercased (RFC 6532 §3.1), the domain folded by the IDNA of UTS #46 | `EmailAddress::foldedLocalPart()`, `EmailAddressFold`, the form the blind index of an address holds, and `EmailAddress::asWritten()`, which reads a stored address as it was written |

What a username and a password may hold derives from the version of Unicode the intl extension of the process reads
(RFC 8264 §13.4): a password set under a newer version can be refused by a process under an older one.

## Versions

A person and a group count a version, `User::$version` and `Group::$version`, at 1 when created and raised once by
each change, a call that changes nothing raising nothing; a group dates its last change, `Group::$updatedAt`. A
change of membership raises the group and the person: `MembershipWrites`, which `LocalMemberships` and
`UpstreamMemberships` write through, raises the side it writes in its unit of work and hands the other to
`VersionRaisesInterface`, which raises it once that unit is committed. They are the `meta.version` and the `ETag`
of SCIM (RFC 7644 §3.14) once SCIM serves its resources.

## A change of address or phone number

A change of the address or of the phone number of a person, its value or its verification taken away, is told to
every channel that reaches her, and to the one it replaced while she held it verified, whoever wrote it. The write
takes a `ChannelSnapshot` before it and hands it to `ChannelChangeNotice` once written, which tells a
`CredentialChange` of the act `channel.changed`, naming the claim, through `CredentialChangeNotifierInterface`, and,
carrying the `ReplacedChannel`, through `ReplacedChannelNotifierInterface`. `ChannelChangeWindowInterface` counts
the changes in windows, for the channels of the person and for each value replaced apart: the first change of a
window is told at once, the second at the end of the window, the others with it; a window that cannot be counted
tells at once. `SelfDescription`, `PersonDescription`, `UserProvisioner::setProfile()` and `JustInTimeProvisioning`
take `ChannelChangeNotice` in their constructor.

## How it is laid out

Four layers, and the dependencies only ever point inwards.

| Layer | What is in it | What it may depend on |
|---|---|---|
| `Domain` | The model and its rules. A rule of an entity lives on the entity | PHP, PSR interfaces, and the libraries the model is built from |
| `Port` | The interfaces the outside implements: repositories, clock, hashers, key management | `Domain` |
| `Application` | The use cases that orchestrate. One responsibility each, named after what they do: `SessionOpener`, `SessionTerminator`, `UserProvisioner` | `Domain` and `Port` |
| `Bridge` | The implementations: a password hasher, a TOTP library, an in-memory repository for tests | all of the above, and the library it bridges |

A static analysis of the dependency graph fails the build when a layer reaches where it is not allowed to,
so the rule is not a convention anybody can forget.

## Adding to it

A new kind of credential, a new password algorithm, a new source of randomness is a class that implements
the interface of its capability, tagged in the wiring. It is never a new case in a `match`, never a new
value in an enumeration of kinds, and never a class name read from a string. A kind names itself, and it
declares what it can do by the interfaces it implements: a credential that can be revoked implements
`RevocableCredentialInterface`, one identified at an upstream provider implements
`ExternallyIdentifiedCredentialInterface`.

The kinds of author and of creator follow the same rule: a kind is a class, tagged, read back by its own name.

[:beffroi-arrow-right: The ports of the core](ports.md)
