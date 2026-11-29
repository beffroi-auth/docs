---
title: Clients
description: What a client is, how it registers, every member it registers, what the image gives every client, and what the provider refuses when it reads one.
---

# Clients

A client is an application the provider answers, known by its `client_id`. It holds the addresses a browser
may be sent back to, the one method it authenticates with, the scopes and resources it may ask for, and how it
wants the documents written for it. A client of a deployment of the image registers itself at the
[registration endpoint](dynamic-registration.md): the image declares none. The configuration of the
application can declare clients too, and only the configurations of its development stack and of its own suite
do, for the conformance suite, the demonstrations and the tests. Every client is read by the same reader under
the same rules, so a member means the same thing wherever it was written. A registration is held to four
rules more, when it is written: the scopes it names are ones its tenant hands out, an algorithm it names for
what the provider signs for it is one its tenant holds an active key for, a `sector_identifier_uri` it names is
backed by the document behind it ([pairwise subjects](pairwise-subjects.md)), and its request objects are
never read unsigned.

## Registering one

A deployment opens registration and names the scopes of the APIs its tenant protects
([configuration](../../operators/application/configuration.md)):

``` dotenv
BEFFROI_REGISTRATION_MODE=initial_access_token
BEFFROI_TENANT_SCOPES='["invoices.read"]'
```

The client registers with an initial access token the console issues ([your first
client](../connect/your-first-client.md)), and this body:

``` json
{
    "client_name": "Billing",
    "logo_uri": "https://billing.example.com/logo.svg",
    "policy_uri": "https://billing.example.com/privacy",
    "redirect_uris": ["https://billing.example.com/oidc/callback"],
    "post_logout_redirect_uris": ["https://billing.example.com/"],
    "grant_types": ["authorization_code", "refresh_token"],
    "token_endpoint_auth_method": "private_key_jwt",
    "jwks_uri": "https://billing.example.com/.well-known/jwks.json",
    "scope": "openid profile email offline_access invoices.read"
}
```

A registration that does not hold together is refused with the rule it broke, as the `400` of RFC 7591
§3.2.2, before anything is served under it.

**What a member left out means is what RFC 7591 §2 says a client that registers itself gets.**

| Member | Left out |
|---|---|
| `grant_types` | `authorization_code` |
| `scope` | `BEFFROI_REGISTRATION_DEFAULT_SCOPE`, or `openid` alone |
| `token_endpoint_auth_method` | `client_secret_basic` |
| `subject_type` | The first kind wired, `public` |

**A secret is drawn by the provider**, for a client whose method proves one, and said once, in the answer to
its registration. The provider keeps a hash of it, except for a client that authenticates with
`client_secret_jwt`: that method computes a MAC with the secret, so the provider keeps the secret itself,
sealed.

## What a client registers

Every member below is spelled in a registration request under the name RFC 7591 §2, OIDC Registration §2 or
the specification of its feature gives it, the members marked *deployment* being this provider's own.
`software_id`, `software_version` and `software_statement` are read in a registration request alone. A
member this provider does not read is refused rather than ignored, and a value of the wrong kind is refused
rather than converted: a string where a list is expected, or `"true"` where a boolean is.

