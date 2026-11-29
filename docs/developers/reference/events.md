---
title: Events
description: Every event the core, the protocol and the SAML package dispatch, its author, what each one carries, what listens to it, and how it leaves the process.
---

# Events

The core, `beffroi/oidc` and `beffroi/saml` dispatch PSR-14 events, and the application replays them on
Messenger. Every event names its act, the date it happened, its tenant, the provenance of the request it
came from and its author, as [the events of the core](../core/events.md#what-every-event-carries) describe; the
tables below say who each one names as its author, what it carries beyond those five, and who it concerns:

- **a person**, when it implements `ConcernsAPersonInterface` and names the subject of their account, never the
  `sub` a client was given;
- **a client**, when it implements `MayConcernAClientInterface` of the core, or `ConcernsAClientInterface` of
  the protocol, which extends it and always names one, and names the client by the identifier it was
  registered under, never the client itself. A refusal names the client the request named only when the
  tenant holds it.

The author is one of [seven kinds](../core/authors.md): the person, an administrator, a client, a directory, an
upstream provider, an unauthenticated caller or the host. Where the tables say **the caller's**, the use case that
raises the event takes its author as an argument, and its caller names it. An event that implements
`SaysWhyItWasRefusedInterface` names the reason of a refusal and the method it refused.

## Every event leaves the process

An event is routed to the transport `async_priority_low`, a queue of the database, every one of them by the
interface they all implement, so an event added to a package leaves the process without a line of
configuration. Its body is a JWE to the message key of the tenant. What stays readable on the transport is the
class of the event and four stamps, each read before a body opens or when it never does: the tenant, the count of
its retries, the bus and the transport a failure came from. Every other stamp is sealed with the body, in the
header `X-Message-Sealed-Stamps`, and a seal copied from another message does not open with it. Nothing listens
in the process that raised it, and an event nothing listens to is announced all the same.

## What listens

**Every event is written to the journal.** `WriteTheActDownHandler` hears every event of the three packages
and writes one row: the act, the date, the provenance, sealed, the author, the subject when the event concerns a
person, the client when it concerns a client, and the reason and the method of a refusal, and nothing else. Each row takes the next position of the chain of the journal of its tenant, linked
to the one before it. A row is kept
`BEFFROI_JOURNAL_RETENTION` days, 180 in the image, and `beffroi:user:journal` and the administration API read
it back for a person.

The other listeners of the application each hear one event, or an interface a few of them implement:

| Listener | Hears | What it does |
|---|---|---|
| `BackChannelLogoutHandler` | `session.ended` | Mints a logout token for each client of the session that registered a back-channel logout URI (Back-Channel Logout 1.0 §2.6), each one raising `logout_token.issued`, and hands a client whose key cannot be obtained to the notifications lane, which issues its token later |
| `QueueTheRevocationOfTheSessionTokensHandler` | `session.ended` | Sends the command `RevokeTheTokensOfTheSession` to `async_priority_medium`. Its handler revokes the refresh tokens of the session and removes its opaque access tokens, dated by the end of the session, in one transaction, and raises `session_tokens.revoked` once for each client that lost one, naming the author of the end |
| `RevokeWhatOutlivedTheSessionHandler` | `refresh_token.outlived_its_session` | Revokes, dated by the end of the session, the refresh tokens of the session still unrevoked, what a refresh in flight had saved among them, and announces nothing |
| `EnrichTheProvenanceHandler` | `user.authenticated`, through `SessionProvenanceInterface` | Finds the place of the two provenances of the session and writes it on its row |
| `BuildThePersonalArchiveHandler` | `archive.asked` | Builds the archive the person asked for |
| `RecordClientUseHandler` | `authorization_code.issued` and `tokens.issued`, through `ClientInUseInterface` | Dates the last use of the client, which the removal of the clients nobody uses reads |
| `WriteWhatTheClientWasGivenHandler` | `tokens.issued` | Writes, beside the act, what the client was given of the person, kept as long as the act |
| `QueueLogoutTokenHandler` | `logout_token.issued` | Hands the token to the notifications lane, `async_notifications`, which posts it to the client |
| `QueueClientNotificationHandler` | `backchannel_request.answered` | Hands the call to the notification endpoint of the client to the same lane |
| `RecordTheServiceProviderOfTheSessionHandler` | `saml.service_provider.signed_in` | Records the part of the service provider in the session, for the logout the identity provider starts |

A logout token its client refuses is given up at once. One that cannot be delivered is tried again on the schedule
of `beffroi.back_channel_logout`, and goes to the failure transport once that schedule runs out, and so does the
message that issues one for a client whose key cannot be obtained, tried again on the same schedule. Either way,
`logout_token.given_up` is raised. A notice of a change to the ways a person signs in that no attempt delivered,
on the schedule of the `BEFFROI_NOTICE_*` variables, raises `credential_change.not_told` the same way.

## The events of the core

| Act | Class | Raised when | Author | Carries beyond the five | Concerns |
|---|---|---|---|---|---|
| `user.authenticated` | `UserAuthenticated` | A session is opened | The person | The session | A person |
| `authentication.failed` | `AuthenticationFailed` | A login is refused | An unauthenticated caller | The method claimed, the reason, the identifier as typed, the user when one answers | A person, or nobody |
| `session.ended` | `AuthenticationSessionEnded` | A session ends | The caller's | The session, and how it ended | A person |
| `password.used` | `PasswordUsed` | A password is accepted | The person | The credential | A person |
| `passkey.used` | `PasskeyUsed` | A passkey assertion is verified | The person | The credential, and whether its sign count did not grow | A person |
| `totp.used` | `TotpUsed` | A code of the authenticator application is accepted | The person | The credential | A person |
| `backup_code.used` | `BackupCodeUsed` | A backup code is spent | The person | The credential | A person |
| `person.provisioned` | `PersonProvisioned` | An upstream provider creates a person | The upstream provider | The subject and the name of the provider | A person |
| `person.created` | `PersonCreated` | A person is created, at the console, through the administration API or by a directory | The caller's | The subject | A person |
| `person.described` | `PersonDescribed` | An administrator changes the username or the claims of a person, or the console renames them | The caller's | The subject, the names of what changed, never a value | A person |
| `person.disabled` | `PersonDisabled` | A person is disabled | The caller's | The subject | A person |
| `person.enabled` | `PersonEnabled` | A person is enabled again | The caller's | The subject | A person |
| `credential.enrolled` | `CredentialEnrolled` | A passkey or a TOTP is enrolled, or a password ticket gives a password to a person who held none | The person | The credential | A person |
| `credential.renamed` | `CredentialRenamed` | A passkey is renamed | The person | The credential, and the name it had | A person |
| `credential.revoked` | `CredentialRevoked` | A credential is revoked | The caller's | The credential | A person |
| `credential.forgotten` | `CredentialForgotten` | The floor of the tenant forgets a credential | The host | The credential | A person |
| `password.changed` | `PasswordChanged` | A person replaces their own password | The person | The credential | A person |
| `password.rehashed` | `PasswordRehashed` | A password is stored again under the algorithm and the parameters of the hasher | The host | The credential | A person |
| `backup_codes.renewed` | `BackupCodesRenewed` | A person draws another set of backup codes | The person | The credential | A person |
| `credential_change.not_told` | `CredentialChangeNotTold` | A channel gives up on the notice of a change to the ways a person signs in, or to the address or the phone number that reach her, every attempt of its schedule spent | The host | The act of the change, the channel, the reason of its last failure | A person |
| `enrolment_ticket.issued` | `EnrolmentTicketIssued` | An enrolment ticket is issued | The caller's | The ticket | A person |
| `password_ticket.issued` | `PasswordTicketIssued` | A password ticket is issued | The caller's | The ticket | A person |
| `totp_ticket.issued` | `TotpTicketIssued` | A ticket for an authenticator application is issued | The caller's | The ticket | A person |
| `person.described_themselves` | `PersonDescribedThemselves` | A person says something of themselves | The person | The user, the name of the claim, whether it was taken back | A person |
| `address.confirmation_sent` | `AddressConfirmationSent` | A confirmation is sent to an address a person gave | The person | The user, the name of the claim | A person |
| `address.confirmation_withheld` | `AddressConfirmationWithheld` | A confirmation a person asked for is not sent, its budget spent | The person | The user, the name of the claim | A person |
| `address.established` | `AddressEstablished` | A person gives back the confirmation sent to an address of theirs | The person | The user, the name of the claim | A person |
| `notification_channels.chosen` | `NotificationChannelsChosen` | A person chooses the channels that tell them | The person | The subject, the names of what changed | A person |
| `archive.asked` | `PersonAskedForTheirArchive` | A person asks for their archive | The person | The identifier of the archive and the subject | A person |
| `archive.taken` | `PersonTookTheirArchive` | A person downloads it | The person | The same | A person |
| `archive.dropped` | `PersonDroppedTheirArchive` | A person has it dropped | The person | The same | A person |
| `group.created` | `GroupCreated` | A group is created | The caller's | The name of the group | Nobody |
| `group_membership.added` | `GroupMembershipAdded` | A person is made a member of a group by the tenant, or by a sign-in through an upstream provider that asserts it | The caller's, the upstream provider at a sign-in | The subject, the identifier of the group and its name | A person |
| `group_membership.removed` | `GroupMembershipRemoved` | A person is taken out of a group the same ways | The same | The same | A person |
| `tenant.contact_changed` | `TenantContactChanged` | An administrator sets or takes back the contact the tenant gives its people, through the administration API | The administrator | Nothing more | Nobody |
| `tenant.mail_signing_key_set` | `MailSigningKeySet` | An administrator sets a key the tenant signs its mail with, through the administration API | The administrator | The format, the fingerprint | Nobody |
| `tenant.mail_signing_key_removed` | `MailSigningKeyRemoved` | An administrator removes one the same way | The administrator | The same | Nobody |
| `tenant.chain_signed_anew` | `ChainSignedAnew` | A chain of the tenant is linked and signed again as the database holds it, with `beffroi:chain:sign-anew` | The host | The chain, the first and the last positions linked again | Nobody |
| `tenant.key_staged` | `TenantKeyStaged` | A key is drawn and staged, published in the JWK Set when its algorithm is one the set carries | The host | The key | Nobody |
| `tenant.key_rotated` | `TenantKeyRotated` | A key takes over | The host | The key activated, and the one it replaced | Nobody |
| `tenant.key_retired` | `TenantKeyRetired` | A key leaves the service | The host | The key, and why | Nobody |
| `tenant.data_keys_rewrapped` | `TenantDataKeysRewrapped` | The data keys are wrapped by another client | The host | The counts, the clients and the master key | Nobody |
| `tenant.data_keys_destroyed` | `TenantDataKeysDestroyed` | The data keys are erased | The host | The counts | Nobody |
| `kms.unavailable` | `KmsUnavailable` | The key management service fails on the path of a request | The host | What the service said | Nobody |
| `load.budget_spent` | `LoadBudgetSpent` | A request is refused for a spent load budget | The client when one was authenticated, an unauthenticated caller otherwise | The budget, written as the reason, the route, written as the method, the client when one was authenticated | A client, or nobody |

## The events of the protocol

| Act | Class | Raised when | Author | Carries beyond the five | Concerns |
|---|---|---|---|---|---|
| `authorization_code.issued` | `AuthorizationCodeIssued` | An authorization code leaves for a client | The person | The client, the subject, the grant, the session, the hash of the code, the scopes, when it expires | A person, a client |
| `authorization_code.replayed` | `AuthorizationCodeReplayed` | A code is presented a second time (RFC 6749 §4.1.2), and the tokens issued from it are revoked | The client that presented it | The hash of the code, the subject, the client it was issued to, the client that presented it, the hashes of the tokens revoked | A person |
| `tokens.issued` | `TokensIssued` | The token endpoint answers a client, whatever the grant | The client | The grant type and the grant, the client, the subject, null for a client acting for itself (RFC 6749 §4.4), the session, the scopes granted, when the access token expires, whether an ID token left, what the tokens are bound to, the hash of the refresh token, the claims asked for by name, the authorization details, the shape of the access token; never a token | A person or nobody, a client |
| `refresh_token.rotated` | `RefreshTokenRotated` | A refresh token is replaced by its successor (RFC 6749 §6) | The client | The client, the subject, the family, the hashes of both tokens, when the successor expires | A person, a client |
| `refresh_token.reuse_detected` | `RefreshTokenReuseDetected` | A rotated refresh token is presented again, or presented by two requests at once, and its whole family revoked (RFC 9700 §4.14.2) | The client | The client, the subject, the family, the hash presented, the hashes revoked | A person, a client |
| `refresh_token.outlived_its_session` | `RefreshTokenOutlivedItsSession` | A refresh token still recorded active is presented for a session that ended, and refused | The client | The client, the subject, the session, when the session ended | A person, a client |
| `session_tokens.revoked` | `SessionTokensRevoked` | The end of a session revokes the tokens of a client: one act for each client that lost a refresh token or an opaque access token still valid | The author of the end of the session | The client, the subject, the session, how many refresh tokens and how many opaque access tokens it lost | A person, a client |
| `token.revoked` | `TokenRevoked` | A client gives a token back at the revocation endpoint (RFC 7009 §2.1) | The client that revoked it | The client that revoked it, the subject, null for a token naming nobody, the type of the token, its hash, the grant, the access tokens revoked with a refresh token | A person, or nobody |
| `client_authentication.failed` | `ClientAuthenticationFailed` | A client fails to authenticate, at any endpoint that authenticates one | An unauthenticated caller | The reason, the client the request named when the tenant holds it, the method presented | A client, or nobody |
| `consent.granted` | `ConsentGranted` | A person agrees, on the consent page, on the page that confirms a device code, or when answering a backchannel request | The person | The consent, the client, the subject, the scopes, the authorization details, the consent it takes over from | A person, a client |
| `consent.revoked` | `ConsentRevoked` | A consent is taken back, by the person on their account, at the console, or by an administrator through the administration API | The caller's | The consent, the client, the subject, the grants revoked with it, the hashes of the refresh and access tokens revoked | A person, a client |
| `introspection.answered` | `IntrospectionAnswered` | A resource server is told who an active token names (RFC 7662 §2.2). An inactive token, or one naming nobody, raises nothing | The client that asked | The client that asked, the subject | A person, a client |
| `userinfo.answered` | `UserInfoAnswered` | A client is answered the claims of a person (OIDC Core §5.3) | The client | The client, the subject; never which claims | A person, a client |
| `logout_token.issued` | `LogoutTokenIssued` | A logout token is minted for a client of a session that ended (Back-Channel Logout 1.0 §2.6) | The author of the end of the session | The client, the subject, the logout URI, the session, the token | A person, a client |
| `logout_token.given_up` | `LogoutTokenGivenUp` | A logout token is refused by its client (Back-Channel Logout 1.0 §2.8), or could not be delivered, or issued for a client whose key could not be obtained, within the retries | The author of the end of the session | The client, the subject, the session, what the last attempt came back with; never the token | A person, a client |
| `backchannel_request.answered` | `BackchannelRequestAnswered` | A backchannel request is answered, yes or no, for a client registered to be called (CIBA Core §10.2) | The person | The client, the subject, null when the request named nobody, the notification endpoint, the identifier of the request, the notification token | A person or nobody, a client |
| `pushed_request.refused` | `PushedRequestRefused` | A `request_uri` presented at the authorization endpoint grants nothing (RFC 9126 §4) | An unauthenticated caller | The reason, the client that presented it when the tenant holds it, the client it was pushed by when the reference is one of the tenant's; never the reference | A client, or nobody |
| `registered_client.deleted` | `RegisteredClientDeleted` | A client that registered itself is gone: deleted at its configuration endpoint (RFC 7592 §2.3), by `beffroi:client:delete`, by an administrator through the administration API, or dropped for want of use | The caller's: the client itself, the administrator, or the host | The client | A client |
| `initial_access_token.issued` | `InitialAccessTokenIssued` | An initial access token is issued, at the console or through the administration API | The caller's | The identifier of the token | Nobody |
| `initial_access_token.revoked` | `InitialAccessTokenRevoked` | An initial access token is revoked the same way | The caller's | The identifier of the token | Nobody |
| `administration.person_read` | `PersonReadByAnAdministrator` | An administrator reads a person through the administration API, or writes what changes nothing of them and is answered the person | The administrator | The client the administrator acts through, the subject of the person | A person, a client |
| `administration.sessions_read` | `SessionsReadByAnAdministrator` | An administrator reads the sessions of a person that have not ended, those past their expiry included | The administrator | The same | A person, a client |
| `administration.journal_read` | `JournalReadByAnAdministrator` | An administrator reads the journal of a person | The administrator | The same | A person, a client |
| `administration.consents_read` | `ConsentsReadByAnAdministrator` | An administrator reads the applications a person agreed to | The administrator | The same | A person, a client |
| `administration.membership_read` | `MembershipReadByAnAdministrator` | An administrator reads the members of a group, a page at a time, one act per member | The administrator | The same | A person, a client |
| `administration.read_refused` | `ReadRefusedToAnAdministrator` | An administrator asks the administration API for more persons than the budget of their reads has left, and the request delivers nobody | The administrator, whose own act it is | The client the administrator acts through | A person, a client |

The reason of `client_authentication.failed` is one of `malformed_credentials`, `multiple_mechanisms`,
`mismatched_client_id`, `unsupported_scheme`, `no_credentials`, `unknown_client`, `unexpected_method`,
`invalid_secret`, `invalid_assertion`, `replayed_assertion`, `unreadable_client_keys`, `unexpected_certificate`,
`untrusted_certificate` and `unreadable_certificate`; the client is answered `invalid_request` or `invalid_client`
(RFC 6749 §5.2) whatever it is. The reason of `pushed_request.refused` is one of `unknown_request_uri`,
`expired_request_uri`, `already_used_request_uri` and `other_client`, a reference of another tenant being one this
tenant never issued, `unknown_request_uri`; the client is answered `invalid_request_uri` whatever it is.

## The event of the SAML package

| Act | Class | Raised when | Author | Carries beyond the five | Concerns |
|---|---|---|---|---|---|
| `saml.service_provider.signed_in` | `ServiceProviderSignedIn` | Single sign-on answers a service provider with an assertion written from a session | The person | The session, the entity ID of the service provider, the subject; never the `NameID` it was given | A person |
