---
title: Credentials
description: Several per person, each of a kind of its own, each declaring what it can do and what it proves, and what the person is told when they change.
---

# Credentials

A person holds credentials, not a password: a password, passkeys and a TOTP with its backup codes can exist at
the same time. Each kind is a class of its own, which names itself and declares what it can do by the interfaces
it implements, so a credential that can be revoked and one that completes a password are told apart by their
type and never by a `match` on a string.

## The kinds

| Kind | Per person | Proves | Taken out of use | Page |
|---|---|---|---|---|
| `password` | One | `pwd` | Replaced, never revoked, or forgotten by the floor of the tenant | [Passwords](passwords.md) |
| `passkey` | Several | `hwk` or `swk`, and `user` | Revoked, or forgotten by the floor of the tenant | [Passkeys](passkeys.md) |
| `totp` | One active | `otp`, a code or a backup code alike | Revoked, or forgotten by the floor of the tenant | [TOTP](totp.md) |

[Backup codes](backup-codes.md) are not a kind: they are held by the TOTP credential they stand in for, ten of
them, and a renewal replaces the set.

Every credential holds its identifier, the person and the tenant it belongs to, when it was created and when it
was last used, and each kind keeps what makes it that kind in a table of its own: a hash for a password, a
public key and its counters for a passkey, a sealed secret and hashed codes for a TOTP. The provider holds
nothing a credential could be presented with: a hash does not open, a passkey's private key never leaves the
authenticator, and the secret of a TOTP is an envelope only the key management service of the tenant opens.

## What a kind declares

| Interface | What it says | Kinds |
|---|---|---|
| `ProvingCredentialInterface` | What one authentication with it may prove, as `amr` values (RFC 8176 §2), nothing for a revoked one | `password`, `passkey`, `totp` |
| `RevocableCredentialInterface` | It can be taken out of use and keep its row | `passkey`, `totp` |
| `SecondFactorCredentialInterface` | It completes a password rather than replacing it: while one is active, a password alone signs nobody in | `totp` |
| `NameableCredentialInterface` | Its holder names it, and renames it | `passkey` |
| `ExternallyIdentifiedCredentialInterface` | A party presents it by an identifier of its own before anything is verified, unique in the tenant | `passkey`, by its credential ID |

