---
title: Configuration tree
description: "The tree under `beffroi` the application writes, section by section: what each one decides, the variables a deployment sets it with, and what the image holds."
---

# Configuration tree

The application reads one tree under `beffroi`, its own `config/packages/beffroi.yaml`, and each key at its
root is a section with a class of its own in `src/Configuration/`. The file reads each value a deployment
chooses from an environment variable, which [the configuration](configuration.md) lists, and writes in itself
only what is the same for every deployment of the image, as [what the files
say](configuration.md#what-the-files-say) details. A deployment of the image writes no part of the tree: it
sets the variables.

Two sections are required, `tenant` and `keys`. Every other one has defaults, and a capability is served with
the values the image holds or not served at all: `.env` leaves `BEFFROI_REGISTRATION_MODE` empty, so the
tenant of the image has no registration endpoint, in its discovery document as on the wire, until a deployment
names a mode. This page goes through the sections in the order of the tree, its examples writing each section
as the application's file writes it and its prose naming the variables; [the
reference](../reference/configuration.md) lists every option with its variable, its value in the image, its
type and its bounds.

The two required sections name the issuer and the key management client the private keys are sealed with,
`op`, and the file reads the issuer and the master key from the environment:

``` yaml title="config/packages/beffroi.yaml"
beffroi:
    tenant:
        issuer: '%env(BEFFROI_ISSUER)%'
    keys:
        kms: op
        key_id: '%env(BEFFROI_KMS_KEY_ID)%'
```

## The sections

