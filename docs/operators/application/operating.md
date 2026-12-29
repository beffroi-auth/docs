---
title: Operating it
description: What a deployment runs, what time runs on its own, rotations, data keys, failures, a compromised key, and what to back up.
---

# Operating it

A provider is operated, not installed once: keys rotate, data keys are rewrapped, migrations run, backups are
taken and restored. Each of those has a command, and each command says what it did. The commands are
[the console commands of the application](../reference/console-commands.md), run with `bin/console` in a
container of the image, or with `castor console` on the development stack.

## At every deployment

1. **The migrations** are played by the HTTP server each time it starts, before it serves anything, as the
   role that owns the tables, `BEFFROI_MIGRATIONS_DATABASE_URL`, or `DATABASE_URL` when that is not set. The
   server then grants the role of `DATABASE_URL`, when it is another one, what the processes serve and no
   rewriting of the [chained records](persistence.md#the-role-the-processes-connect-as). A process
   that booted before a migration changing the type of a column reads that column with the type it booted
   with, and a worker runs for an hour, so a migration played by hand is followed by a restart of the server
   and of the workers. `castor console` does that on the development stack whenever the command it runs is
   the migration. A migration that turns columns into sealed ones names the tables it changes and says what to
   restart, and refuses to run while one of those tables holds rows, naming it and how many: a sealed column
   has nothing to take from a value in the clear.
2. **The row of the tenant** follows the environment: `beffroi:tenant:synchronize` creates it, or writes on it
   what the environment says of its name, its `acr` policy, its look, the claims its people may change of
   themselves and what the enrolment of a passkey asks, then prints the row. The server of the image runs it
   every time it starts, right after the migrations. The provider serves nothing while
   the row and the environment of a process disagree, and a request then fails with an exception naming the
   field that differs. A change of `BEFFROI_TENANT_NAME`, `BEFFROI_TENANT_LOGO_URI`,
   `BEFFROI_TENANT_PRIMARY_COLOR`, `BEFFROI_TENANT_PRIMARY_CONTENT_COLOR`, `BEFFROI_TENANT_SELF_SERVED_CLAIMS`,
   `BEFFROI_TENANT_AUTHENTICATION_CLASSES` or one of the four `BEFFROI_TENANT_PASSKEY_*` is therefore a restart
   of every process with the new value, the first server that starts writing the row. A changed
   `BEFFROI_ISSUER` is refused, and stops the server before it serves: the issuer of a tenant does not change, every token issued so far names it, and another issuer is
   another tenant, under another `BEFFROI_TENANT_SLUG`.
3. **The blind indexes** of the persons are derived again when the build changed what they derive, its
   version of Unicode included: the server of the image runs `beffroi:user:reindex --when-due` every time it
   starts, after the row of the tenant, and nobody is created or renamed until it has run. It ends with the
   status 3 when it names persons an administrator renames or gives another address, which lets the server
   start; [the blind indexes](console-commands.md#the-blind-indexes) say what to do about each. Every process of
   a deployment, the console included, runs the same image: a password posed under one version of Unicode may
   be refused under another.
4. **Two questions for the pipeline**, both of which write nothing and fail when the answer is no:
   `beffroi:keys:list --check` opens the keys in use and the ones about to be with the key management
   service, and fails on one it cannot open or that has worked past its age with nothing staged behind it;
   `beffroi:doctor` says whether the deployment holds together, one line per point it looks at.
5. **The discovery document**, last: `<issuer>/.well-known/openid-configuration` answers once the routes are
   where the issuer says they are. The application serves them at the root, so its issuer is an origin: an
   issuer with a path is refused by `beffroi:tenant:synchronize` and by every request that reads the tenant,
   and behind a proxy that forwards a prefix, the first request that needs the endpoints fails with an
   exception naming where the document is served and where the issuer makes clients look for it (OIDC
   Discovery 1.0 §4.1). `bin/console debug:router` lists the routes, those of the provider under names that
   carry their plane.

## What time does on its own

Some of it is not operated at all, because time does it: one timed step per thing that comes round, handed to
the lane of the writes like any other, so a deployment that runs [the worker](deployment.md#the-worker) runs
them. A step that forgets reads a bounded number of rows and leaves the rest to the next run, and logs a line
only when it did something or could not.

| Every | What it does |
|---|---|
| minute | Advances the lifecycle of the keys: stages a successor for a key that has worked its age, activates a staged key whose delay has elapsed, retires a key past its date |
| five minutes | Signs the head of each chain of records, the journal, the history of claims and what clients were given, and writes a copy of each signature to the log channel `chain` |
| hour | Drops the clients that registered themselves and that nobody uses any more, forgets the archives past their week, drops the rows that can no longer do anything, and reads again the metadata of the SAML service providers and upstream identity providers |
| day | Walks each chain of records whole against its signature, then forgets the acts of the journal and what clients were given past the retention of the journal, and the changes of a record past theirs, in the order of each chain |
| week | Refreshes the GeoLite2 databases of addresses, which is the cadence MaxMind publishes them at |

## Keys

**A rotation asks nothing of anybody.** A key works for an age, ninety days, or a year for the SAML signing
key, and the step of the minute stages its successor; the successor is published for the staging delay, 360
seconds with the values of the application or seven days for the SAML key, then takes over, and the key it
replaces stays published while what is bound to it may still arrive.

By hand, the same thing is three commands:

``` bash
bin/console beffroi:keys:rotate
bin/console beffroi:keys:activate <kid>
bin/console beffroi:keys:retire --due
```

`beffroi:keys:rotate` stages a key of the default signature algorithm, or of the one `--algorithm` names, and
says when it takes over. `beffroi:keys:activate` makes a staged key the active one before its delay has
elapsed. `--now` on the rotation does both at once: a relying party whose copy of the JWK Set is younger than
sixty seconds then refuses the new tokens, or encrypts to the old key, until its copy is that old.

### A compromised key

``` bash
bin/console beffroi:keys:rotate --compromised
```

The new key takes over at once, and the compromised one leaves the JWK Set with no window, with every other key
of its algorithm, staged or still retiring: nothing bound to any of them is honoured from then on, and the JWK
Set holds the new key alone for that algorithm. `--algorithm` names the key when it is not one of the default
signature algorithm. A retiring key of another algorithm is taken out of the JWK Set before its date by
`beffroi:keys:retire <kid> --force`.

## Data keys

Personal data is sealed under a data key per tenant and per family of columns, and the data keys are wrapped
by the master key of the tenant.

| Command | What it does |
|---|---|
| `beffroi:data-keys:list` | Lists the data keys of the tenant by scope, with when each was minted, the master key that wraps it and the key management client that opens it. Reads only, and never opens a key |
| `beffroi:data-keys:rewrap --to=<client>` | Wraps the data keys of the tenant with another client from then on, or with another master key of the same one, `--from` narrowing it to the keys one client holds and `--dry-run` listing what would move. No sealed value is read or rewritten, and the master key is derived from `BEFFROI_KMS_KEY_ID` rather than asked for. Each key it moves is bound again under the first secret of `beffroi.keys.data_key_secrets` |
| `beffroi:data-keys:destroy` | Erases the data keys of the tenant, which makes every personal datum it had sealed unreadable for good. It asks for the slug of the tenant to be typed back, and cannot be undone |

The clients of this application are `op`, which every key of the tenant is sealed with, and `second`, which is
built from `BEFFROI_KMS_DSN_SECOND` when that variable names one. Nothing schedules a rewrap: a person asks
for it. An upgrade from Beffroi 0.1.1 or earlier takes one run of it, after the
migrations and before the new version serves: [the steps](../tenant/personal-data.md#upgrading-from-011-or-earlier).

The data keys are bound under `APP_SECRET` as long as `BEFFROI_DATA_KEY_SECRETS` is not set. A new value
replaces it in the three steps of
[personal data](../tenant/personal-data.md#rotating-the-secret-that-binds-them), given to every process:

1. `APP_SECRET` set to the new value, and `BEFFROI_DATA_KEY_SECRETS` to the new value first and the previous
   one second, `'["<new>","<previous>"]'`;
2. `beffroi:data-keys:rewrap` towards the client that wraps the keys, `op` unless they were moved;
3. `BEFFROI_DATA_KEY_SECRETS` taken out again, which leaves the new `APP_SECRET` alone.

Changed alone, `APP_SECRET` leaves the personal data sealed in the database unreadable, and the lookups by a
blind index with them.

## The data downloaded

| Command | When it is run by hand | Its timed step |
|---|---|---|
| `beffroi:geoip:refresh` | The day a licence key is named, and to read why a refresh was refused | Every week |
| `beffroi:saml:service-provider:refresh`, `beffroi:saml:identity-provider:refresh` | For the first reading of a peer just declared, and to read why a document was refused | Every hour |
| `beffroi:webauthn:mds-refresh`, `beffroi:webauthn:mds-import` | To fill the FIDO metadata an attestation is checked against | None |
| `beffroi:webauthn:aaguids-refresh` | To store the list of passkey providers the community keeps, which names the authenticator of a passkey the FIDO metadata do not, and to read why a list was refused. A refused list, an empty one among them, keeps nothing and leaves the stored one as it was | None |

## When something fails

**`beffroi:doctor` is what to ask first.** It reads, writes nothing, and is safe on a provider serving
traffic. What it looks at is what is wired, and in this application that is ten points: whether every client
is signed for with an algorithm the tenant holds an active key for; whether the last reindex of this build
left usernames to rename or addresses to write again; how many passwords are still hashed as they were typed,
which is never red; whether the process reads the version of Unicode the tenant was last indexed under; for
each of the three chains of records, whether it follows from its last signature and was signed and walked on
time; whether a raise of a version waits in the failure transport; and whether a logout token is retried for
as long as it stays verifiable. [The doctor](console-commands.md#the-doctor) says what makes each one green. No variable sends the notifications to another transport or retries
them on another schedule, so the last point holds on a deployment of the image; a configuration of the
application that did either would keep a provider that works and logout tokens a client may refuse when they
arrive late, after a rotation or after the client restarts, which nothing else shows.

**The doctor answers for those five points, and for nothing else.** None of them reads the lanes, and a
chain that holds no row yet is not late: a deployment whose worker has never run, its acts waiting in their
lane and its journal empty, is answered for on all five. `beffroi:statistics` gives the messages waiting in
each lane, and a number that only grows there is a worker that does not consume.

**A chain that does not follow is seen, and a person decides.** A row of the journal, of the history of claims
or of what clients were given that was changed, added or removed in the database is seen by its position, never
by what it holds. The doctor reads, at each check, the signature beside the keys, the row it signs, the first
row kept and the rows written since. The walk of the whole chain its retention makes each day reads the rest: a
position it finds broken is carried by every later signature, and a row outside the chain, counted and never
named, stops the walk, which the doctor then shows as late. A chain found broken is cut by no retention, and the
doctor stays red until the database and `var/keys` are restored from the same backup, or the chain is
[signed anew](console-commands.md#the-chains-of-records) once the finding is read. A chain that is late, signed more than ten minutes ago or walked whole more than two days ago, waits for a worker
that consumes the schedule, whose log says at `error` why a chain was not signed or cut.

**A message that fails is tried again, then kept.** The three lanes of the provider's own writes retry it on
the numbers the application prepends to Messenger. The lane of the notifications retries a notice of a change
to the credentials of an account on the schedule of the notices, about a day, and every other message on the
schedule of the back-channel logout, which is also how long a logout token stays verifiable. The queue of the
raises of a version retries on a schedule of its own, which no variable sets, about a day as well.

| Lanes | Retries | First wait | Multiplier | Longest wait |
|---|---|---|---|---|
| `async_priority_high`, `async_priority_medium`, `async_priority_low` | 4 | 1 second | 4 | 30 seconds |
| `async_notifications`, a notice of a change to the credentials | 30 | 60 seconds | 2 | 3600 seconds |
| `async_notifications`, every other message | 6 | 2 seconds | 3 | 60 seconds |
| `version_raises` | 30 | 60 seconds | 2 | 3600 seconds |

A logout token or a notice the lane gives up on is an act of the journal, `logout_token.given_up` or
`credential_change.not_told`. What is still failing after that lands in the failure transport, `failed`, a
queue of the table `messenger_messages`. Its body stays sealed there, and so do its stamps, the error details
of the handler that failed among them: the class of the message, its tenant, the count of its retries, its bus
and the transport it failed on are in the clear, and `messenger:failed:show` says why it failed once it opens
the message with the key management service ([what leaves the process is
sealed](messenger.md#what-leaves-the-process-is-sealed)). The message key it is sealed to waits for it, unless it is retired by force or rotated as
compromised: `messenger:failed:retry` replays it however long it waited, and `messenger:failed:remove` lets the
key retire.

**A key management service that does not answer is a `503`.** Wherever a request needed it, the answer is
`503 Service Unavailable` with `Retry-After: 10`: nothing was refused to the person, counted against them or
forgotten, and the same request is served once the service is back. The outage is an act of the journal,
`kms.unavailable`, with the provenance of the request that met it. The worker does not start without a key
management service at all, `BEFFROI_KMS_DSN` naming none. A process that starts while the service does not
answer starts all the same, the worker as a thread of the server: it writes so to its log at the level
`error`, and opens each key at its first use.

**A spent load budget is a `429`**, with a `Retry-After` and `Cache-Control: no-store`, and an act of the
journal, `load.budget_spent`, whose reason is the budget, `origin` or `client`, whose method is the name of the
route it refused, and which names the client a budget of a client was counted on. A route named past the 64
characters of a word of the journal names none.

## What to back up

One database and one directory to back up, one key management service and one secret to keep, and one log to
keep outside the instance.

| What | Where | What it holds |
|---|---|---|
| The database | PostgreSQL | Everything the model writes, the personal data sealed in their columns, and the data keys wrapped by the master key |
| The sealed keys | `var/keys` | One file per key of the tenant, and the pairwise salt of the tenant beside them, each sealed by the key management service; and the last signature of each chain of records, in `<slug>/chains` |
| The master key | The key management service | What opens all of the above |
| The secret of the kernel | `APP_SECRET`, in the environment of every process | What every data key is bound to its row under: under another secret, none of the personal data sealed in the database opens, and no lookup by a blind index works |
| The copies of the signatures of the chains | The log channel `chain`, written in production to the standard error of the process that signs: the worker, or the console for `beffroi:chain:sign-anew` | A copy of each signed head that neither the database nor `var/keys` holds, which `beffroi:chain:verify --against` compares a chain with |

No command restores a deployment: a restore is the database and `var/keys` put back together, from the same
backup, under the same master key and the same `APP_SECRET`. The pairwise subjects of OpenID Connect and the persistent identifiers of SAML are computed from
the salt and never drawn, so they are the same after a restore that brings the salt back with the database. The GeoLite2
databases in `var/geoip`, and the FIDO metadata and the list of the community in `var/webauthn`, are written
again by the commands that wrote them.