What a person can still prove, and so which class a [step-up](../authentication-sessions.md#proving-again) may
reach for them, is read credential by credential from `ProvingCredentialInterface`, never from a kind.

## What the floor of the tenant admits

The [floor of the logins](../../../operators/tenant/tenants.md#the-floor-of-its-logins) of a tenant admits a credential when it reads at
least one of the methods that credential proves. A credential it does not admit is not offered at the login,
cannot be enrolled, and is forgotten, row and secret, when the floor is raised.

| Floor | Password | Passkey | TOTP and backup codes |
|---|---|---|---|
| `single_factor` | Admitted | Admitted | Admitted |
| `two_factors` | Admitted | Admitted | Admitted |
| `phishing_resistant` | Not admitted | Admitted | Not admitted |
| `phishing_resistant_hardware` | Not admitted | A passkey bound to its authenticator only | Not admitted |

A person whose address is of a domain an [upstream identity provider](../../../operators/saml/federated-sign-in.md) answers
for is posed no local credential at all, whatever the floor, and a credential they held before their domain was
federated signs them in no more.

## Revoked and forgotten

**A revoked credential keeps its row.** It never authenticates again, it stays listed with the date it was revoked
in `beffroi:user:show` and in the archive of the person, and a revoked passkey on the page of the passkeys too,
where a revoked TOTP leaves the page of the second factor. The first revocation wins: revoking it again changes
nothing and announces nothing, and through the administration API answers the credential as it is, which is a
read of the person, `administration.person_read`. A person revokes their own on [the pages of their
account](../../../operators/application/account.md#taking-it-back), an administrator any of them through the administration
API, the act `credential.revoked` then naming them, and an operator any of them:

``` bash
bin/console beffroi:user:revoke-credential alice 0199f1c2-7b3a-7c4d-9e5f-1a2b3c4d5e6f
```

The identifier is the one `beffroi:user:show` lists. A password is refused there, a password being replaced and
never revoked. What happens to the sessions a credential opened is the caller's: revoking a passkey or a TOTP
leaves them as they are.

**A forgotten credential keeps nothing.** Raising the floor of a tenant forgets every credential the floor does
not admit, its row and its secret, and a credential revoked earlier, which proves nothing any more, is left
where it was. The act, `credential.forgotten`, stays in the journal of the person, and it is the only trace left.

## Where a person reads them

The pages of the account show the password with the date its hash was last written, which a rehash moves as a
new password does, each passkey with its name, its dates and its state, and the authenticator application with
its dates and the number of backup codes left. The archive a
person asks for lists every credential with its kind, its identifier, its name, its credential ID when it has
one, and its dates, and never a hash, a secret or a public key.

## What the person is told

Five acts on the ways a person signs in are told to that person once they are done, outside the request that
did them, and whoever did them: the person on their account or with a ticket, an administrator through the
administration API, or the operator at the console (NIST SP 800-63B §4.1.2.1, §4.5).

| Act | Told when |
|---|---|
| `credential.enrolled` | A passkey or an authenticator application is enrolled, or a password ticket poses the first password of the person |
| `credential.revoked` | A passkey or an authenticator application is revoked, the one a ticket for an authenticator application replaces included |
| `password.changed` | The password is replaced, on the account or with a password ticket |
| `enrolment_ticket.issued` | A link to add a passkey is issued for the person |
| `backup_codes.renewed` | The backup codes are drawn again |

The core hands each one to `CredentialChangeNotifierInterface`, with the name the journal writes it under, the
kind of the credential when it changed one, when it happened and the person, and nothing that identifies what
changed: the person reads that on their account, signed in. An act that is refused tells nothing, and neither
does revoking a credential already revoked, which changes nothing. Nothing else is told, these changes among
them:

- the issuance of a password ticket or of a ticket for an authenticator application, whose spending is told by
  the acts it writes;
- a credential the floor of the tenant forgets;
- a linked identity `beffroi:user:link` adds, and a password `beffroi:user:set-password` poses, neither of which
  writes an act.

The application puts what the port is handed on the lane of notifications, which hands it to every class
implementing `App\Credential\CredentialChangeChannelInterface` and tagged `beffroi.credential_change_channel`, none
in the application, then to [web push](../../../operators/application/web-push.md#a-way-of-signing-in-changed) while web push is
on, to mail while `BEFFROI_MAIL_DSN` names a transport, and to SMS while `BEFFROI_SMS_DSN` names one. Mail goes
to an address marked verified and SMS to a number marked verified. The person cannot turn this notice off: it goes
out on every channel the deployment wires.
The page of web push says what the notice carries, [the contact of the
tenant](../../../operators/tenant/tenants.md#the-contact-it-gives-its-people) among it.

Each channel is tried on its own, on a schedule of its own: thirty-one attempts over twenty-five hours in the
image, which the deployment sets in `BEFFROI_NOTICE_RETRIES`, `BEFFROI_NOTICE_RETRY_DELAY`,
`BEFFROI_NOTICE_RETRY_MULTIPLIER` and `BEFFROI_NOTICE_RETRY_MAX_DELAY`. A mail of a tenant that signs its mail,
or of a person who asked for it encrypted, never leaves unsigned or in the clear: an attempt that cannot sign or
encrypt it fails, and comes back. A channel that spends its attempts writes the act `credential_change.not_told`
to the journal of the person, which the Monitoring section of the [terminal
client](../../terminal-client.md#the-sections) counts among the failures, as "change notifications not
delivered". In the browser of the sign-in that follows, the person is told once, before the request goes on or
on the home of their account, that a change to how they sign in could not be notified to them, with a link to
their activity.

### A change of address or of phone number

A change of the address or of the phone number of a person is told the same way, whoever wrote it: the person on
their account, an administrator through the administration API, the operator with `beffroi:user:profile`, or an
upstream provider at a sign-in. A change is a value written, replaced or taken away, or a verification taken away;
a verification earned tells nothing, and neither does an address written again with other capitals for the same
mailbox, or the number the person holds said again, which keeps its verification. The notice names what changed
and never a value: "The email address of your account was changed on {when}."

**The channel it replaced is told too.** The address or the number the change replaced no longer reaches the
person once it is written, so when they held it verified until the change, it is told on its own: by mail to the
replaced address while the deployment sends mail, by SMS to the replaced number while it sends SMS. A mail to a
replaced address is encrypted to what the person gave for that address, when they gave a key for it.

**Two notices an hour.** The changes of one channel are counted in windows of an hour, by person and channel, and
for each replaced value apart: the first change of a window is told at once, the second at the end of the window,
and a third tells nothing of its own, the notice of the second telling it. No configuration changes these numbers.
Each channel is attempted and given up as the others are, `credential_change.not_told` included.

## Adding a kind

A kind is a class that extends `Credential`, or `RevocableCredential` when it can be revoked, names itself in
`kind()` and implements the interfaces of what it can do, with a table of its own in the Doctrine mapping: the
store reads the kinds from the entities mapped under `Credential` and names none of them. For it to sign
anybody in, the firewall needs a login that proves it, a class tagged `beffroi.login`, which
[security](../../../operators/application/security.md) describes.
