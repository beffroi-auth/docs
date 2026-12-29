---
title: Persistence
description: The Doctrine mapping of the model, the tables, the migrations, the DBAL types, what a sealed column changes about a query, the chained records and the role the processes connect as.
---

# Persistence

The provider keeps its model with Doctrine ORM. The classes of the core, of OpenID Connect and of SAML know
nothing of Doctrine: the application maps them from XML files of its own, and the tree under `beffroi`
declares the mappings, the DBAL types and the directory of the migrations to Doctrine when the container is
built, as [the configuration tree](configuration-tree.md#what-the-tree-writes-for-the-other-bundles) details.

## What the application maps

| Mapping | Directory of the application | Namespace |
|---|---|---|
| `BeffroiCore` | `config/beffroi/doctrine/core` | `Beffroi\Core\Domain` |
| `BeffroiOidc` | `config/beffroi/doctrine/oidc` | `Beffroi\Oidc\Domain` |
| `BeffroiSaml` | `config/beffroi/doctrine/saml` | `Beffroi\Saml\Domain` |

One XML file per class, named after it, as `Identity.User.orm.xml`. A person of the provider is a row of
`beffroi_user`.

## The tables

Every table of the model is prefixed `beffroi_`, and every table of the mapping but `beffroi_tenant` carries
the tenant it belongs to, by a foreign key on `tenant_id`. Beside them, the transport of Messenger keeps its
queues in `messenger_messages`, which a migration creates as the owner of the tables, no transport creating
it.

=== "Identity"

    | Table | What a row is |
    |---|---|
    | `beffroi_tenant` | The tenant: its issuer, its slug, its name, its look, the claims its people may change, its `acr` vocabulary, the floor of its logins, what the enrolment of its passkeys asks and the contact it gives its people |
    | `beffroi_user` | A person: the subject, in the clear and unique in the tenant, the username, the e-mail address, the telephone number, the postal address, the claims of the profile, the source that created them, and a version, at 1 when created and raised once by each change |
    | `beffroi_password_credential` | The password of a person, its hash typed by its algorithm, whether it was hashed over the bytes as typed, before the OpaqueString profile of PRECIS, and when a list of compromised passwords was last asked about it and when it was found there |
    | `beffroi_passkey_credential` | A passkey: the credential record of WebAuthn, its name, what its enrolment proved of the model of its authenticator, the serial number an enterprise attestation carried, whether the model was under a security alert the tenant admitted, and its revocation |
    | `beffroi_totp_credential` | An authenticator application: its secret, the last time step accepted and the hashed backup codes |
    | `beffroi_enrolment_ticket`, `beffroi_password_ticket`, `beffroi_totp_ticket` | A ticket that opens once, without a session, the enrolment of a passkey, the setting of a password, or the set-up of an authenticator application in place of the one held, by a hash of its value |
    | `beffroi_linked_identity` | Who a person is at an upstream provider, and what that provider said of them |
    | `beffroi_group`, `beffroi_group_membership` | The groups of the tenant and who belongs to them, each with its source, and of a group its version and the date of its last change. A change of membership raises the version of both sides, the one it writes in its own transaction and the other through [`version_raises`](messenger.md#the-contract-of-the-provider) |
    | `beffroi_push_subscription` | A browser of a person the provider can reach by [web push](web-push.md) |
    | `beffroi_authentication_session` | A session: what it proved, from where it was opened and last seen, when it ends and why it ended |
    | `beffroi_session` | The session of a browser, which carries the link to its authentication session: the SHA-256 of the identifier its cookie carries, its data sealed under a data key of the tenant, when it was last written and when it expires. No mapping describes it: it is the table of the session handler of the application, created by a migration and declared to the schema the ORM assembles |
    | `beffroi_journal` | One act of the provider, and its author |
    | `beffroi_claim_change` | What a claim of a person said before it changed, what it says now, and the author of the change |
    | `beffroi_personal_archive` | The archive a person asked for of everything the provider holds of them |

=== "OpenID Connect"

    | Table | What a row is |
    |---|---|
    | `beffroi_client` | A client the provider registered itself. A client declared in the configuration has no row |
    | `beffroi_initial_access_token` | An initial access token, by the digest of its value |
    | `beffroi_interaction` | An authorization request parked while the person signs in and consents |
    | `beffroi_pushed_authorization_request` | A pushed request, by the hash of its reference, its parameters as the client wrote them |
    | `beffroi_consent` | What a person agreed to let a client obtain |
    | `beffroi_authorization_code` | A code, by its hash, kept past its use so that a replay is told from an unknown code |
    | `beffroi_device_authorization_request` | A device authorization request, by the hash of the code the device polls with |
    | `beffroi_backchannel_authentication_request` | A backchannel authentication request, by the hash of the identifier the client comes back with |
    | `beffroi_refresh_token`, `beffroi_refresh_token_family` | A refresh token by its hash, and the lineage every token of a grant names |
    | `beffroi_announced_session_end` | That the tokens the end of a session revoked were announced, so that a revocation run again announces nothing, deleted with the session |
    | `beffroi_access_token`, `beffroi_client_access_token`, `beffroi_subject_access_token` | An opaque access token by its hash: one somebody signed in for, one a client holds for itself, one whose subject was named by what the client presented |
    | `beffroi_pairwise_subject` | The identifier one sector sees a person under |
    | `beffroi_disclosure` | What a client was given of a person, at one act of the protocol |

=== "SAML"

    | Table | What a row is |
    |---|---|
    | `beffroi_saml_service_provider` | The newest metadata document accepted for a service provider |
    | `beffroi_saml_upstream_identity_provider` | The newest metadata document accepted for an upstream identity provider |
    | `beffroi_saml_remembered_message` | An assertion or a logout message already accepted, until the window in which it would be accepted again has closed |
    | `beffroi_saml_session_participant` | A service provider that took part in a session |
    | `beffroi_saml_logout_chain` | A single logout the provider plays through the browser that began it |

=== "Keys"

    | Table | What a row is |
    |---|---|
    | `beffroi_data_key` | A data key of a tenant, wrapped by its master key, with the client and the master key that wrapped it. No mapping describes it: it is the table of the data key store, created by a migration of the application and declared to the schema the ORM assembles, so that a comparison of the schema does not offer to drop it |
    | `beffroi_blind_index_derivation` | What the [blind indexes](console-commands.md#the-blind-indexes) of the persons of a tenant were last derived under, the derivation and the version of Unicode, when, how many persons the reindex named, and the tags of the usernames it found held by several persons. Declared to the schema the same way |

=== "Chains"

    | Table | What a row is |
    |---|---|
    | `beffroi_chain_link` | The link of one row of a [chained record](#the-chained-records): its chain, its position, the hash of the link before it and its own hash |
    | `beffroi_chain_head` | The last link of one chain of the tenant, which a write locks to take the next position |

The keys of the tenant are not in the database. Each one is a file of `beffroi.keys.storage`, its private
half sealed by the [key management service](key-management.md).

## The migrations

The application keeps its migrations in `migrations/`, under the namespace `DoctrineMigrations`, and declares
them to Doctrine Migrations. They are played with:

``` bash
bin/console doctrine:migrations:migrate
```

**They are written for PostgreSQL**, and each one stops on another platform with `This migration is written
for PostgreSQL.` The server of the image plays them each time it starts, as [the role that owns the
tables](#the-role-the-processes-connect-as).

**A migration that seals columns says two things before it runs.** It refuses a table that holds rows,
naming the table and the count: a sealed column is binary and refuses a null, and nothing puts a value in
clear into it, so the rows are sealed by a script of the deployment's own or the table is emptied. And it says
to restart what serves requests and what consumes the buses once it has run, because a process that booted
before it reads those columns with the type they had.

## A value object in one column

**A value object a column holds whole goes in one column**, with a DBAL type of the application: the tree
declares forty-one of them, `beffroi_subject`, `beffroi_scopes`, `beffroi_request_context` or
`beffroi_password_hash` among them. What the column holds is written by the object itself, in the package
that owns it, and read back through its constructor, so a row edited by hand into something the object
refuses fails when it is loaded, as a conversion error naming the type, and never further down.

**Some of them read the wiring back.** A stored password hash names its algorithm, a confirmation of
RFC 8705 or RFC 9449 names its kind, an `authorization_details` names its type, a PKCE challenge names its
method, the `acr` vocabulary and the floor of a tenant name their predicates, the author of an act or of a
change names its kind, and the source of a person the kind of what created them. Each is read back as the
class the application wires under that name, so a row naming something the application no longer wires fails
at load rather than being read as something else: a password algorithm leaves the wiring once no hash of it
is left, or every row holding one fails to load.

**One embeddable is left in the mapping**, the authorization request, embedded by `beffroi_interaction` and
by nothing else. An embeddable fixes the type of each of its fields once for the whole model, so the same
value could not be sealed in one table and readable in another; this one stays because its first field is a
client, which no mapping carries, so no DBAL type could hand the object back whole.

**A client is not a row a table joins.** A client declared in the configuration has no row at all, so the
tables keep `client_id`, and the client is put back on a row once it is loaded, from the sources of clients
the application wires. A row whose client is no longer registered, removed from the configuration or deleted,
is treated as absent: a token or a consent of a client that does not exist is not one.

## Sealed columns

Thirty-six columns hold a personal datum, or the secret of a client, sealed under a data key of their
tenant. A data key is minted per tenant and per family of columns, the family being the name of the table
without its prefix, so the key that opens one table of a tenant opens no other table and no other tenant.

| Family | The columns it seals |
|---|---|
| `user` | `username`, `email`, `phone_number`, `address`, `profile`, `source` |
| `linked_identity` | `provider`, `subject`, `claims` |
| `passkey_credential` | `name`, `serial_number` |
| `push_subscription` | `endpoint`, `label` |
| `authentication_session` | `created_from`, `last_seen_from` |
| `interaction` | `login_hint`, `id_token_hint` |
| `pushed_authorization_request` | `parameters` |
| `device_authorization_request` | `requested_from` |
| `backchannel_authentication_request` | `binding_message`, `requested_from` |
| `client` | `metadata`, `assigned_metadata`, `attested_metadata`, `granted_metadata`, `secret` |
| `journal` | `context` |
| `claim_change` | `was`, `became`, `context` |
| `disclosure` | `scopes`, `claims`, `authorization_details` |
| `personal_archive` | `content` |
| `saml_service_provider` | `document` |
| `saml_upstream_identity_provider` | `document` |

Three columns hold an envelope of the key management service instead, opened under the master key of the
tenant: the secret of an authenticator application, and the identifier and the token of a backchannel request
whose client the provider calls back.

A value is sealed under the tenant of the unit of work in progress, and a write that has none is refused
rather than sealed under a scope of no tenant. The data keys are what [the console](console-commands.md#data-keys)
lists, moves to another client and erases.

### What a sealed column changes about a query

- **It cannot be searched.** Every value is sealed under a random initialisation vector, so two writes of the
  same username give two ciphertexts and `WHERE username = ?` matches nothing.
- **What is searched is a blind index**, a keyed tag of the value in a column beside it, equal for equal
  values. Four columns carry one: `beffroi_user.username` in `username_index`, by its enforced form under
  the profile of PRECIS, `beffroi_user.email` in `email_index`, folded whole, local part and domain, and the
  pair `provider` and `subject` of
  `beffroi_linked_identity` in `provider_index` and `subject_index`. The unique constraints are held on those
  columns, a constraint on a sealed column refusing nothing. The key of the tags is one per tenant, a data key
  of its own that never rotates.
- **The tag is written by the application, on the flush of the entity manager**, in the same statement as the
  value. A row written through DBAL, or changed by a bulk `UPDATE`, keeps whatever tag it had, and a search
  then finds the row by what it used to hold. `beffroi:user:reindex` derives the tags of every person of the
  tenant again, and the server of the image does it at its start whenever the build changed what a tag
  derives ([the blind indexes](console-commands.md#the-blind-indexes)).
- **The column is unbounded binary.** The `length` a mapping gives a sealed column is the length the model
  checks, not the width of the column, and an option that describes the stored value no longer holds: no
  query reads into the JSON of `beffroi_user.address`, which is a ciphertext.
- **A ciphertext is bound to its tenant, not to its row.** Within one tenant and one family, a value copied
  into another row of the same column opens there. In a chained record the chain sees it, the link of a row
  being computed from its sealed bytes.

[:beffroi-arrow-right: Personal data](../tenant/personal-data.md)

## The chained records

Three records are read as history, and are chained so that a row changed, added or removed in the database
after the provider wrote it is seen: the journal, `beffroi_journal`, the history of claims,
`beffroi_claim_change`, and what clients were given, `beffroi_disclosure`. Each tenant has one chain per
record, `journal`, `claim_history` and `disclosures`.

- **Each row takes the next position of its chain.** Its link is the SHA-256 of the link before it and of the
  row as the database holds it, its sealed columns as their bytes. The row and its link are written in one
  transaction, under the lock of the head of the chain, so writers at once take positions that follow each
  other.
- **The head is signed, and the signature kept outside the database.** Every five minutes, and at each cut of
  a retention, the worker signs the head of each chain with the active key of the default signature algorithm.
  The signature is a file beside the keys of the tenant, `var/keys/<slug>/chains/<chain>.jws`, and a line of
  the log channel `chain`, which a deployment keeps outside the instance.
- **The chain is checked.** `beffroi:doctor` checks each one since its last signature, and
  `beffroi:chain:verify` walks it whole: [the console](console-commands.md#the-chains-of-records) says what to
  do with a chain that does not follow.

### The role the processes connect as

The role that owns the tables can rewrite any row: the chain shows it, and does not prevent it. The processes
of a deployment may therefore connect as another role, which appends to the chained records and rewrites none
of them:

| Variable | What it names |
|---|---|
| `DATABASE_URL` | The database and the role the server, the worker and the console connect as |
| `BEFFROI_MIGRATIONS_DATABASE_URL` | The same database under the role that owns the tables, or the file `BEFFROI_MIGRATIONS_DATABASE_URL_FILE` names. Read by the entrypoint of the image alone, and `DATABASE_URL` when neither is set |

Each time the server starts, it plays the migrations under `BEFFROI_MIGRATIONS_DATABASE_URL`, then, when the
role of `DATABASE_URL` is another one, grants it with [`beffroi:database:grant`](console-commands.md#the-role-of-the-database):
what the processes serve, no update and no deletion of the three chained tables and of `beffroi_chain_link`,
and no deletion of `beffroi_tenant`. Such a role forgets the rows of a chain only through
`beffroi_forget_chained_rows`, a function a migration writes, which runs as the owner of the tables and deletes
the oldest rows of one chain up to a position.

**The second role is created by a role that may create one.** A role without that right is answered
`permission denied to create role`, which is what a managed database may give the one role of its
database. The processes then connect as the role that owns the tables: `BEFFROI_MIGRATIONS_DATABASE_URL`
stays unset, the server plays the migrations as the role of `DATABASE_URL` and grants nothing, and whoever
holds that role can rewrite a row of a chained record, which the chain shows and does not prevent.

## What goes away, and when

The protocol writes rows that stop being worth anything, and it keeps them past that moment on purpose, so
that a second presentation of a code or a token is told from a value nobody issued. Timed steps of the
[schedule](messenger.md#what-time-does-on-its-own) then drop them, each statement bounded and the next run
taking what it left.

| Step | Every | What it drops |
|---|---|---|
| The rows that are dead | Hour | Interactions, pushed requests, codes, device and backchannel requests, refresh tokens, opaque access tokens, tickets of every kind and sessions that nothing alive needs any more |
| The journal | Day | The acts older than `beffroi.journal.retention` days, 180 by default, and the disclosures as old |
| The history of a record | Day | The changes of claims older than `beffroi.history.retention` days, 180 by default |
| The archives | Hour | The archives past their expiry, a week after they were asked for |
| The unused clients | Hour | The clients that registered themselves and went unused longer than `client_registration.keep_a_client_unused_for`, ninety days by default, or were never used within `keep_a_client_never_used_for`, seven days by default |

A chained record is forgotten in the order of its chain. The step walks the whole chain against its signature
first, then forgets the oldest rows up to the first one still inside the window, a thousand at most per run,
and signs the cut: a row whose date was moved back goes no sooner than the rows written before it. A chain that
does not follow is not cut, and the log says why at `error`.

A session is dropped last: the codes, refresh tokens and access tokens of a login name it under a foreign key
that cascades, and their own time is past before the session's. The SAML store of messages already accepted
and the logout chains drop their closed rows before each insertion.
