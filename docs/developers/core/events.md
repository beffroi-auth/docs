---
title: The events of the core
description: What the core announces, what every event carries, its author among them, what each one of the core carries beyond that, and how they leave the process.
---

# The events of the core

The core dispatches PSR-14 events and nothing else: it knows no bus and no broker. An event is built where it is
raised, its constructor takes exactly what it carries, and it carries a domain object only when that object
survives the queue it may be written to, the facts by identifier otherwise. The protocol and the SAML package
raise events of the same shape, and [the reference](../reference/events.md) lists every one of the three
packages with what listens to it.

## What every event carries

Every event implements `DomainEventInterface`, and so carries five things:

| Member | What it is |
|---|---|
| `name()` | The name of the act, which the journal writes down: a label the event gives itself, such as `user.authenticated`, and never a class name |
| `occurredAt` | When it happened |
| `tenant` | The tenant it happened in |
| `context` | The provenance of the request it came from: when the request was received, the address and the user agent. A command of the console names itself, the user of the shell and the host in place of a user agent, `beffroi-console/<command> (<user>@<host>)`, and a timed step names the schedule and the host, `beffroi-scheduler/beffroi (<host>)`, both with no address |
| `author()` | Who did it, an `AuthorInterface` of one of [seven kinds](authors.md): `DomainEventInterface` extends `NamesItsAuthorInterface`, so no event names nobody |

Four interfaces say more of an event that means more:

| Interface | What it adds | Read by |
|---|---|---|
| `ConcernsAPersonInterface` | `subject()`, the person the act concerns, by the subject their account carries and never by the `sub` a client was given, a pairwise one included. Null where the act named nobody: a login refused on an identifier no account answers happened to no one this provider knows | The journal, which files the act under that person |
| `MayConcernAClientInterface` | `clientId`, the client the act concerns by the identifier it was registered under, or none. A refusal names the client a request named only when the tenant holds it | The journal, which writes it beside the act |
| `SessionProvenanceInterface` | `sessionId()`, the session whose row holds the very provenance the event carries | The enrichment that finds the place of that provenance and writes it on the row of the session |
| `SaysWhyItWasRefusedInterface` | `refusalReason()` and `refusedMethod()`, the reason of a refusal and the method it refused, both words this provider gives them and never a value the request carried | The journal, which writes both beside the act |

**An event that names a domain object carries it whole**, as its row holds it: a credential with its hash or its
envelope and the person it belongs to, a session with its two provenances, a key with its sealed private half. That
is why the body of every message is sealed on its way out. What reaches the journal of the acts is the act, its
date, its provenance, sealed, the subject, the client, the author, and for a refusal its reason and its method, and
nothing else of what the event carries. An event that names facts carries the facts and no more:
`person.provisioned` carries the subject and the name of the provider, never what the provider said, and an archive
is named by its identifier and never carried.

A body a release before queued, which named an administrator or nobody where an author now stands, is read back
with the administrator it named. One that named nobody is read back as the host's when its provenance holds no
address, the console and the schedule giving none, and as the author a request gives that act otherwise.

## The events

