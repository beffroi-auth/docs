---
title: Personal data
description: What is sealed, what is indexed blind, the data keys of a tenant and what they cover, what leaves the process sealed, and the one operation that cannot be undone.
---

# Personal data

Personal data is sealed in its column with a data key of the tenant, itself wrapped by the master key of that
tenant in the key management service, so a database alone reads nothing. The lookups that must still work match a
blind index, a keyed tag of the value, rather than a readable column.

The data keys can be wrapped by another key management client while the provider serves sign-ins, and destroying
them is the one operation that cannot be undone. The same rule holds past the database: what the provider writes
to a transport of Messenger leaves sealed too.

## What is sealed

Every class of the model that a row holds says, field by field, what it holds of a person: a personal datum sealed
under the data key of its table, a blind index of such a datum, or a field a dump gives away together with the
sentence that says why that gives nothing away. The suite of the application walks the schema against those
declarations, and refuses a column no declaration names, a declaration no column carries, and a field sealed under
the key of another table than its own.

| Family | What it seals |
|---|---|
| `user` | The username, the email address, the profile, the phone number, the postal address, and the source that created the person, which says which organisation they are of |
| `linked_identity` | The provider, the subject it gives the person, and the snapshot of what it said |
| `passkey_credential` | The name a person gave a passkey, and the serial number of its authenticator an enterprise attestation carried, which designates one device |
| `push_subscription` | The endpoint of a browser web push reaches, and the name a person gave it |
| `authentication_session` | Where a session was opened from and last seen from |
| `claim_change` | What a claim said before a person or an administrator changed it, what it says after, and where the change came from |
| `journal` | Where each act came from |
| `personal_archive` | The archive a person asked for |
| `interaction` | The `login_hint` and the `id_token_hint` of an authorization request |
| `pushed_authorization_request` | The parameters a client pushed |
| `device_authorization_request` | Where a device authorization request came from |
| `backchannel_authentication_request` | The binding message of a backchannel request, and where it came from |
| `client` | What a registered client wrote of itself, what the registration policy wrote on it, and its secret |
| `disclosure` | What a client was given of a person: the scopes, the claims and the authorization details |
| `saml_service_provider`, `saml_upstream_identity_provider` | The metadata accepted for a SAML peer, whose contacts name people |

Each family is the name of its table without the `beffroi_` prefix. What stays readable is named as plainly, each
field with the sentence that says why it gives nothing away. Among them: the subject, a stable pseudonym that names a
person without saying anything about them; the tenant; dates, states and counts; digests and envelopes, which do
not open; what a browser, an authenticator or a client publishes anyway, such as the public key of a passkey;
identifiers drawn at random; the identifier of a client, and what a request asked of the protocol, such as its
scopes; what a session proved, which every token issued from it carries; the names of the groups of the tenant;
and the name of an act or of a claim, never its value.

A sealed column is binary in the database, whatever length its mapping states: that length is the one the model
checks of the value in clear. An option of the mapping that describes the stored value, such as `jsonb`, does not
apply to a sealed column, which holds a ciphertext no query of the database reads into.

!!! note "A ciphertext is bound to its tenant, not to its row"

    The authenticated data of every sealed value name the tenant, so a value of one tenant does not open for
    another, wherever it is found. They do not name the table, the column or the row: within one tenant and one
    family, a value moved into another row of the same column opens there. In the journal, the history of
    claims and what clients were given, the chain of the record sees the move.

## Blind indexes

A sealed column holds a different ciphertext for every write of the same value, so `WHERE username = ?` matches
nothing. The columns that are looked up carry a sibling instead: a keyed tag of the value under the index key of
the tenant, sixty-four hexadecimal characters, written in the same statement as the value it indexes, which is what
a lookup matches and what a unique constraint holds.

| Column | Read as | What matches on it |
|---|---|---|
| The username of a person | By its enforced form under the UsernameCaseMapped profile of PRECIS (RFC 8265 §3.3), so that `Alice` and `alice` are one | A login, the console naming a person, the uniqueness of a username in the tenant |
| The email address of a person | The whole address, its local part read unquoted when it is quoted whole (RFC 5322 §3.2.4), in Normalization Form C and in lower case, its domain by the IDNA of UTS #46 | A sign-in through an upstream provider, the first one or a later one that brings another address, which refuses an address another person holds, and the creation of a local person, which refuses an address a person of a directory or of an upstream provider holds |
| The provider of a linked identity | Byte for byte | Every lookup of a linked identity, beside the subject, and the uniqueness of a pair |
| The subject of a linked identity | Byte for byte | The sign-in through a provider, and an assertion of a trusted issuer |

**A tag says which rows share a value and never what the value is.** That is the one thing a column gives up by
carrying one, which is why only these four do: a username, an address and a subject are high-entropy and looked
up by equality. The provider is not: a tenant federates from a handful of them, so its column says which rows
share one and the largest group is guessable. It carries a tag because a linked identity is looked up, and held
unique, by the pair.
`gender`, `locale`, `zoneinfo` and `birthdate` carry none.