The members marked *deployment* are exceptions to a rule, or privileges, written by whoever declares a client,
by the [registration policy](dynamic-registration.md) of the tenant, or by the initial access token a client
registers with. A client never sends one: one in the body of its registration request is refused with
`invalid_client_metadata`, and a software statement does not grant one either. A deployment of the image gives
five of them through its initial access tokens alone: [what the image does not
set](#what-the-image-does-not-set) says what every client of the image has otherwise.

### Who is asking

| Member | What it decides |
|---|---|
| `client_name` | The name the consent page shows, plain text of a hundred characters at most. A client that registers none is shown under its `client_id` |
| `logo_uri` | The image the consent page shows. The browser of the person loads it from the client, with no referrer, and the provider never fetches it |
| `policy_uri`, `tos_uri`, `client_uri` | The pages the consent page links to, in that order |
| `contacts` | Ways to reach the people responsible for the client, each plain text of 255 characters at most. No page shows them |

**A client that registers itself shows its pages from its own host.** Its `logo_uri`, `client_uri`,
`policy_uri` and `tos_uri` are shown only when each is on the scheme and the host of one of its redirect URIs
(RFC 7591 §5). One elsewhere, a logo served from another host for instance, is kept in the registration and
shown nowhere, each member decided on its own, and the consent page shows the name alone when none is left. A
page the configuration declares, or a software statement signs, is shown wherever it is.

### Where a browser goes

| Member | What it decides |
|---|---|
| `redirect_uris` | Where the answer of the authorization endpoint may go, compared byte for byte with the `redirect_uri` of a request (RFC 6749 §3.1.2.3), the port of a loopback URI aside. HTTPS, plain HTTP on a loopback host, or a private-use scheme ([the addresses a client registers](#the-addresses-a-client-registers)) |
| `post_logout_redirect_uris` | Where a browser may be sent after a logout, compared the same way, under the same rules |
| `initiate_login_uri` | Where the provider sends a browser to have this client begin a login (OIDC Core §4), from `/initiate-login?client_id=...`, with the `iss` of the tenant, and the `sub` of the person signed in as `login_hint` only when the client may be told of her: the configuration declares it `requires_consent: false`, or she gave it a consent still in force and the client is confidential or registers HTTPS redirect URIs only (RFC 8252 §8.6). HTTPS, on a loopback host as anywhere else |

### What it may ask for

| Member | What it decides |
|---|---|
| `grant_types` | The grants it may use at the token endpoint, among those the provider is wired with |
| `response_types` | `code`, and nothing else. It is not kept, the grants saying the same thing: a registration that names `code` without the grant that answers with one is refused |
| `scope` | The closed list of scopes it may ask for, space delimited (RFC 6749 §3.3). A scope outside it is `invalid_scope` |
| `resources` | *Deployment.* The resources it may ask an access token for (RFC 8707 §2). See [resources](resources.md) |
| `authorization_details_types` | The types of authorization detail it may ask for (RFC 9396 §2), among those the provider is wired with. See [authorization details](authorization-details.md) |

### How it proves who it is

| Member | What it decides |
|---|---|
| `token_endpoint_auth_method` | The one method it authenticates with, among those the provider is wired with. See [client authentication](client-authentication.md) |
| `jwks`, `jwks_uri` | Its public keys, inline or behind a URL, one or the other and never both: a JWK Set of a hundred keys at most. A symmetric key (`kty: oct`) is refused, and so is a key that carries a private member (`d`, `p`, `q`, `dp`, `dq`, `qi` or `oth`, OIDC Registration §2) or an RSA key whose modulus is shorter than 2048 bits (RFC 7518 §3.3, §4.3) |
| `tls_client_auth_subject_dn`, `tls_client_auth_san_dns`, `tls_client_auth_san_uri`, `tls_client_auth_san_ip`, `tls_client_auth_san_email` | What names it in its certificate (RFC 8705 §2.1.2), exactly one of the five, for `tls_client_auth` and for no other method. That method is wired, and so registered, only while the deployment names the host that asks for a certificate and the authorities that issue them ([a certificate](client-authentication.md#a-certificate)) |

### How its requests are made

| Member | What it decides |
|---|---|
| `requires_pkce` | *Deployment.* `true` by default. `false` is accepted for a confidential client only, which may then send no `code_challenge`; a challenge it sends is verified all the same |
| `require_pushed_authorization_requests` | Its authorization requests are only read from a [pushed request](pushed-authorization-requests.md) (RFC 9126 §6) |
| `require_signed_request_object` | Its authorization requests are only read from a [request object](request-objects.md), whose signature is what `request_object_signing_alg` says, and its backchannel authentication requests only from an object it signed |
| `request_object_signing_alg` | The one algorithm its request objects are signed with. Left out, any algorithm the provider verifies, and never an unsigned object. `none`, which reads its objects unsigned, is written only by the configuration that declares a client: a client that registers itself is refused it, in its body as in a software statement |
| `request_uris` | The URLs a request object of this client may be read back from, compared byte for byte, fragment included |

### What it receives

| Member | What it decides |
|---|---|
| `access_token_format` | *Deployment.* The shape of its access tokens: `jwt` or `opaque`. See [access tokens](tokens/access-tokens.md) |
| `require_sender_constrained_tokens` | *Deployment.* A token request that proves neither a certificate its tokens are bound to nor a DPoP key is refused with `invalid_request` rather than answered with bearer tokens |
| `tls_client_certificate_bound_access_tokens` | Its tokens are bound to the certificate of its connection whichever way it authenticated (RFC 8705 §3.4), and a token request that presents none is refused with `invalid_request` |
| `dpop_bound_access_tokens` | Its tokens are bound to a key it proves with DPoP (RFC 9449 §5.2), and a token request that carries no DPoP proof is refused with `invalid_request`. `false` by default. A client whose tokens are bound to its certificate cannot register it. See [sender-constrained tokens](sender-constrained/index.md#a-client-that-must-bind) |
| `id_token_signed_response_alg` | The algorithm its ID tokens and logout tokens are signed with. Left out, `RS256`, the first algorithm wired |
| `id_token_encrypted_response_alg`, `id_token_encrypted_response_enc` | Its ID tokens and its logout tokens encrypted to one of its keys once signed. The two go together, neither has a default |
| `userinfo_signed_response_alg` | Its UserInfo answer as a signed JWT (`application/jwt`). Left out, plain JSON |
| `userinfo_encrypted_response_alg`, `userinfo_encrypted_response_enc` | Its UserInfo answer encrypted to one of its keys |
| `authorization_signed_response_alg` | The algorithm of its [signed authorization responses](response-modes.md). Left out, `RS256` |
| `authorization_encrypted_response_alg`, `authorization_encrypted_response_enc` | Its signed authorization responses encrypted to one of its keys |
| `introspection_signed_response_alg` | The algorithm the JWT answers of the [introspection endpoint](introspection-and-revocation.md#a-signed-answer) are signed with (RFC 9701 §6). Left out, `RS256` when the tenant holds a key for it, and otherwise the first algorithm the tenant holds one for. Never `none` |
| `introspection_encrypted_response_alg`, `introspection_encrypted_response_enc` | Its introspection answers signed, then encrypted to one of its keys, whatever its `Accept` header asks |
| `requires_consent` | *Deployment.* `true` by default. `false` names a first-party application, which no [consent page](consent.md) is shown for, and is refused at the start for a public client that registers a redirect URI other than HTTPS (RFC 8252 §8.6) |

What encryption a client may register, and which of its keys a document is addressed to, is on [the page
about encryption](tokens/encryption.md).

### Who it sees

| Member | What it decides |
|---|---|
| `subject_type` | `public` or `pairwise`, the kind of `sub` it sees for a person (OIDC Core §8) |
| `sector_identifier_uri` | The sector its pairwise identifiers belong to. See [pairwise subjects](pairwise-subjects.md) |

### Logout, backchannel authentication and token exchange

| Member | What it decides |
|---|---|
| `backchannel_logout_uri`, `backchannel_logout_session_required` | Where a logout token is posted, and whether the client reads its `sid` (Back-Channel Logout 1.0 §2.2). See [logout](logout.md) |
| `frontchannel_logout_uri`, `frontchannel_logout_session_required` | The page loaded in a frame at a logout, and whether it receives `iss` and `sid` (Front-Channel Logout 1.0 §2) |
| `backchannel_token_delivery_mode` | `poll` or `ping`, for a client of the backchannel flow (CIBA Core §4). No default. See [backchannel authentication](grants/backchannel-authentication.md) |
| `backchannel_client_notification_endpoint` | Where the provider calls a `ping` client back. Required with `ping`, refused with another mode or with none |
| `token_exchange` | *Deployment.* For a client of the token exchange grant: `subject_token_types`, and `may_act_for_a_user`. See [token exchange](grants/token-exchange.md) |
| `may_act` | *Deployment.* Who may act for the subject of a token issued to this client (RFC 8693 §4.4) |

### What it says of its software

| Member | What it decides |
|---|---|
| `software_id`, `software_version` | Registration only: what the software the client is an instance of calls itself, and its version (RFC 7591 §2), each plain text of 255 characters at most |
| `software_statement` | Registration only: read by the registration mode that takes one, never as metadata. See [dynamic registration](dynamic-registration.md) |

## What the image does not set

A deployment of the image declares no client, and no variable gives the registration policy of its tenant a
member of the deployment. Five of them reach a client of the image through the initial access token it
registered with alone, when the token was issued with them, at the console or through the administration API
([dynamic registration](dynamic-registration.md#the-three-modes)), and the other two reach none. A member
nobody gave a client is at the value the reader takes when it is left out:

| Member | What a client of the image has |
|---|---|
| `requires_consent` | `true`: the [consent page](consent.md) is shown for every client. No token gives it |
| `requires_pkce` | `true`: every authorization request carries a `code_challenge`, the ones of confidential clients included. No token gives it |
| `access_token_format` | The first shape wired, `jwt`, every access token being an `at+jwt` ([access tokens](tokens/access-tokens.md)), unless its token was issued with `--access-token-format opaque` |
| `resources` | The resources its token was issued with, `--resource` once per resource, or, for a token issued with `--administration`, the [administration API](resources.md#the-administration-api) of the tenant and nothing else. A client given none asks a token for no resource, a `resource` parameter is refused with `invalid_target`, its access tokens are addressed to itself ([resources](resources.md)), and [`client_credentials`](grants/client-credentials.md) and the [JWT bearer grant](grants/jwt-bearer.md) issue it no token |
| `token_exchange` | What its token was issued with, `--exchange-subject-token-type` once per type and `--exchange-for-a-user`. A client given none is not registered for the [token exchange](grants/token-exchange.md), and a client given it registers the grant as well |
| `may_act` | The party its token names with `--may-act`, and none otherwise |
| `require_sender_constrained_tokens` | `true` when its token was issued with `--require-sender-constrained-tokens`. Otherwise `false`: a client that proves neither a certificate nor a key is answered with bearer tokens, unless it registered `tls_client_certificate_bound_access_tokens` or `dpop_bound_access_tokens`, for which a request without a certificate, or without a DPoP proof, is refused |

What a token gives is read when the token is issued, so a token that gives what the provider does not serve, a
shape it does not write for instance, is not issued. A client keeps what its token gave when it replaces its
registration, a client of the administration included, and no answer of the registration endpoints carries it.
The PKCE exemption of the registration policy, `client_registration.exempt_confidential_clients_from_pkce`, is
not set either. The development configuration writes some of these members on the clients it declares, and the
exemption in its registration policy.

## The addresses a client registers

Every URL a client registers, whatever the provider does with it, is held to one rule: an absolute URI, with
no fragment and no credentials, whose host is a name of letters, digits, hyphens and dots or an IP address,
in HTTPS. Plain HTTP is accepted on a loopback host only, `localhost`, a name under `.localhost`, an address
of `127.0.0.0/8` or `[::1]`. Any other scheme is refused, but for the redirect URIs below.

A redirect URI and a post-logout redirect URI may also be of a private-use scheme, which RFC 8252 §7.1 has the
provider offer a native application: `com.example.app:/oauth2redirect/example-provider`. Its scheme is one other
than `http` and `https` whose name holds a period, the reverse of a domain name the application controls (RFC 8252
§8.4, RFC 7595 §3.8); a single slash follows it, since it names no authority (RFC 3986 §3.2); it carries no
fragment, and nothing but what a path and a query admit (RFC 3986 §3.3, §3.4). `myapp:/callback`,
`com.example.app://callback` and `com.example.app:callback` are refused, each with a message naming its
section.

These members depart from it, each for its own reason. `redirect_uris` and `post_logout_redirect_uris` also
take a private-use scheme, below. `initiate_login_uri` is HTTPS on a loopback host too, OIDC Registration §2
giving it no exception. `request_uris` may carry a fragment, which OIDC Core §6.2 gives a meaning, and the URL
is read back without it. `resources` are identifiers and never fetched, so a URN is a resource as an HTTPS URL
is (RFC 8707 §2). `tls_client_auth_san_uri` is no address either: it is the text a certificate is compared
with, and only has to be non-empty.

**A redirect URI matches byte for byte**, a trailing slash or a letter in another case included, and a
registered query is part of what matches. The one exception is the loopback redirection of a native
application (RFC 8252 §7.3), for a public client as for a confidential one: a redirect URI registered in plain
HTTP on `127.0.0.1` or `[::1]` matches the same URI on any port, the scheme, the host, the path and the query
compared byte for byte. A name, `localhost` among them, is held to the exact URI, and the token endpoint
compares the URI the code holds, port included (RFC 6749 §4.1.3). A public client therefore registers the
loopback interface by its address and never by a name: plain HTTP anywhere but on `127.0.0.1` and `[::1]` is
refused for it (RFC 8252 §8.3). A private-use URI matches byte for byte, `com.example.App:/…` being another URI.
The same holds for `post_logout_redirect_uris`.

A private-use URI receives no form, so an answer that would post one there is refused ([response
modes](response-modes.md)). A `pairwise` client sent back there names its sector with a
`sector_identifier_uri` ([pairwise subjects](pairwise-subjects.md#the-sector)), and a person is asked to
consent at every request of a public client sent back there, as on the loopback interface
([consent](consent.md#when-a-person-is-asked)).

## What a registration has to hold

Each rule below is checked where the client is read, and a registration that breaks one is refused with
`invalid_client_metadata`. A registration is refused with `invalid_redirect_uri` instead for a value of
`redirect_uris` or `post_logout_redirect_uris` that the rule of every address or the rules of a private-use
scheme refuse, and for redirect URIs its grants do not call for, or call for and lack; the rule a public
client's loopback addresses follow answers `invalid_client_metadata`, as every other one does.

- The `client_id` is printable ASCII with no space at either end (RFC 6749 appendix A.1), 255 characters at
  most, the identifier every act the client does names it by. A client of `client_credentials` or of the token
  exchange is named where a subject is expected, the `sub` of its own tokens or the `act` of an exchanged one,
  so its identifier holds no space at all (OIDC Core §2).
- The `client_name` is not empty, and neither is any of the `contacts`. The name, the `contacts`, the
  `software_id` and the `software_version` are plain text: valid UTF-8, with no control, format, line or
  paragraph separator character but the zero-width non-joiner and joiner, which Persian and the Indic scripts
  write words with. The provider writes them into its own pages and messages, so nothing in them may break,
  reorder or hide a part of the line they are shown on.
- Every list a client registers holds a hundred values at most, counted before any is read: its redirect
  URIs, its logout redirect URIs, its `request_uris`, its `contacts`, its grants, its response types, its
  resources, its types of authorization detail and the token types of its `token_exchange`. Its `scope`
  names a hundred scopes at most.
- A method that proves a shared secret has one, and any other method has none.
- `jwks` and `jwks_uri` are never both there. One of them is, for `private_key_jwt`,
  `self_signed_tls_client_auth`, a `request_object_signing_alg` naming an algorithm, and any encrypted
  response. An inline `jwks` holds a key every encryption the client registered can be addressed to, and
  that key receives a JWE under it: a key whose curve, point or size the algorithm does not take is refused
  (RFC 7518 §4).
- `tls_client_auth` comes with exactly one of the five certificate values, and every other method with none.
- `tls_client_certificate_bound_access_tokens: true` (RFC 8705 §3.4) is refused while `BEFFROI_MTLS_ORIGIN`
  names no host, no method that reads a certificate being wired then.
- `dpop_bound_access_tokens: true` (RFC 9449 §5.2) is refused to a client whose tokens are bound to its certificate
  (RFC 8705 §3), by `tls_client_certificate_bound_access_tokens` or by a method that authenticates with a
  certificate: a token is bound to one thing, the `cnf` of a token representing a single proof-of-possession key
  (RFC 7800 §3.1).
- The client is registered for at least one grant. `refresh_token` comes with a grant that issues one:
  `authorization_code`, the device code or the backchannel grant.
- A client of `authorization_code` registers at least one redirect URI, and a client of no grant that sends a
  browser back registers none, and no `response_types` either.
- A grant that requires client authentication, `client_credentials`, the JWT bearer grant, the token
  exchange or the backchannel grant, is refused to a public client, which proves nothing.
- The token exchange grant and the `token_exchange` member come together or not at all, and the token types
  it names are ones the provider reads.
- The client does not name its own `client_id` among its `resources`: a token asked for a resource is never
  one addressed to the client (RFC 8707 §2).
- `requires_pkce: false` is refused to a public client.
- `requires_consent: false` is refused to a public client that registers a redirect URI other than HTTPS
  (RFC 8252 §8.6).
- A client with `require_signed_request_object` (RFC 9101 §10.5) does not register
  `request_object_signing_alg: none`, the one value under which an unsigned request object is read.
- `backchannel_logout_session_required` needs a `backchannel_logout_uri`, and
  `frontchannel_logout_session_required` a `frontchannel_logout_uri`.
- An encryption names its `alg`. An `alg` without its `enc` takes `A128CBC-HS256`, the default OIDC
  Registration §2, JARM §3 and RFC 9701 §6 name, when the provider is wired with it, and is refused otherwise:
  the application is not wired with it, so a pair comes together.
- A `pairwise` client has a sector: its `sector_identifier_uri`, its redirect URIs and its
  `initiate_login_uri` all on one host, or the host of a `jwks_uri` whose key it authenticates with
  ([pairwise subjects](pairwise-subjects.md#the-sector)). A redirect URI of a private-use scheme names no
  host: a client that registers one, and whose sector its redirect URIs would name, registers a
  `sector_identifier_uri`.
- Every name is one the provider is wired with: a grant, a method, an algorithm, an access token shape, a
  delivery mode, a kind of subject, a type of authorization detail. The refusal lists the wired names.

## Public and confidential

A client is **public** when it registered `token_endpoint_auth_method: none`: it names itself and proves
nothing, as a native or a browser application cannot keep a secret. Everything else is **confidential**.
What protects the code of a public client is PKCE, which is mandatory for it, and the exact redirect URI.
The difference shows where a rule asks for a client that proves itself: the grants that require client
authentication, `client_credentials`, the JWT bearer grant, the token exchange and the backchannel grant,
are refused to a public client at its registration, the [introspection
endpoint](introspection-and-revocation.md) refuses it, a refresh token reaches it only when it asks for
`offline_access` ([refresh tokens](tokens/refresh-tokens.md)), and a consent counts for it only at an HTTPS
redirect URI ([consent](consent.md#when-a-person-is-asked)). The loopback exception above holds for both.

## Reading what exists

``` bash
bin/console beffroi:client:list
bin/console beffroi:client:show s6Bh3dRkqt3Hm9vBkrnfeR7_xU2ZyQ4lJaN0cP8TwYg
bin/console beffroi:client:delete s6Bh3dRkqt3Hm9vBkrnfeR7_xU2ZyQ4lJaN0cP8TwYg
```

`beffroi:client:list` prints every client of the tenant with its name and its source, `configuration` or
`registration`, and for a registered client when it registered and when it was last used.
`beffroi:client:show` prints the same for one client, and for a registered one the members it registered, the
ones the registration policy of the tenant wrote on it, and the ones the initial access token it registered
with gave it; for a declared one it points at the configuration, which is the whole of what it is. `beffroi:client:delete` deletes a client that registered
itself, and refuses a declared one.

A registered client whose stored registration the reader refuses, a row naming a member this version does not
read or breaking a rule it holds, is answered as no client at all, and the reason is written to the log as an
error.

[:beffroi-arrow-right: Client authentication](client-authentication.md) and [dynamic
registration](dynamic-registration.md)