In the column of the author, **the caller's** means the use case that raises the event takes its author as an
argument, and [its caller names it](authors.md#the-use-cases-that-take-one).

### Signing in

| Act | Class | Raised when | Author | Carries beyond the five |
|---|---|---|---|---|
| `user.authenticated` | `UserAuthenticated` | A session is opened, whatever proved it | The person | The session, whose opening gives the event its date and its provenance |
| `authentication.failed` | `AuthenticationFailed` | A login is refused, whatever was tried | An unauthenticated caller | The method the attempt claimed, null when a passkey ceremony failed before naming one; the reason; the identifier as typed, null when nothing was typed; the user, null when no account answers |
| `session.ended` | `AuthenticationSessionEnded` | A session ends, whatever ended it | The caller's | The session, and how it ended (`endedBy`): `user`, `administrator`, `relying_party` or `security` |
| `password.used` | `PasswordUsed` | A password is accepted, whether or not a code follows | The person | The credential |
| `passkey.used` | `PasskeyUsed` | A passkey assertion is verified | The person | The credential, and whether its sign count did not grow |
| `totp.used` | `TotpUsed` | A code of the authenticator application is accepted | The person | The credential |
| `backup_code.used` | `BackupCodeUsed` | A backup code is spent | The person | The credential |
| `person.provisioned` | `PersonProvisioned` | An upstream provider creates a person, at their first sign-in through it | The upstream provider | The subject of the person and the name of the provider |

The reason of a refused login is one of `unknown_user`, `no_such_credential`, `invalid_credential`,
`disabled_user`, `revoked_credential`, `replayed_code`, `too_many_attempts`, `expired_login`, `below_the_floor`,
`federated_domain`, `disallowed_character`, `upstream_response_refused` and `upstream_person_refused`.
`disallowed_character` is what was typed for a known person that the OpaqueString profile refuses (RFC 8265
§4.2), so it is no password, whatever the person set before the profile applied. The reason is written for the
audit, and the person is told no more than the page needs: the login page says the same thing whatever the reason,
and the page of a code says apart when too many codes have been tried.

### Credentials

| Act | Class | Raised when | Author | Carries beyond the five |
|---|---|---|---|---|
| `credential.enrolled` | `CredentialEnrolled` | A passkey or a TOTP is enrolled, or a first password is posed with a ticket | The person | The credential |
| `credential.renamed` | `CredentialRenamed` | A person renames a passkey | The person | The credential, and the name it had |
| `credential.revoked` | `CredentialRevoked` | A credential is revoked | The caller's | The credential |
| `credential.forgotten` | `CredentialForgotten` | The floor of the tenant forgets a credential, row and secret | The host | The credential, the only trace left of it |
| `password.changed` | `PasswordChanged` | A person replaces their own password, on their account or with a ticket | The person | The credential |
| `password.rehashed` | `PasswordRehashed` | A password is stored again under the current algorithm and parameters | The host | The credential |
| `backup_codes.renewed` | `BackupCodesRenewed` | A person draws another set of backup codes | The person | The credential, and never a code |
| `credential_change.not_told` | `CredentialChangeNotTold` | A channel gives up on the notice of a change to the ways a person signs in or to the address or the phone number that reach her, every attempt of its schedule spent; the person is told of it once, at the sign-in that follows | The host | The subject, the name of the act the notice told, the channel, and why its last attempt failed |
| `enrolment_ticket.issued` | `EnrolmentTicketIssued` | An enrolment ticket is issued, at the console or through the administration API | The caller's | The ticket, which holds a hash of its value |
| `password_ticket.issued` | `PasswordTicketIssued` | A password ticket is issued | The caller's | The same |
| `totp_ticket.issued` | `TotpTicketIssued` | A ticket for an authenticator application is issued | The caller's | The same |

### The person and their record

| Act | Class | Raised when | Author | Carries beyond the five |
|---|---|---|---|---|
| `person.created` | `PersonCreated` | A person is created, at the console, through the administration API, or by a directory | The caller's | The subject of the person; never what they were created with |
| `person.described` | `PersonDescribed` | An administrator changes the username or the claims of a person through the administration API, or `beffroi:user:rename` renames them | The caller's: the administrator, or the host | The subject, and the names of what changed, never a value |
| `person.disabled` | `PersonDisabled` | A person is disabled, at the console or through the administration API | The caller's | The subject |
| `person.enabled` | `PersonEnabled` | A person is enabled again | The caller's | The subject |
| `person.described_themselves` | `PersonDescribedThemselves` | A person says something of themselves on their account | The person | The user, the name of the claim, and whether they took it back |
| `address.confirmation_sent` | `AddressConfirmationSent` | A confirmation is sent to an address a person gave, by mail or by text, to establish that it is theirs | The person | The user and the name of the claim; never the address nor the code |
| `address.confirmation_withheld` | `AddressConfirmationWithheld` | A confirmation a person asked for is not sent, the budget of the person or of the address spent | The person | The user and the name of the claim; never the address |
| `address.established` | `AddressEstablished` | A person gives back the confirmation sent to an address of theirs | The person | The user and the name of the claim; never the address |
| `notification_channels.chosen` | `NotificationChannelsChosen` | A person chooses the channels that tell them, and the choice changes something | The person | The subject, and the names of what changed; never the channels |
| `archive.asked` | `PersonAskedForTheirArchive` | A person asks for their archive | The person | The identifier of the archive and the subject of the person |
| `archive.taken` | `PersonTookTheirArchive` | A person downloads their archive | The person | The same |
| `archive.dropped` | `PersonDroppedTheirArchive` | A person has their archive dropped | The person | The same |

A change of the address or of the phone number of a person raises no event of its own: it is a `CredentialChange`
of the act `channel.changed`, handed to [the ports that tell it](index.md#a-change-of-address-or-phone-number).

### Groups

| Act | Class | Raised when | Author | Carries beyond the five |
|---|---|---|---|---|
| `group.created` | `GroupCreated` | A group is created, at the console or through the administration API | The caller's | The name of the group. It concerns no person, a group holding nobody when it is created |
| `group_membership.added` | `GroupMembershipAdded` | A person is made a member of a group: by the tenant, at the console or through the administration API, or at a sign-in through an upstream provider that asserts it, once the sign-in is written | The caller's, the upstream provider at a sign-in | The subject, the identifier of the group, and its name when it happened, a rename leaving its identifier |
| `group_membership.removed` | `GroupMembershipRemoved` | A person is taken out of a group the same ways, a sign-in taking away a membership the provider no longer asserts | The same | The same |

### The tenant

| Act | Class | Raised when | Author | Carries beyond the five |
|---|---|---|---|---|
| `tenant.contact_changed` | `TenantContactChanged` | An administrator sets or takes back, through the administration API, [the contact the tenant gives its people](../../operators/tenant/tenants.md#the-contact-it-gives-its-people) | The administrator | Nothing more. It concerns no person |
| `tenant.mail_signing_key_set` | `MailSigningKeySet` | An administrator sets, through the administration API, the key of a format the tenant signs its mail with, the key it replaces signing nothing from then on | The administrator | The format, `smime` or `pgp`, and the fingerprint of the key. It concerns no person |
| `tenant.mail_signing_key_removed` | `MailSigningKeyRemoved` | An administrator removes one of those keys the same way | The administrator | The same |
| `tenant.chain_signed_anew` | `ChainSignedAnew` | A chain of the tenant, the journal, the history of the claims or what clients were given, is linked and signed again as the database holds it, with `beffroi:chain:sign-anew`, once a person has read what its check found | The host | The name of the chain, and the first and the last positions linked again. It concerns no person |

### Keys and data keys

| Act | Class | Raised when | Author | Carries beyond the five |
|---|---|---|---|---|
| `tenant.key_staged` | `TenantKeyStaged` | A key is drawn and staged, used for nothing yet, and published in the JWK Set when its algorithm is one the set carries | The host | The key |
| `tenant.key_rotated` | `TenantKeyRotated` | A key takes over | The host | The key activated, and the key it replaced, null for the first of its algorithm |
| `tenant.key_retired` | `TenantKeyRetired` | A key leaves the service | The host | The key, and why: `due`, `forced` or `compromised` |
| `tenant.data_keys_rewrapped` | `TenantDataKeysRewrapped` | The data keys of the tenant are wrapped by another client | The host | How many keys over how many scopes, the client they came from when one was named, the client and the master key that wrap them from then on |
| `tenant.data_keys_destroyed` | `TenantDataKeysDestroyed` | The data keys of the tenant are erased | The host | How many keys over how many scopes |

### The deployment

| Act | Class | Raised when | Author | Carries beyond the five |
|---|---|---|---|---|
| `kms.unavailable` | `KmsUnavailable` | The key management service of the tenant does not answer, or refuses, on the path of a request | The host | What the service said, and never a secret, a key or an envelope |
| `load.budget_spent` | `LoadBudgetSpent` | A request is refused because a budget that bounds a load is spent | The client the budget was counted on, or an unauthenticated caller for the budget of an origin | The budget, `origin` or `client`, which the journal writes as the reason of the refusal; the name of the route the router matched, which it writes as the method refused, none for a request routed nowhere or a name of more than 64 characters; and the client, null for the budget of an origin |

The page of the account that reads the journal of a person shows every act of this list that concerns a person,
`password.rehashed` excepted, which is this provider storing a hash again and nothing the person did. Beside
them it shows `consent.granted`, `consent.revoked` and `session_tokens.revoked`, and the reads an administrator
made of the person through the administration API, unless that administrator is the person. Each act says who did
it: an administrator and the host by their role alone, a directory and an upstream provider by their name, the
others by where the act came from.

## How they leave

In the application, the dispatcher the core is handed is `EventBusDispatcher`, which replays every event on
the `event.bus` of Messenger; an event raised by the handler of a message leaves once that handler has
committed its work. Every event is routed by the interface they all implement to the transport
`async_priority_low`, a queue of the database, and its body is sealed to the message key of the tenant on its
way out. Nothing listens in the process that raised it: a worker that consumes the transport is where every
listener runs, and an event nothing listens to is announced all the same.

What listens is a message handler of `event.bus`. The handlers of the application are classes marked
`#[AsMessageHandler(bus: 'event.bus')]` whose `__invoke()` is typed on an event, or on an interface every event of
a kind implements, which is how the one that writes the journal hears every event of the three packages.
[Messenger](../../operators/application/messenger.md) describes the buses and the transports.