The columns derive their tags under subkeys named after themselves, so a username that happens to be an address
does not share the tag of that address. A build that changes what the username or the address derives, its
version of Unicode included, derives those tags again for every person of the tenant at the first start of its
image, in pages of a hundred, and the tenant records what they were derived under; the tags of the linked
identities are not derived again:

``` bash
bin/console beffroi:user:reindex --when-due
```

[The blind indexes](../application/console-commands.md#the-blind-indexes) say what the command names, and what
an administrator does about each.

## The data keys of a tenant

| Scope | What it covers | Its life |
|---|---|---|
| `<slug>.<family>`, one per family of the table above | Every sealed value of that family | Minted at the first write of the family. After thirty days, the next write mints another, and the older keys stay to open what they sealed |
| `<slug>.blind_index` | Every blind index of the tenant | Minted at the first lookup or write that needs it, never replaced: every tag already written was derived under it |

A data key is 32 bytes, AES-256-GCM, held wrapped in the table `beffroi_data_key` by the master key
`BEFFROI_KMS_KEY_ID` names for the tenant, resolved for its slug, the one its own keys are sealed under. A
process opens each data key once and keeps it, so the key management service is asked once per key and not
once per value. Nothing in the ordinary life of a tenant removes a data key: a new key is minted beside the ones
there, and a rewrap changes what protects a key and not the key.

Each row is also bound to its reference and its scope: an HMAC-SHA256 of the two, under a key derived from the
data key and from a secret the database does not hold. A key that is not the one minted for its reference and
its scope therefore opens nothing: a row whose key was replaced, a row copied under another reference or
scope, a row written into the table by whoever can write the database, even when the key it carries is wrapped
under a master key the provider may use. The secrets are those of `BEFFROI_DATA_KEY_SECRETS`, the secret of
the kernel, `APP_SECRET`, while that variable is not set, one list for the whole deployment: the first one
binds a new row, and a row bound under any of them opens. A row bound under a secret that is no longer listed
opens nothing, and neither does any value sealed under its key.

The key management service binds the wrapping of each data key to the same reference and scope, which it
authenticates beside the key: a wrapped key presented under another reference or scope is refused by the
service before the key leaves it. Nothing turns this off, and a backend that cannot authenticate that context,
a Vault Transit key that is not derived, refuses to wrap a data key at all. A row wrapped under no context opens
nothing until `beffroi:data-keys:rewrap --accept-unbound` wraps it again under its reference and its scope.

``` bash
bin/console beffroi:data-keys:list
```

It lists the keys of the tenant by scope, each with its reference, when it was minted, the master key that wraps
it, the key management client that opens it and whether it is the current key of its scope or a retired one. It
never opens a key. A tenant that holds none has sealed nothing yet, and the command says which families there are.

## Wrapping them with another client

``` bash
bin/console beffroi:data-keys:rewrap --to=second --dry-run
bin/console beffroi:data-keys:rewrap --to=second
```

| Option | What it says |
|---|---|
| `--to` | The key management client that wraps the data keys the tenant holds, `op` or `second` in the application |
| `--from` | Move only the keys that client wraps; all of them when it is left out |
| `--dry-run` | List what would move, and write nothing |
| `--accept-unbound` | Move as well the keys wrapped under no context, which open nothing until they are wrapped again under their reference and their scope |
| `--accept-v1-bindings` | Move as well the keys bound by Beffroi 0.1.1 or earlier, which open nothing until they are bound again: [the step of an upgrade](#upgrading-from-011-or-earlier) |

The master key is not asked for: it is the one `BEFFROI_KMS_KEY_ID` resolves for the slug of the tenant, so an
operator cannot type the master key of another tenant. No sealed value is read and none is rewritten, every
ciphertext going on referring to the same data key, the index key included. The provider serves while the keys
move: a read resolves the client and the master key from the row of the data key it names, whatever wrapped it.
The command moves the keys the tenant holds when it runs; a key minted afterwards, the first of a family or the
next one after thirty days, is wrapped by `op`, the client the provider seals with. The act
`tenant.data_keys_rewrapped` goes to the journal, and its event carries the client the keys were taken from when
`--from` named one, the client and the master key that wrap them afterwards, how many keys moved, and how many
scopes the tenant holds. One tenant at a time, by hand: nothing schedules it.

The keys of the tenant itself, its signing and encryption keys, are sealed apart, one file each, and no command
rewraps them: a key sealed by another service is replaced by a [rotation](keys.md#rotating-without-an-outage).

## Rotating the secret that binds them

A deployment lists the secrets in `BEFFROI_DATA_KEY_SECRETS`, a JSON list, or in the file
`BEFFROI_DATA_KEY_SECRETS_FILE` names, which the application reads into `beffroi.keys.data_key_secrets`:

``` dotenv
BEFFROI_DATA_KEY_SECRETS='["<the new secret>","<the old secret>"]'
```

1. Write the new secret first and keep the one it replaces second, and give that environment to every
   process of the deployment before going on: a process that does not list a secret opens no row bound under
   it.
2. Run `beffroi:data-keys:rewrap` with `--to` naming the client that already wraps the keys of the tenant,
   `op` unless a rewrap moved them. Every key is bound again under the first secret as
   it moves, and its value and every ciphertext sealed under it stay as they are.
3. Drop the old secret once the command has moved every key.

While `BEFFROI_DATA_KEY_SECRETS` is not set, the secret of the kernel, `APP_SECRET`, binds them alone, and it
is replaced the same way: its new value first in that variable and its previous value second. Changed alone,
it leaves every value sealed under a data key unreadable, and no lookup by a blind index works.

## Upgrading from 0.1.1 or earlier

Beffroi 0.1.1 and earlier bind the data keys in a form that later versions refuse. On a database they wrote, the
server of this version plays its migrations, then stops on `Decryption failed.` until the keys are bound again:

1. Stop every process of the earlier version, the server and the workers.
2. Back up the database. Once it is migrated and its keys are bound again, the earlier version no longer reads
   it, and going back takes this backup.
3. Play the migrations with the new version, before any other command of it:

    ``` bash
    bin/console doctrine:migrations:migrate --no-interaction --all-or-nothing
    ```

    When the processes connect as another role than the one that owns the tables, the owner plays them, then
    grants that role ([the migrations by hand](../application/from-the-sources.md#before-each-start)).

4. Bind the keys again, `--to` naming the client that already wraps them, `op` unless a rewrap moved them, which
   `beffroi:data-keys:list` says:

    ``` bash
    bin/console beffroi:data-keys:rewrap --to=op --accept-v1-bindings
    ```

    When both clients hold keys, run it once for each, with `--from` and `--to` naming the same one.

5. Start the server and the workers once the command has left no key behind.

Each database takes the step once, and every ciphertext stays as it is. A database whose keys 0.1.2 bound again,
or created by 0.1.2 or later, does not need it.

!!! danger "The migrations come first"

    The command writes its act to the journal in the form of this version. Run before the migrations, it leaves
    a row they refuse, and the way out is the backup.

!!! warning "Only on a database nobody else may have written to"

    The binding is what refuses a key that somebody who can write the database planted there. This run binds
    such a row again with the others. If the database may have been written to, run it on a copy you trust.

## Destroying them

``` bash
bin/console beffroi:data-keys:destroy example
```

The command erases every data key of the tenant, the index key included, and the slug has to be typed back:
without it, or with another one, it says how many keys over which scopes it would erase, and erases nothing. There
is no `--force`. Afterwards every column the keys sealed holds a ciphertext nothing opens, by anybody, and the rows
are still there: what is gone is the means of reading them. The act `tenant.data_keys_destroyed` goes to the
journal, and its event carries how many keys over how many scopes were erased, which is what cannot be counted
afterwards. It cannot be undone.

## Past the database

**What leaves the process on a transport of Messenger leaves sealed.** The body of every message the provider
writes to a transport, an event, a command or a notification, is a JWE to the `MESSAGE-SEAL` key of the tenant,
under `ECDH-ES+A256KW` and `A256GCM`, its protected header naming the tenant, so a body moved to the queue of
another tenant does not open there. The serializer that seals it is the default one of every transport, the failure
transport included, so the table of a transport and a backup of it hold nothing readable. What stays in the clear
on a message is what makes a failed one readable: the class of the message, its stamps and the slug of the tenant
it was written under, nothing of a person among them.

The journal of the acts, what a client was given at each of them, what a record used to say and the archive a person
asks for are sealed where they sit like every other column of a person. The first three are chained as well: each
row is linked to the one before it and the provider signs the head of each chain, so a row changed, added or
removed in the database after it was written is seen
([the chained records](../application/persistence.md#the-chained-records)).

## How long it is kept

| What | Kept for | Forgotten by |
|---|---|---|
| An act of the journal, and what a client was given at it | `BEFFROI_JOURNAL_RETENTION` days, 180 in the image | A daily step, in the order of the chain |
| A change of a claim | `BEFFROI_HISTORY_RETENTION` days, 180 in the image | A daily step, in the order of the chain |
| The archive a person asked for | Seven days from the moment it was asked for, a figure in the code | An hourly step |

**The archive is the one file in which all of it stands in clear at once**, so it is held by rules rather than by
settings: it is sealed at rest in a family of its own, it expires a week after it was asked for, whether it was
built or not, and it leaves under a passphrase of the person's choosing when they ask for one, sixteen characters
at the least. A person asks for it five times an hour at most: a request past that builds nothing, and the page
says so.

[:beffroi-arrow-right: Your data, on the account pages](../application/account.md#your-data)
