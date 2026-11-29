---
title: Pairwise subjects
description: 'The same person under a different identifier per sector, OIDC Core §8.1: how a client chooses the kind, how the identifier is computed, what the sector is, and what keeps it stable.'
---

# Pairwise subjects

The `sub` a client receives for a person depends on the kind of subject identifier it registered (OIDC Core
§8). With `public`, every client sees the identifier the account carries. With `pairwise`, each sector sees
an identifier of its own, so that two clients of two sectors hold two different strings for one person and
cannot find out they are looking at the same one by comparing them (OIDC Core §8.1).

## Choosing the kind

A client chooses its kind when it registers ([dynamic registration](dynamic-registration.md)):

``` json
{
    "client_name": "Billing",
    "redirect_uris": ["https://billing.example.com/oidc/callback"],
    "subject_type": "pairwise"
}
```

`subject_type` is `public` or `pairwise`, the two kinds the application wires, which the discovery document
lists in `subject_types_supported` in that order. A client that registers none takes the first, `public`. A
kind nothing wires is refused with `invalid_client_metadata`, rather than served an identifier of another
kind.

## The identifier

A pairwise identifier is the SHA-256 of three things, written in base64url:

```
BASE64URL(SHA256(sector || subject of the account || salt of the tenant))
```

It is computed and never drawn, so it is the same identifier after a restore of the database, after an import
that keeps the subjects of the accounts, and in every worker at once. One person has one identifier per
sector, and two clients of one sector see that person under the same one. It is the `sub` of every document
written for the client: the ID token, the self-contained access token, the UserInfo answer, and the
introspection of its tokens.

## The sector

The sector is a host, never a URL, read from what the client registered, the first of these that answers. A
host stands for the sector only where the identifiers of a person reach the client on it:

| What the client registered | Its sector |
|---|---|
| A `sector_identifier_uri` | The host of that URI |
| Redirect URIs, and its `initiate_login_uri` when it registers one, all on one host, for a client no grant hands identifiers without a redirection | That host, where the code goes back (OIDC Core §8.1) and where `/initiate-login` sends the browser (OIDC Core §4) |
| A `jwks_uri`, for a client that authenticates with a key published there, `private_key_jwt` or `self_signed_tls_client_auth`, and that registers no redirect URI or is registered for the device code or the backchannel grant | The host of the `jwks_uri` (CIBA Core §4): every token it is handed at the token endpoint proves it holds that key |

The device code and the backchannel grant hand the identifiers of a person at the token endpoint, with no
redirection to vouch for a host, so the redirect URIs of a client registered for one of them name no sector. A
`pairwise` client of one of those grants that registers itself therefore authenticates with a key published at
its `jwks_uri`, whether its sector is the host of that URI or a `sector_identifier_uri` whose document lists
it, and a public client of the device code that registers itself cannot be `pairwise`. The
`sector_identifier_uri` of a client the deployment declares is not read: its host is the sector, whatever the
client authenticates with.

A `pairwise` client whose redirect URIs and login URI are on several hosts and who registered no
`sector_identifier_uri` names no sector, and neither does one that matches no line of the table: both are
refused when the client is read, rather than served an identifier computed from whichever value came first,
because the sector decides which clients see a person under the same identifier. A redirect URI of a
private-use scheme, such as `com.example.app:/oauth2redirect/example-provider`, names no host at all (RFC 8252
§7.1): a `pairwise` client that registers one, where its redirect URIs would name its sector, names that
sector with a `sector_identifier_uri`, or is refused the same way.

**Clients that must recognise the same people share a sector.** Clients whose redirect URIs are all on one
host are of that host's sector already. Clients on several hosts register one `sector_identifier_uri` on a
host of their own, the same for all of them, behind which the document lists the redirect URIs of every one
of them (OIDC Registration §5): they are then of that host's sector, and see a person under one identifier.

**A sector is a claim a registered client proves.** A client that [registers
itself](dynamic-registration.md) with a `sector_identifier_uri` publishes behind it the JSON array of URIs of
OIDC Registration §5, and the array lists every URI the table above could judge the client on: its redirect
URIs and its `initiate_login_uri`, or the `jwks_uri` of the key it authenticates with. A client that has none
of these to list is refused with `invalid_client_metadata` before the document is read, since nothing in it
could vouch for the client. Otherwise the provider reads it once, when the registration or its replacement is
written, with one `GET` that follows no redirect and reaches no private network of the deployment it does not
name, within `BEFFROI_REGISTRATION_SECTOR_IDENTIFIER_TIMEOUT` seconds, three in the image, and
`BEFFROI_REGISTRATION_SECTOR_IDENTIFIER_MAX_SIZE` bytes, 65536 in the image
([configuration](../../operators/application/configuration.md#registration)). A document that cannot be read, that is not
an array of strings, or that leaves one of those URIs out, refuses the registration with
`invalid_client_metadata`, and the description of a document that cannot be read says nothing of what the
read met. Without that proof, a client able to name any sector could put itself in another's and read its
users under their identifiers.

## The salt

The salt is a secret of the tenant: 256 random bits, drawn the first time the tenant needs it and never
again, sealed by the key management service of the tenant, and kept as a file beside its sealed keys,
`var/keys/<tenant slug>/pairwise.salt` under the application, in the directory the processes share ([what the
processes share](../../operators/application/deployment.md#what-the-processes-share)). Two workers that draw at the same
moment leave one salt, the one written first, and the other reads it back. The same salt computes the
persistent `NameID` the [SAML identity provider](../../operators/saml/identity-provider.md) gives a service provider, from
other inputs, so that no identifier of one is an identifier of the other, and whichever of the two is computed
first draws it.

!!! warning "Back the salt up with the keys"

    A salt lost, or replaced by another, changes every pairwise identifier of the tenant: nothing leaks, but
    every client that attached an account to the identifiers it held stops recognising its users. Two
    deployments that share a salt give the same identifier to the same subject in the same sector.

## The way back

A hash goes one way, so a `sub` a client presents cannot be turned back into a person by computing anything.
The first time an identifier is written for a sector, the provider records which person it names in that
sector, in the `beffroi_pairwise_subject` table, and reads it back from there. A `sub` is always read for the
client that presents it, in that client's sector and in no other:

- a `login_hint` read as a `sub` ([interactions](interactions.md#the-login-page)) names somebody only when the
  client sending it was given that identifier, or a client of its sector was, and only a person that client
  may be told of: one who gave it a consent still in force, or anybody for a client the configuration declares
  `requires_consent: false`, and nobody to a public client whose request comes back to a redirect URI other
  than HTTPS (RFC 8252 §8.6);
- an `id_token_hint`, at the authorization endpoint ([interactions](interactions.md)) and at the end session
  endpoint ([logout](logout.md)), names the person signed in when its `sub` is the identifier the client it was
  issued to holds of that person, and so does a `sub` a `claims` request asks the ID token for;
- the hints of a [backchannel authentication](grants/backchannel-authentication.md) request are read the same
  way;
- a self-contained access token somebody signed in for is found to be that person's by its `sub`, read for
  the client it was issued to. An opaque access token names its person in its record, and a self-contained
  one whose `sub` another client named carries its person sealed, so neither is looked up.

[:beffroi-arrow-right: Clients](clients.md) and [scopes and claims](scopes-and-claims.md)