| Section | What it decides | In the image |
|---|---|---|
| [`tenant`](#tenant) | The issuer, the name and the look of the tenant, the claims its people change, its `acr` vocabulary, the scopes of its APIs, the groups that administer it and its administration API, and what the enrolment of its passkeys asks | Required. `BEFFROI_ISSUER`, `BEFFROI_TENANT_SLUG` and the `BEFFROI_TENANT_*` variables |
| [`directories`](#directories) | The directory that pushes the persons and the groups of the tenant by SCIM, and the domains it answers for | `BEFFROI_DIRECTORIES`, `{}`: none |
| [`keys`](#keys) | The client that seals the keys, where they are kept, what binds the data keys, and how keys rotate | Required. `op` and `var/keys` written in the file, `BEFFROI_KMS_KEY_ID`, `BEFFROI_DATA_KEY_SECRETS` and three variables of rotation |
| [`webauthn`](#webauthn) | Where the FIDO metadata are kept | `var/webauthn` written in the file, no variable |
| [`mutual_tls`](#mutual_tls) | The host that asks a client for its certificate, and the authorities whose certificates `tls_client_auth` accepts | `BEFFROI_MTLS_ORIGIN`, empty: no mutual TLS; `BEFFROI_MTLS_CERTIFICATE_AUTHORITIES`, `[]` |
| [`tokens`](#tokens) | How long everything the provider issues stands | Eleven variables, short lifetimes |
| [`load`](#load) | The request budget of an address and of a client | Four `BEFFROI_LOAD_*` variables: 2400 and 1200 a minute |
| [`confirmation`](#confirmation) | How many confirmations of an address go out for a person and to an address | Three `BEFFROI_CONFIRMATION_SENDS_*` variables: 5 and 10 a day |
| [`administrator`](#administrator) | How many persons the administration API delivers to one administrator | Two `BEFFROI_ADMINISTRATOR_PERSONS_*` variables: 600 an hour |
| [`journal`](#journal) | How long an act is kept | `BEFFROI_JOURNAL_RETENTION`: 180 days |
| [`history`](#history) | How long a change of a claim is kept | `BEFFROI_HISTORY_RETENTION`: 180 days |
| [`geoip`](#geoip) | The databases that place an address, and the key they are downloaded under | `GEOIP_LICENSE_KEY`, empty: an address, no place |
| [`passwords`](#passwords) | The list of compromised passwords a new one is compared with | `BEFFROI_BREACHED_PASSWORDS_ENDPOINT`, empty: no list asked |
| [`interaction`](#interaction) | How the `login_hint` of an authorization request is read | `BEFFROI_INTERACTION_LOGIN_HINT`: as a `sub` |
| [`locales`](#locales) | The languages the pages and the messages are served in | `BEFFROI_LOCALES`, `[]`: every language the application ships |
| [`back_channel_logout`](#back_channel_logout) | How long a notification to a third party is tried, a notice of a change to the credentials aside | Five `BEFFROI_BACK_CHANNEL_LOGOUT_*` variables: six retries, 235 seconds in all |
| [`backchannel_authentication`](#backchannel_authentication) | How the `login_hint` of a backchannel request is read, and how long a call to a client may take | `BEFFROI_BACKCHANNEL_AUTHENTICATION_LOGIN_HINT`: as a `sub`; `BEFFROI_CLIENT_NOTIFICATION_TIMEOUT`: 3 seconds |
| [`web_push`](#web_push) | Whether the provider reaches people through their browsers | `BEFFROI_WEB_PUSH_SUBJECT`: on, with the contact of the development stack |
| [`mail`](#mail) | Whether the provider writes to people at the address marked verified | `BEFFROI_MAIL_DSN` and `BEFFROI_MAIL_SENDER`, empty: no mail |
| [`sms`](#sms) | Whether the provider texts people at the number marked verified | `BEFFROI_SMS_DSN`, empty: no text |
| [`notices`](#notices) | How long a notice of a change to the credentials of an account is tried | Four `BEFFROI_NOTICE_*` variables: thirty retries, about 25 hours in all |
| [`client_authentication`](#client_authentication) | What a client assertion and a published key set are held to | `BEFFROI_CLIENT_ASSERTION_*` and `BEFFROI_JWKS_URI_*` |
| [`request_objects`](#request_objects) | What a request object and its `request_uri` are held to | `BEFFROI_REQUEST_OBJECT_*` |
| [`dpop`](#dpop) | What a proof of possession is held to | `BEFFROI_DPOP_*`: no nonce asked |
| [`trusted_issuers`](#trusted_issuers) | The issuers of the JWT bearer grant | `BEFFROI_TRUSTED_ISSUERS`, `{}`. The grant issues a token only to a client its initial access token gave a resource |
| [`clients`](#clients) | The clients a file of the application declares | Empty, no variable: a client registers itself |
| [`self_client`](#self_client) | The application as a client of its own provider | Not written, no variable: the application is no client |
| [`client_registration`](#client_registration) | Whether and how a client registers itself | `BEFFROI_REGISTRATION_*`, an empty mode: no registration endpoint |
| [`outbound`](#outbound) | The networks of the deployment a request whose URL a third party chose may reach | `BEFFROI_OUTBOUND_REACHABLE_PRIVATE_NETWORKS`, `[]`: none |
| [`saml`](#saml) | The SAML roles of the tenant, the peers of each and the SAML keys | `BEFFROI_SAML_*`: an identity provider, no peer |
| [`scim`](#scim) | Whether the tenant serves the endpoints of SCIM under `/scim/v2` | `BEFFROI_SCIM`, `false`: off |

## When a mistake is caught

**When the container is compiled**, which for the image is when the image is built. The tree is checked
there: an unknown key at any level, a value of the wrong type, a number written outside its bounds, a required
option missing, a value outside its list, the rules the tree reads between options, and the name of the key
management client. What it checks of the image is the application's file, once: every value a deployment
chooses is a variable, which stands for a value only once a process runs.

**When the container builds the service a value reaches.** A value a variable carries is held then to the
bounds the tree sets for its option and to the rules between options, a sliding refresh lifetime longer than
the absolute one, a SAML `cache_duration` that is not shorter than the SAML staging delay; a list a variable
carries is held to the rules of the tree as a list written in the file is. The first request or command that
needs a value refuses it out of bounds, an age of a key, `keys.age`, below a second among them, and the timed
step of the key lifecycle refuses besides an age that is not longer than the retirement window of its use, when
it comes to stage a successor. A change of variable asks for a restart of the processes, not for a new image.

**When the provider first reads a declaration.** What only the wiring can answer is checked against the
wiring, the first time the provider builds the object: the tenant, the scopes of its APIs, each trusted
issuer, each authority of software statements, the default scope of registrations, and each SAML peer, the
claims it names included. A refusal names the option and, where the wiring decides, the names it is wired
with, so a misspelt algorithm is answered with the algorithms that exist. What reads a declaration first is
what meets its refusal:

- the start of the server, which runs `beffroi:tenant:synchronize`, builds the tenant;
- the discovery document, `/.well-known/openid-configuration` under the issuer, builds the rest once the
  tenant is synchronized: the scopes the tenant hands out, the trusted issuers, and the policy of
  registration, its authorities of software statements and its default scope included, which no `beffroi:`
  command builds;
- `bin/console beffroi:saml:service-provider:refresh` and `bin/console beffroi:saml:identity-provider:refresh`
  build the peers of each SAML role, as the hourly refresh of their metadata does.

A deployment that starts its server, reads the discovery document and refreshes the metadata
of its SAML peers has met every one of these refusals before a client asks anything. Otherwise the first
request that needs the object meets it, and the policy of registration is also built by the timed step that
removes the clients nobody uses.

**No option does it wrong.** The tree holds no `insecure_*` key and no compatibility switch. An exception a
specification admits is named and bounded: `requires_pkce: false` exempts one confidential client, and is
refused for a public one. It is a member of the deployment, which no client of the image carries: [what the
image does not set](../../developers/oidc/clients.md#what-the-image-does-not-set). [Secure by
default](../../the-project/secure-by-default.md) is the rule.

## What the tree writes for the other bundles

When the container is built, `App\DependencyInjection\BeffroiExtension` prepends its part to the configuration
of the extensions the provider works with, and only of those the kernel registers. A prepended configuration
is merged first, so a key a file of the application writes itself is the one that stands: the suite of the
application writes the transports again, every lane on `sync://`, and the files the image carries write none
of these keys but the directory of the migrations, which `config/packages/doctrine_migrations.yaml` names the
same way.

| Extension | What the tree adds |
|---|---|
| `doctrine` | The DBAL types of the application, and three XML mappings, `BeffroiCore`, `BeffroiOidc` and `BeffroiSaml`, for the model of the three packages, read from `config/beffroi/doctrine/core`, `config/beffroi/doctrine/oidc` and `config/beffroi/doctrine/saml`. The types that seal a column are registered when the kernel boots |
| `doctrine_migrations` | The directory of the migrations, `migrations/`, under the namespace `DoctrineMigrations` |
| `security` | The password hasher of `App\Security\SecurityUser`, which is `App\Security\CorePasswordHasher`, the hasher of the core |
| `rate_limiter` | Four limiters. `beffroi_code_attempts`, `beffroi_password_attempts` and `beffroi_password_change_attempts`: five attempts per person in a sliding window of one minute, counted under the lock factory `lock.factory`. `beffroi_archive_requests`: five requests for an archive per person in a sliding window of one hour |
| `framework` | Eight cache pools on `cache.app`: `beffroi.client_keys`, `beffroi.issuer_keys`, `beffroi.client_assertions`, `beffroi.issuer_assertions`, `beffroi.software_statements`, `beffroi.request_objects`, `beffroi.dpop` and `beffroi.load` |
| `messenger` | The three buses, their middleware, the routing of every message, the serializer that seals a body, and the transports: the four lanes on `BEFFROI_MESSENGER_DSN`, a queue of the database per lane unless it names another, and two queues of the database whatever it names: the raises of a version, `version_raises`, and the failure transport |
| `scheduler` | `use_messenger_routing: true`, so that the recurring messages of the provider are routed by their class like every other message |

The kernel registers the extension itself: `App\Kernel` uses `App\DependencyInjection\BeffroiKernelTrait`,
which adds the extension and its compiler passes when the container is built, and, when the kernel boots,
hands the DBAL types that read the wiring back what the deployment is wired with and registers the types that
seal a column.

[:beffroi-arrow-right: Persistence](persistence.md) &nbsp; [:beffroi-arrow-right: Messenger](messenger.md)

## `tenant`

Who the provider is, and required. `issuer` is the identifier every token carries as `iss` and the URL every
endpoint is served under: the application imports its routes at the root, so its issuer is an origin with no
path, which the provider checks when it builds the tenant, at `beffroi:tenant:synchronize` and at every
request that reads it. `slug` names the tenant for good: its identifier is derived from it, and renaming it is
creating another tenant. `name` and `look` are what the pages show of the tenant, `self_served_claims` what
its people may change of themselves, `authentication_classes` the `acr` it answers with, and `scopes` the
scopes of the APIs it protects, which a client that registers itself may register beside `openid`, the scopes
of the claims and `offline_access`. `administrators` names the groups whose members [administer the
tenant](../../administrators/people/groups.md#who-administers-the-tenant), and `administration_resource` the identifier of its
[administration API](../../developers/oidc/resources.md#the-administration-api). The four `passkey_*` options say what the
enrolment of a passkey asks of its authenticator, as
[passkeys](../../administrators/people/credentials/passkeys.md#what-the-enrolment-asks) says.

``` yaml title="config/packages/beffroi.yaml"
beffroi:
    tenant:
        issuer: '%env(BEFFROI_ISSUER)%'
        slug: '%env(BEFFROI_TENANT_SLUG)%'
        name: '%env(default::BEFFROI_TENANT_NAME)%'
        look:
            logo_uri: '%env(default:app.tenant_logo_uri:BEFFROI_TENANT_LOGO_URI)%'
            primary_color: '%env(default::BEFFROI_TENANT_PRIMARY_COLOR)%'
            primary_content_color: '%env(default::BEFFROI_TENANT_PRIMARY_CONTENT_COLOR)%'
        self_served_claims: '%env(json:BEFFROI_TENANT_SELF_SERVED_CLAIMS)%'
        authentication_classes: '%env(json:BEFFROI_TENANT_AUTHENTICATION_CLASSES)%'
        scopes: '%env(json:BEFFROI_TENANT_SCOPES)%'
        administrators: '%env(json:BEFFROI_TENANT_ADMINISTRATORS)%'
        administration_resource: '%env(default::BEFFROI_TENANT_ADMINISTRATION_RESOURCE)%'
        passkey_attestation: '%env(BEFFROI_TENANT_PASSKEY_ATTESTATION)%'
        passkey_attestation_roots: '%env(json:BEFFROI_TENANT_PASSKEY_ATTESTATION_ROOTS)%'
        passkey_attestation_own_roots: '%env(json:BEFFROI_TENANT_PASSKEY_ATTESTATION_OWN_ROOTS)%'
        passkey_compromised_models: '%env(json:BEFFROI_TENANT_PASSKEY_COMPROMISED_MODELS)%'
```

`default::` makes an empty variable no value at all: an empty `BEFFROI_TENANT_NAME` names the tenant after the
host of the issuer, an empty colour is no colour, and an empty `BEFFROI_TENANT_ADMINISTRATION_RESOURCE` is no
administration API, which reserves nothing. An empty `BEFFROI_TENANT_LOGO_URI` is the parameter
`app.tenant_logo_uri` of the file, the placeholder mark the image serves at `/tenant-logo.svg` under the
issuer. The seven lists are JSON documents: `.env` opens the fourteen claims the application wires to the
people of the tenant, names no `acr` class, which is the default policy, no scope of an API, no group of
administrators, and no root and no model under alert beside `BEFFROI_TENANT_PASSKEY_ATTESTATION=none`.

The logo is loaded by the browser of the visitor, under the `Content-Security-Policy` the application sends.
Every page that reads the tenant adds the origin of the logo to the `img-src` of that policy, so a logo served
from another origin than the pages is named in no file of the application. Its host answers
`Cross-Origin-Resource-Policy: cross-origin`, which every page but those of `/authorize`, `/login`,
`/consent`, `/logout`, `/device` and `/initiate-login`, served under `Cross-Origin-Embedder-Policy:
require-corp`, asks of an image from another origin.

The row of the tenant follows the variables through `beffroi:tenant:synchronize`, which the server of the image
runs every time it starts and which refuses another issuer than the one the row was written with: [the
tenant](configuration.md#the-tenant) says which values it writes there.

[:beffroi-arrow-right: Tenants](../tenant/tenants.md)

## `directories`

The directory that pushes the persons and the groups of the tenant by SCIM, one at most, keyed by the name a
person reads beside what it holds of them, with the e-mail domains it answers for. The file reads it as a JSON
document:

``` yaml title="config/packages/beffroi.yaml"
beffroi:
    directories: '%env(json:BEFFROI_DIRECTORIES)%'
```

`.env` declares none, `{}`. The name is the identity of the directory, which each person it creates names as
their source, so a deployment names it once. A second directory, a blank name, a directory without a domain or
a domain that is no name of the DNS is refused when the service that reads the declaration is built, and no service of the image reads it
yet, the writes of a directory not being built.

[:beffroi-arrow-right: The directory of the tenant](../scim/directories.md)

## `keys`

Where the keys of the tenant are sealed and kept, and required. The tree builds no key management client:
`kms` names a client of `key_management.clients`, which the application declares in
`config/packages/key_management.yaml`, and `key_id` names the key of that client the keys are sealed under,
`{tenant}` standing for the slug. The application names `op`, the client it builds from `BEFFROI_KMS_DSN`, and
reads the key from `BEFFROI_KMS_KEY_ID`, `beffroi-{tenant}` for instance. `.env` leaves both variables empty,
so every deployment names them.

``` yaml title="config/packages/beffroi.yaml"
beffroi:
    keys:
        kms: op
        key_id: '%env(BEFFROI_KMS_KEY_ID)%'
        data_key_secrets: '%env(default:app.data_key_secrets:json:beffroi_secret:BEFFROI_DATA_KEY_SECRETS)%'
        storage: '%kernel.project_dir%/var/keys'
        jwks_max_age: '%env(int:BEFFROI_JWKS_MAX_AGE)%'
        staging_delay: '%env(BEFFROI_KEY_STAGING_DELAY)%'
        age: '%env(int:BEFFROI_KEY_AGE)%'
```

`storage` is the directory of the sealed key files and of the pairwise salt of the tenant, sealed the same
way, which the file writes and no variable moves. The salt is drawn on first use and never again, and every
pairwise subject of the tenant is computed from it, so the directory is part of what a deployment backs up. It
also holds the last signed head of each chain of the records of the tenant, under `<slug>/chains/`.

`data_key_secrets` lists the secrets every data key of personal data is bound to its row under, which the
database does not hold. `BEFFROI_DATA_KEY_SECRETS` carries them as a JSON list, or the file
`BEFFROI_DATA_KEY_SECRETS_FILE` names ([a secret in a file](configuration.md#a-secret-in-a-file)), and while
neither is set, as in `.env`, the secret of the kernel, `APP_SECRET`, binds them alone. The first binds a new
key and a key bound under any of them opens, so a secret is replaced by writing the new one first, as [personal
data](../tenant/personal-data.md#rotating-the-secret-that-binds-them) says.

The three other options time the rotation of every key but the SAML keys, which [`saml`](#saml) times. A
relying party keeps the JWK Set for `jwks_max_age`, `BEFFROI_JWKS_MAX_AGE`, five minutes in `.env`. A new key
is published for `staging_delay` before it signs, and `.env` leaves `BEFFROI_KEY_STAGING_DELAY` empty, which
makes it `jwks_max_age` plus the sixty seconds after which Symfony's `oidc_login` reads the set again for a
`kid` it does not hold. A key works for `age`, `BEFFROI_KEY_AGE`, ninety days in `.env`, before the timed step
stages a successor behind it, which is inside the one to three years NIST SP 800-57 Part 1 Rev. 5 §5.3.6 gives
a private signature key.

[:beffroi-arrow-right: Key management](key-management.md) and [keys](../tenant/keys.md)

## `webauthn`

Where the FIDO metadata a passkey's attestation is checked against are kept: what
`beffroi:webauthn:mds-refresh` downloads and `beffroi:webauthn:mds-import` stores. The file writes
`var/webauthn` of the application, and no variable moves it. A passkey enrols while it is empty.

[:beffroi-arrow-right: Passkeys](../../administrators/people/credentials/passkeys.md)

## `mutual_tls`

For a deployment whose clients authenticate with a certificate or bind their tokens to one (RFC 8705), on a host
whose TLS listener asks for one. Named, the discovery document announces six endpoints again under that host, in
`mtls_endpoint_aliases`. The file reads the origin from `BEFFROI_MTLS_ORIGIN`, as `https://mtls.op.example.com`,
and `.env` leaves it empty: the provider then serves no mutual TLS, so no alias is announced, `tls_client_auth`
and `self_signed_tls_client_auth` are neither announced nor registered, and no token is bound to a certificate.
A deployment whose listener writes the certificate in `SSL_CLIENT_CERT` on the host of the issuer itself, which
the site of `SERVER_NAME` never does, names that host.

``` yaml title="config/packages/beffroi.yaml"
beffroi:
    mutual_tls:
        origin: '%env(BEFFROI_MTLS_ORIGIN)%'
        certificate_authorities: '%env(json:BEFFROI_MTLS_CERTIFICATE_AUTHORITIES)%'
```

The listener asks for a certificate and judges none: it hands the provider the leaf alone. `tls_client_auth`
(RFC 8705 §2.1) is therefore validated by the provider, against the authorities `certificate_authorities` names,
a JSON list of PEM certificates in `BEFFROI_MTLS_CERTIFICATE_AUTHORITIES`, each the authority that signs the
client certificates itself. `.env` names none, and `tls_client_auth` is then neither announced nor registered,
while `self_signed_tls_client_auth` and the tokens bound to a certificate follow `origin` alone.

[:beffroi-arrow-right: Mutual TLS](../../developers/oidc/sender-constrained/mutual-tls.md)

## `tokens`

How long the codes, requests and tokens the provider issues stand, in seconds, each read from a variable [the
configuration](configuration.md#keys-and-lifetimes) lists, `BEFFROI_ACCESS_TOKEN_TTL` for an access token for
instance. `.env` keeps every lifetime short: a minute for an authorization code and a pushed request, ten
minutes for an access token and an ID token, thirty days of sliding life and ninety in all for a refresh
token. The tree bounds them: an authorization code and a `request_uri` live ten minutes at most (RFC 6749
§4.1.2, RFC 9126 §2.2), a device code thirty minutes, a backchannel request an hour, an interval between two
polls thirty seconds, and a refresh token never slides past the absolute lifetime of its family.

The lifetimes of what a key signs are also how long that key stays published once another key takes over from
it, so that a token still in use verifies: ten minutes for a signing key with the values of `.env`. A longer
`BEFFROI_ACCESS_TOKEN_TTL` keeps a retiring key in the JWK Set for longer. A rotation for a compromise retires
it at once instead ([a compromised key](operating.md#a-compromised-key)).

[:beffroi-arrow-right: Tokens](../../developers/oidc/tokens/index.md)

## `load`

Every request is counted against two budgets, and the section sets their numbers, never whether they exist.
The first counts the address of the client, an IPv6 address by its /64, on every route of the three planes and
before anything is verified; the second counts a client of a tenant once it has authenticated. A request over a budget is answered `429`
with a `Retry-After` header. The file reads the four numbers from `BEFFROI_LOAD_ORIGIN_LIMIT`,
`BEFFROI_LOAD_ORIGIN_INTERVAL`, `BEFFROI_LOAD_CLIENT_LIMIT` and `BEFFROI_LOAD_CLIENT_INTERVAL`, which `.env`
sets to 2400 requests a minute from an address and 1200 from a client.

The address is the one Symfony reads behind the trusted proxies, so a deployment behind a load balancer names
the balancer in `SYMFONY_TRUSTED_PROXIES`, or every request counts against the address of the balancer. The
counts live in the `beffroi.load` cache pool, on `cache.app`, so two containers count together when they share
its directory ([what the processes share](deployment.md#what-the-processes-share)). A number too low on
`/token` or on `/jwks` refuses the deployment's own clients, so a deployment sets them from what its own
clients send.

## `confirmation`

How many confirmations of an address, a code and a link sent by mail or by SMS to an address nobody verified
yet, go out in a window. Each is a mail or a text the deployment pays for, so two budgets count them, whose
numbers the section sets and never whether they exist: one for the person who asks, by tenant, and one for the
address they go to, whatever the tenant, which takes more than a person so that one person never spends it
alone. Past either, nothing is sent, the page says so, and the refusal is an act of the person.

``` yaml title="config/packages/beffroi.yaml"
beffroi:
    confirmation:
        sends:
            person_limit: '%env(int:BEFFROI_CONFIRMATION_SENDS_PERSON_LIMIT)%'
            address_limit: '%env(int:BEFFROI_CONFIRMATION_SENDS_ADDRESS_LIMIT)%'
            interval: '%env(int:BEFFROI_CONFIRMATION_SENDS_INTERVAL)%'
```

`.env` sends five confirmations a day for a person and ten to an address. An address is counted whatever its
case and the spaces, dots, hyphens and brackets a person writes in a number, under a keyed hash the store never
holds in clear.

## `administrator`

How many persons the administration API delivers to one administrator of the tenant in a window, a budget that
always exists and whose numbers the section sets. A person read, their sessions, their journal or their consents
count one, a page of the members of a group one per member, and an answer that changes a person and gives them
back one. A read past it delivers nobody and is answered `429` with `Retry-After`, and the refusal is an act of
the administrator.

``` yaml title="config/packages/beffroi.yaml"
beffroi:
    administrator:
        persons:
            limit: '%env(int:BEFFROI_ADMINISTRATOR_PERSONS_LIMIT)%'
            interval: '%env(int:BEFFROI_ADMINISTRATOR_PERSONS_INTERVAL)%'
```

`.env` delivers 600 persons an hour, twelve pages of fifty members or a hundred and fifty persons read whole. The
limit is a hundred at least, the largest page of members.

[:beffroi-arrow-right: The administration API](../../developers/oidc/resources.md#the-administration-api)

## `journal`

How long an act of the journal is kept before the timed step forgets it: `BEFFROI_JOURNAL_RETENTION` days, 180
in `.env`. What a client was given of a person in an act is forgotten with that act. Nothing turns the journal
on or off.

## `history`

How long a change a person made to their claims is kept before the timed step forgets it:
`BEFFROI_HISTORY_RETENTION` days, 180 in `.env`, the retention of the journal too, a change and the act that
announced it being two halves of one answer.

## `geoip`

Where the GeoLite2 databases that place the address of a request are kept, and the licence key of the MaxMind
account they are downloaded under. MaxMind publishes them under its own licence, so nothing is shipped, and a
deployment that names no key downloads nothing: every flow is served, and a provenance says an address and no
place.

``` yaml title="config/packages/beffroi.yaml"
beffroi:
    geoip:
        storage: '%kernel.project_dir%/var/geoip'
        license_key: '%env(beffroi_secret:GEOIP_LICENSE_KEY)%'
```

`.env` leaves `GEOIP_LICENSE_KEY` empty. Once a deployment names its key, in the variable or in the file
`GEOIP_LICENSE_KEY_FILE` names, a weekly timed step downloads the databases, and `bin/console
beffroi:geoip:refresh` does it at once. A download stops at 512 MiB, and so does the database it unpacks.

## `passwords`

The list of compromised passwords a password is compared with before it is written (NIST SP 800-63B
§3.1.1.2). How long a password has to be and how hard it is to guess are rules of the core, and no option
lowers them.

``` yaml title="config/packages/beffroi.yaml"
beffroi:
    passwords:
        breached:
            endpoint: '%env(BEFFROI_BREACHED_PASSWORDS_ENDPOINT)%'
            timeout: '%env(float:BEFFROI_BREACHED_PASSWORDS_TIMEOUT)%'
```

`BEFFROI_BREACHED_PASSWORDS_ENDPOINT` names the list, `https://api.pwnedpasswords.com/range/` for Pwned
Passwords, and `.env` leaves it empty: no list is asked and nothing of a password leaves the deployment.
Named, the endpoint receives the first five hexadecimal characters of the SHA-1 of a password, and the rest is
compared locally. A password the list counts is refused, and so is one the list could not be asked about
within `BEFFROI_BREACHED_PASSWORDS_TIMEOUT`, two seconds in `.env`. A password already set is looked up again
after a login that used it, on the asynchronous lane, once its last answer is thirty days old.

[:beffroi-arrow-right: Passwords](../../administrators/people/credentials/passwords.md)

## `interaction`

How the `login_hint` of an authorization request is read (OIDC Core §3.1.2.1), which
`BEFFROI_INTERACTION_LOGIN_HINT` names: `sub`, the subject the provider issued to that client, as in `.env`;
`username`, the name a person signs in with; or `none`, which leaves the hint to a class tagged
`beffroi.oidc.login_hint`, and the application tags none, so the image then reads no hint. It is read one way
and never searched. Under `username`, the login page offers the hint as the client sent it, whether an account
holds it or not. Under `sub`, it offers the username of the person the hint names, and only when the client
would be told who she is without asking her: a client registered with `requires_consent: false`, or one she gave
a consent still in force, and a public one only on a request that comes back to an `https` redirect URI
(RFC 8252 §8.6). Otherwise it offers nothing, as for a hint that names nobody.

[:beffroi-arrow-right: Interactions](../../developers/oidc/interactions.md)

## `locales`

The languages the pages and the messages are served in, which `BEFFROI_LOCALES` names as a JSON list, among
those the application has a catalogue for, `framework.default_locale` among them. `[]`, as in `.env`, serves
every language the application ships. A language without a catalogue is refused, naming those there are,
and so is a list that leaves out the default locale. The discovery document announces them in
`ui_locales_supported`.

[:beffroi-arrow-right: Translations](translations.md)

## `back_channel_logout`

How a logout token is posted to a client that registered a `backchannel_logout_uri` (Back-Channel Logout 1.0 §2.5),
which five variables time, `BEFFROI_BACK_CHANNEL_LOGOUT_TIMEOUT` and the four of its retries: with the values of
`.env`, five seconds an attempt, then six retries, two seconds after the first failure and three times longer each
time, a minute at most. The retry schedule is the one of every notification the provider carries to a third party,
on the `async_notifications` transport of the application: the logout tokens, the notifications of the backchannel
authentication flow, the pushes, mails and texts that tell a person a request waits for them, and the
confirmations of an address. A notice of a change to the credentials of an account is the one message of that
transport on a schedule of its own, [`notices`](#notices).

The schedule is also the `exp` of a logout token, 235 seconds with the values of `.env`, and a retiring
signing key stays published that long at least, so that the provider stops trying when what it sends stops
being verifiable. The transport retries with that very schedule, and `bin/console beffroi:doctor` says whether
the transport a logout token is sent to does.

[:beffroi-arrow-right: Logout](../../developers/oidc/logout.md) and [Messenger](messenger.md)

## `backchannel_authentication`

How the `login_hint` of a backchannel authentication request is read (CIBA Core §7.1), which
`BEFFROI_BACKCHANNEL_AUTHENTICATION_LOGIN_HINT` names under the three readings of `interaction`, `sub` in
`.env`, and how long one call to a client in `ping` mode may take, `BEFFROI_CLIENT_NOTIFICATION_TIMEOUT`,
three seconds in `.env`. `none` leaves the hint to a class tagged `beffroi.oidc.ciba_user_hint`, and the one
the application tags reads the `id_token_hint` instead. Nothing here opens the flow: a client takes part in it
by registering its grant and a delivery mode.

[:beffroi-arrow-right: Backchannel authentication](../../developers/oidc/grants/backchannel-authentication.md)

## `web_push`

Whether the provider reaches people through the push services of their browsers (RFC 8030). Naming a
`subject` turns it on: a `mailto:` or `https:` URI at which a push service can reach the operator (RFC 8292
§2.1). Its services and routes are always wired, and the file reads the subject from
`BEFFROI_WEB_PUSH_SUBJECT`, which `default::` makes no subject at all when it is empty: web push then serves
nothing, no push leaves the deployment, and the page where a browser would subscribe says so.

``` yaml title="config/packages/beffroi.yaml"
beffroi:
    web_push:
        subject: '%env(default::BEFFROI_WEB_PUSH_SUBJECT)%'
        timeout: '%env(float:BEFFROI_WEB_PUSH_TIMEOUT)%'
```

`.env` names the contact of the development stack, `mailto:operator@op.localhost`, so web push is on in the
image: a deployment names its own contact, or empties the variable to turn it off. The push is signed with the
application server key of the tenant, drawn like every other key of the tenant:

``` bash
bin/console beffroi:keys:generate --algorithm=VAPID
```

[:beffroi-arrow-right: Web push](web-push.md)

## `mail`

Whether the provider writes to people, at the email address marked verified and at no other, through a
transport of `symfony/mailer`. Naming a `dsn` turns it on, and the file reads it from `BEFFROI_MAIL_DSN`, or from
the file `BEFFROI_MAIL_DSN_FILE` names, which `default::` makes no DSN at all when it is empty: no mail then leaves
the deployment. A mail is written from
the `sender`, `BEFFROI_MAIL_SENDER`, an address alone or behind a name.

``` yaml title="config/packages/beffroi.yaml"
beffroi:
    mail:
        dsn: '%env(default::beffroi_secret:BEFFROI_MAIL_DSN)%'
        sender: '%env(default::BEFFROI_MAIL_SENDER)%'
```

`.env` names neither, so the image writes no mail until a deployment names both. The transport is built by the
factory of `symfony/mailer` at the first mail, and a mail leaves the image through SMTP, `smtp://` or `smtps://`.
The component reads `sendmail://` and `native://` as well, which need a `sendmail` binary the image does not carry,
and `null://null`, which drops the mail and counts the person reached; the scheme of a bridge needs that bridge
installed, and the image installs no bridge of `symfony/mailer`. A DSN no installed factory reads, or a DSN without
a sender, writes no mail and leaves the other channels to serve, the log saying why at each mail.

The relay keeps the links of a mail as the provider wrote them: click tracking is off for the domain a mail is sent
from. A relay that tracks clicks replaces every link with a redirect of its own, and the person no longer reads the
address of the provider on the page where they answer. At Sweego it is "Email click-through tracking", set for each
domain in the management of the domains, and no header of a message turns it off.

[:beffroi-arrow-right: Reaching the person of a backchannel request](../../developers/oidc/grants/backchannel-authentication.md#reaching-the-person)

## `sms`

Whether the provider texts people, at the phone number marked verified and at no other, through a texter transport
of `symfony/notifier`. Naming a `dsn` turns it on, and the file reads it from `BEFFROI_SMS_DSN`, or from the file
`BEFFROI_SMS_DSN_FILE` names, which `default::` makes no DSN at all when it is empty: no text then leaves the
deployment. The DSN names the scheme of a bridge of
`symfony/notifier`, with the number or the name a text is sent from among its options.

``` yaml title="config/packages/beffroi.yaml"
beffroi:
    sms:
        dsn: '%env(default::beffroi_secret:BEFFROI_SMS_DSN)%'
```

`.env` names none. The image installs one bridge of `symfony/notifier`, that of Sweego (`symfony/sweego-notifier`),
so a deployment of the image texts through Sweego:

``` dotenv
BEFFROI_SMS_DSN=sweego://API_KEY@default?region=FR&campaign_type=transac&shorten_urls=false
```

The bridge requires `region`, the country of the numbers as an ISO 3166-1 alpha-2 code, and `campaign_type`, such as
`transac`. `shorten_urls=false` keeps the links of a text as the provider wrote them: without it, Sweego replaces
each one with a shortened link, and the person no longer reads the address of the provider on the page where they
answer. A DSN no installed factory reads sends nothing, the log saying why at each text, and `null://null`, which `symfony/notifier` reads
itself, drops the text and counts the person reached.

[:beffroi-arrow-right: Reaching the person of a backchannel request](../../developers/oidc/grants/backchannel-authentication.md#reaching-the-person)

## `notices`

How long a notice of a change to the credentials of an account comes back to a channel that did not take it, a
mail server or an SMS provider that is down for hours. Whatever its channel, push, mail or text, such a notice is
the one message of the `async_notifications` transport that is not retried on the schedule of
[`back_channel_logout`](#back_channel_logout), which stops within minutes, but on this one, which the file reads
from four variables:

``` yaml title="config/packages/beffroi.yaml"
beffroi:
    notices:
        retries: '%env(int:BEFFROI_NOTICE_RETRIES)%'
        retry_delay: '%env(int:BEFFROI_NOTICE_RETRY_DELAY)%'
        retry_multiplier: '%env(int:BEFFROI_NOTICE_RETRY_MULTIPLIER)%'
        retry_max_delay: '%env(int:BEFFROI_NOTICE_RETRY_MAX_DELAY)%'
```

With the values of `.env`, thirty returns, a minute after the first failure and twice longer each time, an hour
at most: 31 attempts over 25 hours. Once they are spent, the notice not delivered is an act of the person.

[:beffroi-arrow-right: Messenger](messenger.md)

## `client_authentication`

What a client assertion is held to (RFC 7523 §3), how far ahead its `exp` may be and how much clock it is
allowed, and what one read of a `jwks_uri` may cost: its timeout, its size, how long its keys are kept, and how
long one read waits after the one before, which follows a read that failed or a `kid` the kept set does not hold.
The bounds of a read are those of every published key set the provider reads, the clients' and the trusted
issuers'. The file reads them from
`BEFFROI_CLIENT_ASSERTION_MAX_LIFETIME`, `BEFFROI_CLIENT_ASSERTION_LEEWAY` and the four `BEFFROI_JWKS_URI_*`
variables. Which methods a client may authenticate with is the wiring and its registration, and nothing of
this section.

[:beffroi-arrow-right: Client authentication](../../developers/oidc/client-authentication.md)

## `request_objects`

What a request object is held to (RFC 9101 §4), how long it may stand and how much clock it is allowed, and
what one read of a `request_uri` may cost while the browser of a person waits on it, which the file reads from
the four `BEFFROI_REQUEST_OBJECT_*` variables. Which algorithm verifies an object is the registration of the
client.

[:beffroi-arrow-right: Request objects](../../developers/oidc/request-objects.md)

## `dpop`

What a proof of possession is held to (RFC 9449): its age, the clock allowed, and whether it carries a nonce of
the provider (RFC 9449 §8). A client that sends no proof is not concerned.

``` yaml title="config/packages/beffroi.yaml"
beffroi:
    dpop:
        proof_max_age: '%env(int:BEFFROI_DPOP_PROOF_MAX_AGE)%'
        leeway: '%env(int:BEFFROI_DPOP_LEEWAY)%'
        nonce:
            required: '%env(bool:BEFFROI_DPOP_NONCE_REQUIRED)%'
            ttl: '%env(int:BEFFROI_DPOP_NONCE_TTL)%'
```

`.env` asks for no nonce, `BEFFROI_DPOP_NONCE_REQUIRED=false`, and `true` asks one of every proof.
`nonce.required` is read once, when the port that checks the proofs is built.

[:beffroi-arrow-right: DPoP](../../developers/oidc/sender-constrained/dpop.md)

## `trusted_issuers`

The issuers whose assertions the tenant accepts as an authorization grant (RFC 7523 §2.1). Whoever holds the
signing key of one of them can name a user of the tenant and be answered with an access token, so each one is
declared whole: its keys, the algorithms it signs with, the clients that may present its assertions, the
source of the identities it names and the scopes it is trusted for. `.env` declares none, and the grant issues
a token only to a client that holds a resource, which a client of the image does when its initial access token
gave it one ([JWT bearer](../../developers/oidc/grants/jwt-bearer.md)).

``` yaml title="config/packages/beffroi.yaml"
beffroi:
    trusted_issuers: '%env(json:BEFFROI_TRUSTED_ISSUERS)%'
```

`BEFFROI_TRUSTED_ISSUERS` carries the section whole, a JSON document keyed by the `iss` of each issuer, whose
members [the reference](../reference/configuration.md#trusted_issuers) lists. The `sub` of an assertion names
a user of the tenant only through a linked identity of the source `identity_provider` names, and no user is
ever created from an assertion.

[:beffroi-arrow-right: The JWT bearer grant](../../developers/oidc/grants/jwt-bearer.md)

## `clients`

The clients a file of the application declares, keyed by `client_id`, each read like a registration of RFC
7591 §2. The application's file leaves the section empty, and no variable sets it:

``` yaml title="config/packages/beffroi.yaml"
beffroi:
    clients: []
```

The image declares no client: a client of a deployment registers itself, at the endpoint `client_registration`
opens ([dynamic registration](../../developers/oidc/dynamic-registration.md)). The development configuration,
`config/packages/dev/beffroi.yaml`, which the image leaves out, declares clients here: those of the OpenID
conformance suite and of the demonstrations.

This page describes a declared client only as far as it explains the section, its shape being the one of a
registration. A declared client is read by the reader of a registration and held to the same rules ([what a
registration has to hold](../../developers/oidc/clients.md#what-a-registration-has-to-hold)), with three differences. Its
key is its `client_id`, and its secret is written in `secret`, which the development configuration reads from
an environment variable: the provider draws both for a client that registers itself. The secret is hashed when
the client is first read, except for `client_secret_jwt`, which needs the secret itself. And what a declared
client leaves out is the provider's convenience rather than RFC 7591 §2: the browser flow and its renewal, the
scopes `openid profile email`, and the first wired method of authentication, `client_secret_basic`.

A declared client may also carry the members of the deployment, `requires_consent`, `requires_pkce`,
`access_token_format`, `resources`, `token_exchange`, `may_act` and `require_sender_constrained_tokens`, which
a registration is refused for. A client that registers itself with an initial access token holds those of
the five the token names, and [what the image does not set](../../developers/oidc/clients.md#what-the-image-does-not-set)
says what every client of the image has otherwise.

[:beffroi-arrow-right: Clients](../../developers/oidc/clients.md) and [your first client](../../developers/connect/your-first-client.md)

## `self_client`

The application as a client of the provider it serves, so that a firewall of the application signs its users
in there with Symfony's `oidc_login`. Written, it names the routes the application is reached at, the callback
of that firewall in `redirect_route` and, if it wants one, the page to come back to after a logout in
`post_logout_route`, and the provider registers the URLs the router writes for them in the context of the
issuer. Its `client_id` is `app` unless it names another, its `secret` is one environment variable and never
the secret of the kernel, it is never shown the consent page, and it takes the defaults of a declared client
for everything else. The firewall reads the issuer, the identifier and the secret from three container
parameters, `beffroi.self_client.issuer`, `beffroi.self_client.client_id` and `beffroi.self_client.secret`.

The application's file does not write the section, and no variable sets it: the image is no client of its own
provider, and its pages sign a person in with the logins of the provider itself.

## `client_registration`

Whether a client nobody declared may register itself (RFC 7591), and on what authority, which in the image is
how every client comes to exist. `BEFFROI_REGISTRATION_MODE` names the mode, and `.env` leaves it empty: the
tenant has no registration endpoint, none in its discovery document, and `404` on the wire. A mode opens it:
`initial_access_token`, a token the tenant issues, limits and revokes; `software_statement`, a statement
signed by an authority the tenant pins in `BEFFROI_REGISTRATION_STATEMENT_ISSUERS`; or `open`, no credential
at all, for a tenant with no real user.

``` yaml title="config/packages/beffroi.yaml"
beffroi:
    client_registration:
        mode: '%env(BEFFROI_REGISTRATION_MODE)%'
        default_scope: '%env(BEFFROI_REGISTRATION_DEFAULT_SCOPE)%'
        keep_a_client_unused_for: '%env(int:BEFFROI_REGISTRATION_KEEP_A_CLIENT_UNUSED_FOR)%'
        keep_a_client_never_used_for: '%env(int:BEFFROI_REGISTRATION_KEEP_A_CLIENT_NEVER_USED_FOR)%'
        sector_identifier_timeout: '%env(float:BEFFROI_REGISTRATION_SECTOR_IDENTIFIER_TIMEOUT)%'
        sector_identifier_max_size: '%env(int:BEFFROI_REGISTRATION_SECTOR_IDENTIFIER_MAX_SIZE)%'
        statement_max_lifetime: '%env(int:BEFFROI_REGISTRATION_STATEMENT_MAX_LIFETIME)%'
        statement_leeway: '%env(int:BEFFROI_REGISTRATION_STATEMENT_LEEWAY)%'
        statement_issuers: '%env(json:BEFFROI_REGISTRATION_STATEMENT_ISSUERS)%'
```

Under `BEFFROI_REGISTRATION_MODE=initial_access_token`, a client registers with a token the console issues:

``` bash
bin/console beffroi:client:token:issue 'Partner integration' --registrations=5 --days=7
```

The name says later which integration a token was for. Without the options, a token registers one client and
is worth thirty days; its value is printed once, and the provider keeps only its digest.

A client that registered itself is deleted after ninety days without use, or after seven days when it was
never used, the values of `.env` for `BEFFROI_REGISTRATION_KEEP_A_CLIENT_UNUSED_FOR` and
`BEFFROI_REGISTRATION_KEEP_A_CLIENT_NEVER_USED_FOR`. The rest of the section bounds the read of a
`sector_identifier_uri` and the software statements, and names the scopes of a client that asks for none,
`BEFFROI_REGISTRATION_DEFAULT_SCOPE`, `openid` alone while it is empty. The file does not write
`exempt_confidential_clients_from_pkce`, which exempts from PKCE the confidential clients of a tenant whose
clients send no `code_challenge`, and never a public one: no variable sets it, and every client of the image
registers with PKCE required, as [what the image does not set](../../developers/oidc/clients.md#what-the-image-does-not-set)
says.

[:beffroi-arrow-right: Dynamic registration](../../developers/oidc/dynamic-registration.md)

## `outbound`

Which networks of the deployment the requests of the protocol may reach, whoever wrote their URL: a `jwks_uri`,
a trusted issuer's included, a `sector_identifier_uri`, a `request_uri`, a back-channel logout URI, a CIBA
notification endpoint and the endpoint of a push subscription. Every private, loopback, link-local or reserved
address is refused, once the name is resolved and on every address the request connects to, but those of the
networks `reachable_private_networks` names, IP addresses or networks in CIDR notation, which the file reads as a
JSON list:

``` yaml title="config/packages/beffroi.yaml"
beffroi:
    outbound:
        reachable_private_networks: '%env(json:BEFFROI_OUTBOUND_REACHABLE_PRIVATE_NETWORKS)%'
```

`.env` names none, `[]`. A deployment whose clients answer on its own networks names those and no wider, as
`'["10.20.0.0/16"]'`, and anything in the list that is neither an address nor a network is refused. The
requests whose URL the deployment fixes, to the key management service, the FIDO metadata, the list of passkey
providers the community keeps, the GeoLite2 databases, the list of compromised passwords, the SAML metadata and
the bridge of mail and SMS, are not held to it.

[:beffroi-arrow-right: What leaves the provider](deployment.md#what-leaves-the-provider)

## `saml`

The SAML roles of the tenant, the peers of each, and the SAML keys. Whether a role is on is a variable, read
when the container builds what the role changes: `.env` turns the identity provider on and the service
provider off. A role that is off serves nothing and answers `404` where its metadata would be. The peers of
each role are a JSON document a variable carries whole, `{}` for both in `.env`, and the peers of a role that
is off are refused at their first use.

| Key | What it is | Its variables | The page |
|---|---|---|---|
| `keys` | The rotation of every SAML key, the signing key of both roles and the keys upstream identity providers encrypt for | `BEFFROI_SAML_KEY_STAGING_DELAY` and `BEFFROI_SAML_KEY_AGE` | [The identity provider](../saml/identity-provider.md) |
| `metadata` | The `cacheDuration` of the metadata of both roles | `BEFFROI_SAML_METADATA_CACHE_DURATION` | [The identity provider](../saml/identity-provider.md) |
| `identity_provider` | The tenant as an identity provider | `BEFFROI_SAML_IDENTITY_PROVIDER` and `BEFFROI_SAML_WANT_AUTHN_REQUESTS_SIGNED` | [The identity provider](../saml/identity-provider.md) |
| `service_provider` | The tenant as a service provider to identity providers upstream of it | `BEFFROI_SAML_SERVICE_PROVIDER` and `BEFFROI_SAML_SERVICE_PROVIDER_ENTITY_ID` | [Upstream identity providers](../saml/upstream-identity-providers.md) |
| `service_providers` | The applications that sign their users in through the identity provider | `BEFFROI_SAML_SERVICE_PROVIDERS` | [Service providers](../saml/service-providers.md) |
| `identity_providers` | The identity providers upstream of the service provider, and the e-mail domains each answers for | `BEFFROI_SAML_IDENTITY_PROVIDERS` | [Upstream identity providers](../saml/upstream-identity-providers.md) |

``` yaml title="config/packages/beffroi.yaml"
beffroi:
    saml:
        keys:
            staging_delay: '%env(int:BEFFROI_SAML_KEY_STAGING_DELAY)%'
            age: '%env(int:BEFFROI_SAML_KEY_AGE)%'
        metadata:
            cache_duration: '%env(int:BEFFROI_SAML_METADATA_CACHE_DURATION)%'
        identity_provider:
            enabled: '%env(bool:BEFFROI_SAML_IDENTITY_PROVIDER)%'
            want_authn_requests_signed: '%env(bool:BEFFROI_SAML_WANT_AUTHN_REQUESTS_SIGNED)%'
        service_provider:
            enabled: '%env(bool:BEFFROI_SAML_SERVICE_PROVIDER)%'
            entity_id: '%env(default::BEFFROI_SAML_SERVICE_PROVIDER_ENTITY_ID)%'
        service_providers: '%env(json:BEFFROI_SAML_SERVICE_PROVIDERS)%'
        identity_providers: '%env(json:BEFFROI_SAML_IDENTITY_PROVIDERS)%'
```

`keys` and `metadata` belong to no role and turn neither on. With the values of `.env`, a new SAML key is
published seven days before it is used and works a year, and the metadata of both roles tell a peer to read
them again every day: the `cacheDuration` is shorter than the staging delay of the SAML keys, or the provider
refuses it.

## `scim`

Whether the tenant serves SCIM 2.0 under `/scim/v2`, on the protocol plane. The switch is a variable, read when
the container builds what the module changes, as the roles of SAML are:

``` yaml title="config/packages/beffroi.yaml"
beffroi:
    scim:
        enabled: '%env(bool:BEFFROI_SCIM)%'
```

`.env` turns it off. Off, nothing of the module is built, and every path under `/scim/v2` answers `404` as a
path the provider does not know, whatever its method. On, the endpoints are routed and every operation answers
`501`, the resources of a directory not being built.

[:beffroi-arrow-right: SCIM](../scim/index.md)
