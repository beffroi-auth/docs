---
title: The author of an act
description: The seven kinds of author an act and a change of a claim name, how an author is written and read back, and the use cases that take one.
---

# The author of an act

Every act of the journal and every change of a claim names its author, an `AuthorInterface` of
`Beffroi\Core\Domain\Author`. An author is of one of seven kinds, and names itself among those of its kind by what
the deployment or the identity model already knows of it, never by a value a request carried.

| Kind | Class | Who it is | Named by |
|---|---|---|---|
| `person` | `ThePerson` | The person the act concerns, acting themselves | Nothing more |
| `administrator` | `AnAdministrator` | An administrator of the tenant, acting through the administration API | The subject of their account, which says nothing about them |
| `client` | `AClient` | A client acting of itself: it revokes a token (RFC 7009) or deletes its own registration (RFC 7592) | The identifier it was registered under, plain text of 1 to 255 characters |
| `directory` | `ADirectory` | A directory the deployment declares | The name it is declared under, plain text, never blank, 255 characters at most |
| `upstream` | `AnUpstreamProvider` | An identity provider the tenant federates with, SAML or OpenID Connect | The name it is declared under, plain text, never blank, 1 024 characters at most, the longest entity ID (SAML Metadata §2.2.1) |
| `unauthenticated` | `AnUnauthenticatedCaller` | Whoever sent a request nobody had authenticated when it was refused | Nothing: the provenance of the request says the rest |
| `host` | `TheHost` | The provider acting of itself, by its schedule or a purge, or at the order of its operator at the console | Nothing: the provenance of a command names the user of the shell |

A name an author cannot hold is refused where it is built, with an `InvalidArgumentException`. So that no act is
ever left without its author, what an act names its author by is held to the same rule where it is declared: a
client registration, declared or registered, refuses a `client_id` `AClient::holds()` refuses, and an
`UpstreamProvider` refuses a name its author, `UpstreamProvider::$author`, cannot hold.

## How an author is written

`kind()` returns the name the kind gives itself, and `toDocument()` writes the author as a document whose first
member, `kind`, is that name, followed by what names the author: `{"kind": "administrator", "subject": "…"}`,
`{"kind": "client", "client_id": "…"}`, `{"kind": "directory", "name": "Entra ID"}`, `{"kind": "upstream", "name":
"…"}`, and the kind alone for the three others.

Each kind is read back by a class of `AuthorKindInterface`, tagged `beffroi.author_kind` in the application, one
per kind. `Authors` is fed the tagged list: it reads back the document of any wired kind (`AuthorReaderInterface`)
and lists the wired kinds in their order (`KindsOfAuthorInterface`). A document naming no wired kind is refused.
An eighth kind is a class of each interface, tagged, and nothing read elsewhere.

Two interfaces say how the person an act concerns is told of its author. An author of `ToldByItsRoleInterface`,
an administrator or the host, is told by their role alone, neither who they are nor where they acted from. An
author of `ToldByItsNameInterface`, a directory or an upstream provider, is told by the name the deployment
declares it under (`name()`). The others are told by where the act came from. [The
journal](../../administrators/people/journal.md#who-did-it) says how an administrator and the person read them.

## Where an author is read

| What | Where it holds the author |
|---|---|
| An event | `author()`, which every event has, [`DomainEventInterface`](events.md#what-every-event-carries) extending `NamesItsAuthorInterface` |
| An act of the journal | `JournalEntry::$author`, null only for an act written before acts named their author |
| A change of a claim | `ClaimChange::$author`, always one: the application reads a change written before changes named their author as the person's, nobody else having made a change without being named |
| A question to the journal or to the history | `JournalQuestion::$by` and `ClaimChangeQuestion::$by`, the name of a kind, which narrows the acts and the changes to those of that kind of author |
| The acts that name no author | `HoldsActsNamingNoAuthorInterface::holdsActsNamingNoAuthor()`, whether the journal of a person holds any among those a question asks |

## The use cases that take one

A use case that does an act on behalf of whoever calls it takes that author as an argument, and its caller names
it: `PersonCreation::create()`, `PersonDescription::describe()`, `PersonDisabling::disable()`,
`PersonEnabling::enable()`, `CredentialRevocation::revoke()`, `SessionTerminator::end()` and
`OtherSessionsTermination::endEvery()` in the core, `ConsentRevocation::revoke()` and
`RegisteredClientRemoval::remove()` in `beffroi/oidc`.

`SessionTerminator::end()` and `OtherSessionsTermination::endEvery()` also take a `SessionEnd`, how the session
ended, which its author agrees with: `user`, the person at the provider; `relying_party`, the person through a
client; `administrator`, an act of administration, by an administrator, by the console of the host or by any
disabling, whoever its author; `security`, the host by a rule of its own, another person signing in from the
browser that held the session. Reaching its expiry ends no session, so no case names it.
