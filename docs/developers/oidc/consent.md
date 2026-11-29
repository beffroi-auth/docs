---
title: Consent
description: When a person is asked what a client may obtain, what the consent page shows, what a consent holds, and what taking one back takes away.
---

# Consent

A consent is what a person agreed to let one client obtain about them: a set of scopes, the claims agreed to
by name, and the [authorization details](authorization-details.md) the client asked for beyond them. It is
recorded once per person and client, and a request that asks for no more than it covers is answered without
asking again, unless nothing assures who the client is ([below](#when-a-person-is-asked)). A person reads
their consents and takes any of them back from [the pages of their
account](../../operators/application/account.md), an operator does the same at the console, and an administrator through the
administration API.

## When a person is asked

The question is asked during an [interaction](interactions.md), once the person is signed in:

- **A client declared with `requires_consent: false`** is never asked about, `prompt=consent` included: it
  is the first-party application of a deployment. The member is out of reach of a deployment of the image,
  which declares no client and refuses the member to a client that registers ([what the image does not
  set](clients.md#what-the-image-does-not-set)), so every client of the image is asked about as the next
  lines say. A public client that registers a redirect URI other than HTTPS cannot be declared so: the
  start fails.
- **A public client sent back anywhere but to HTTPS**, to the loopback interface or to a private-use scheme,
  is asked about at every request, as if no consent had been given (RFC 8252 §8.6). Any program of the device
  can take its `client_id` and receive a code there, listening on the loopback interface or claiming the
  scheme, so nothing proves that the code reaches the application the person agreed to. The consent given on
  such a request is recorded as any other, and counts for the requests of that client on an HTTPS redirect
  URI.
- **Any other client** is asked about when no consent of this person is in force for it, when the one in
  force does not cover every scope of the request, every authorization detail of it or every claim it asks
  for by name, and whenever the request says `prompt=consent`. A confidential client proves itself by its
  authentication, so a consent counts for it whatever its redirect URI.
- **With `prompt=none`**, a request that would have shown the page is answered `consent_required` at the
  redirect URI instead (OIDC Core §3.1.2.6).

A consent covers a scope when it holds it, and an authorization detail when it holds an identical one, the
same type with the same members: a request that changes anything in a detail asks again. It covers a claim
asked for by name when it holds that claim by name or holds a scope that stands for it, and a claim no scope
the client registered stands for asks nothing, since it is not served. A request that asks for no detail, and
for no claim by name beyond what its scopes stand for, is covered by any consent that holds its scopes.

## The page

The consent page, `/consent`, says who is asking and what for, in the language of the interaction:

| What it shows | Where it comes from |
|---|---|
| "Authorise *the client*", as its title | The `client_name` of the client, or its `client_id` when it registered none |
| Its logo | The `logo_uri` of the client, loaded by the browser of the person with no referrer. The provider never fetches it |
| "You are signed in as *username*." | The account of the session |
| Every scope of the request | `openid`, `profile`, `email`, `address`, `phone` and `offline_access` in words, any other scope by its name |
| The claims the request asks for by name that no scope of it stands for | The claims of OIDC Core §5.1 in words, any other by its name |
| What the request asks for beyond its scopes | One line per authorization detail, in the words its type gives |
| Links to the client's pages | `policy_uri`, `tos_uri` and `client_uri`, in that order, each only when registered, opened in a new tab with no referrer |
| Two buttons, Allow and Deny | |

The logo and the three pages of a client that registered itself are shown only when they are on the scheme
and the host of one of its redirect URIs (RFC 7591 §5); one elsewhere is left out, and the registration
keeps it. Those a deployment declares, or a software statement attests, are shown wherever they are.

The page lists every scope the request asks for, those already agreed to included, and every authorization
detail. Of the claims a request names one by one in its `claims` parameter (OIDC Core §5.5), it lists those a
scope the client registered stands for and no scope of the request does: a claim a scope of the request
stands for is agreed to with that scope, and a claim no scope of the client stands for is not served, which is
no error (OIDC Core §5.5.1), so the page does not ask about it ([scopes and claims](scopes-and-claims.md)).

Its Content-Security-Policy is the one of the deployment, completed with the origin of the client's logo and
the one of the tenant's logo in `img-src`, and in `form-action` the origin of the redirect URI, or the scheme
of a private-use one, which has no origin (CSP Level 3 §2.3.1), where the answer is carried after an Allow:
nothing a client registers makes the page load anything else. The template
is `consent.html.twig`, in `apps/beffroi/templates/beffroi/` with every other page of the provider, and it lists
the claims with `claims.html.twig`, as the pages of the account list those a consent holds
([pages](../../operators/application/pages.md)).

**Allow** records the consent and the interaction goes on, to the code. **Deny** ends the interaction, and
the client receives `access_denied` at its redirect URI (RFC 6749 §4.1.2.1). A form posted without the token
the page was rendered with is refused with a `403` page and decides nothing.

## What a consent holds

| Field | What it is |
|---|---|
| The person and the client | One consent in force per pair |
| The scopes | Every scope agreed to |
| The authorization details | Every detail agreed to, each once, none when nothing beyond the scopes was asked |
| The claims agreed to by name | Every claim the page listed when the person agreed, each once, none when no request asked for one |
| When it was given, and when it was taken back | A consent taken back stays as a record, and asks again |

**A new agreement extends, and never takes back.** When a person agrees to a request while a consent is in
force, the provider records a new consent holding the scopes, the details and the claims agreed to by name of
both, each once, and takes the previous one back at that instant. A request that asked for less does not
narrow what was agreed before, and a request that asked for no detail keeps the details already held. A
`ConsentGranted` event names the new consent and the one it replaced.

The same consent is recorded whichever page asked for it: the consent page of an authorization request, the
page where a person approves the code of a device, and the page where they approve a backchannel request. The
last two add scopes alone, those flows reading neither an authorization detail nor a claim by name.

## Taking it back

A person takes a consent back from the page of their account that lists the applications they allowed; an
operator does it at the console:

``` bash
bin/console beffroi:user:applications alice
bin/console beffroi:user:revoke-consent alice s6Bh3dRkqt3Hm9vBkrnfeR7_xU2ZyQ4lJaN0cP8TwYg
```

`beffroi:user:applications` lists the consents in force of a person, with what each client holds.
`beffroi:user:revoke-consent` takes back the consent a person gave a client, and says so when there was none.
An administrator reads the same consents and takes one back through the administration API: the read is an act
of the person, `administration.consents_read`, and the act `consent.revoked` names the administrator. Whoever
takes it back, the same thing happens, and **what was issued under the consent goes with it**:

- the consent is taken back, so the next authorization request of that client asks again;
- every grant this person left to this client is revoked, an authorization code, a device code they approved
  and a backchannel request naming them alike, so no access token that descends from one opens UserInfo or
  is described as active by the introspection endpoint any more, and none of them not yet exchanged gives a
  token: the token endpoint answers `invalid_grant`. A backchannel request nobody had answered leaves the page
  of pending requests;
- every refresh token the client holds for this person is revoked, so nothing renews;
- every opaque access token the client holds for this person is removed, and an unknown token is an invalid
  one (RFC 6750 §3.1).

A self-contained access token in the hands of a resource server that verifies it offline is still worth
something until it expires, ten minutes by default (RFC 9068 §4): nothing the provider does reaches it there.
Its introspection says it is inactive from the instant the consent is taken back.

A `ConsentRevoked` event names the consent, the client, the person, and what went with it, by identifier.

[:beffroi-arrow-right: The account pages](../../operators/application/account.md) and
[interactions](interactions.md)
