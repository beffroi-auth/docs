---
title: Messenger
description: Which writes leave the request, the buses and lanes of the provider, the worker, the timed steps, and the seal on every message.
---

# Messenger

What the protocol or the page needs in the same request, a code or a token issued, a session opened, a credential
dated by the login that used it, a passkey renamed, is written by the use case in that request. The rest travels on
a lane and a worker carries it out: the acts of the journal, the enrichment of where a request came from, the
revocations that follow the end of a session, the calls to clients, push services and the mail server. No message
of the application travels on the synchronous transport. The buses, their middleware, where each message goes and
how it is written are a contract, `App\Messenger\MessengerContract`, which the extension of the `beffroi:` tree,
`App\DependencyInjection\BeffroiExtension`, prepends to the configuration of Messenger; what a deployment chooses
is where the lanes go.

## What leaves the request

Every message of the application implements one marker, every event of the packages one interface, and that is
what decides where it goes.

| Marker | Routed to | What it is |
|---|---|---|
| `App\Message\Command` | `async_priority_medium` | A write whose result the request does not need |
| `App\Message\VersionRaise` | `version_raises` | A raise of the versions of the persons or the groups on the other side of a change of membership, written in the transaction of that change |
| `App\Message\Event`, and every event of the core, of OpenID Connect and of SAML | `async_priority_low` | Something that happened. The events of the packages are routed by the interface they all implement, so an event added to one of them leaves the process without a line of configuration |
| `App\Message\Notification` | `async_notifications` | Something the provider carries to a third party it does not own |
| `App\Message\Query` | `sync` | A read |
| `App\Message\SyncMessage` | `sync` | A write the protocol needs the result of before it answers |

No message of the application implements `Query` or `SyncMessage`, and a raise of a version is never a
`Command` as well. A class implements one marker and never two:
Messenger sends a message to every transport its class, its parents and its interfaces are routed to, so a
message with two markers would be handled twice. The core announces its events in PSR-14, and its dispatcher
puts each one on `event.bus`, once the handler in progress has committed when one is raised inside a handler:
the lane carries it to a worker, and nothing listens to an event in the process that raised it.

What the lanes carry out:

| On | What is done there |
|---|---|
| `async_priority_low` | Every act written to the journal; where a session was seen from, enriched; the tokens of an ended session revoked, and again for a refresh that was in flight; the clients of an ended session handed a logout token to carry; the date a client was last used; what a client was given of a person; the archive a person asked for, built; the part of a SAML service provider in a session, recorded; the client of an answered backchannel request handed its notification to carry |
| `async_priority_medium` | A password that just signed somebody in, looked up in a list of compromised passwords; the language a person chose, written on their account; and every step of [the schedule](#what-time-does-on-its-own) |
| `async_notifications` | A logout token posted to a client (Back-Channel Logout 1.0 §2.5), and one issued for a client whose key could not be obtained when its session ended; a backchannel request whose client is told it was answered (CIBA Core §10.2); a person told that a request waits for them, or that a way of signing in to their account changed, through each channel the deployment wires, [web push](web-push.md), a mail or a text, a change of their address or their number told as well to the one it replaced; the code that confirms an address, by mail or by text |
| `version_raises` | The version of each person, or of each group, that a change of membership raises on the side it did not write: a hundred identifiers a message at most |

## The contract of the provider

**The buses.**

| Bus | Middleware |
|---|---|
| `command.bus`, the default bus | The default middleware of Messenger, then `router_context`, `beffroi.messenger.ping_connection`, `beffroi.messenger.close_connection` and `doctrine_transaction` |
| `event.bus` | The default middleware, with `allow_no_handlers`: an event nothing listens to is announced all the same |
| `query.bus` | The default middleware |

`doctrine_transaction` makes a handler one unit of work, and the default middleware, which no bus turns off,
is what has an event announced from a handler leave once that handler has committed. `router_context` gives
a worker the context of the request that dispatched the message, so that a URL built there is an absolute URL
of the issuer, and the two connection middleware are what let a worker run for days: before a message a worker
consumed is handled, `beffroi.messenger.ping_connection` reconnects a connection the database closed while the
worker waited, and once it is handled `beffroi.messenger.close_connection` closes the connections. Both are
services of the application on the classes of the Doctrine bridge of Symfony,
`DoctrineDbalPingConnectionMiddleware` and `DoctrineDbalCloseConnectionMiddleware`, and act on every
connection of the registry. This is why the buses are written in the contract and not in
`config/packages/messenger.yaml`: a configuration that wired them itself and got either of the first two wrong
would break the asynchronous half of the provider, and nothing in a browser would show it.

**The transports.**

| Transport | DSN | Tried again |
|---|---|---|
| `sync` | `sync://` | Not at all |
| `async_priority_high`, `async_priority_medium`, `async_priority_low` | `BEFFROI_MESSENGER_DSN`, or the file `BEFFROI_MESSENGER_DSN_FILE` names, `{lane}` in it replaced by the name of the lane; `doctrine://default?queue_name={lane}` when neither is set | Four times, one second before the first, each wait four times the one before, thirty seconds at most |
| `async_notifications` | The same | On the schedule of `App\Messenger\NotificationRetryPolicy`, the waits exact. A notice of a change to the credentials of an account, on the one `beffroi.notices` sets: by default thirty times, a minute before the first, each wait twice the one before, an hour at most. Every other message, on the one `beffroi.back_channel_logout` sets: by default six times, two seconds before the first, each wait three times the one before, sixty seconds at most |
| `version_raises` | `doctrine://default?table_name=messenger_messages&queue_name=version_raises` | Thirty times, a minute before the first, each wait twice the one before, an hour at most: thirty-one attempts over twenty-five hours |
| `failed`, the failure transport | `doctrine://default?table_name=messenger_messages&queue_name=failed` | |

The failure transport is a queue of the table `messenger_messages` of the database, whatever
`BEFFROI_MESSENGER_DSN` names: a failure transport on the broker that failed is one nobody reads. So is
`version_raises`, so that a raise is a row of the transaction of the change that asks for it, leaving once that
change is committed and never when it rolls back, and its schedule rides out an outage of the database a lane
would not wait for. The contract routes no message to `async_priority_high`.

**The serializer.** `beffroi.messenger.serializer` is the default serializer of every transport, the failure
transport included: what it writes is the subject of [the last section](#what-leaves-the-process-is-sealed).

## What the application writes

**Nothing, for a deployment.** `config/packages/messenger.yaml` declares no transport: every lane is the
database, through the default connection, and a provider runs with no broker, each lane a queue of its own.
A migration creates the table of the queues, as the owner of the tables, and no transport creates it.
`BEFFROI_MESSENGER_DSN` moves every lane to one DSN at once, and keeps them four: `{lane}` in it is where the
name of each lane goes, and a DSN that names no `{lane}` is refused when the transport of a lane is built.

**Its transports, for its tests.** A transport the application declares under the name of a lane keeps its
own settings, the prepended configuration being merged first. It declares them in its test environment alone,
so the lanes of a deployment are queues of the database, and the tests play every lane inside the request that
sent it:

``` yaml title="config/packages/test/messenger.yaml"
messenger:
    transports:
        async_priority_high: 'sync://'
        async_priority_medium: 'sync://'
        async_priority_low: 'sync://'
        async_notifications: 'sync://'
        version_raises: 'sync://'
        failed: 'sync://'
```

The block is under `messenger` and not `framework.messenger`: in Symfony 8.2 the component has an extension
of its own, and a block written under `framework` does not override what `BeffroiExtension` prepends to
`messenger`.

!!! warning "The notifications keep the retry policy of the provider"

    The schedule of the lane, for every message but the notice of a change to the credentials of an account,
    is the one `beffroi.back_channel_logout` sets: `retries`, six by default,
    `retry_delay`, two seconds, `retry_multiplier`, three, and `retry_max_delay`, sixty seconds, with the
    `timeout` of one send, five seconds. These numbers make the budget a logout token is written for: with the
    defaults, waits of 2, 6, 18, 54, 60 and 60 seconds before the six retries, two hundred seconds in all, and
    five seconds for each of the seven sends they count. That budget is the `exp` of the token, and the key
    that signed it stays in the JWK Set at least that long once it retires. It bounds the token and not the
    sending: a client still out of reach when the budget has run out may be sent the token again,
    `retry_max_delay` seconds apart, and what it receives then is past its `exp`.

    No variable routes the notifications to another lane or names another retry service on
    `async_notifications`, so the two figures agree on every deployment of the image. A configuration of the
    application that changed either would keep a provider that works and two figures that disagree: a client
    reached on a retry the budget does not count refuses the token, and the person stays signed in there.
    `beffroi:doctor` says whether they agree. The four numbers of a retry strategy written on
    `async_notifications` change nothing: the service `BeffroiExtension` prepends survives the merge, and the
    component prefers a service to its numbers.

**The notice of a change to the credentials keeps a schedule of its own.** It is worth delivering for as long
as the journal keeps the change, so it follows `beffroi.notices`, set by the
[variables of the notifications](configuration.md#notifications): with the defaults, thirty-one sends over
twenty-five hours, so that a notice reaches the person once a mail server or a provider of texts down for
hours is back.

**What the lane gives up on is an act.** A logout token the lane gives up on is the act
`logout_token.given_up`, and a notice one channel did not deliver in any of its sends is
`credential_change.not_told`, an act of the person, which their page of acts shows.

**A raise that ran out of its attempts waits in the failure transport**, and the version of each person or
group it names, with its last change, stays behind the change of membership until it is retried from there.
`beffroi:doctor` counts those messages by the class their header carries in the clear, without opening one,
and is red while any is left. `messenger:failed:retry` replays them once what failed is mended: a raise made
twice is a version a weak tag tolerates (RFC 9110 §8.8.1).

## The worker

The application runs one worker, which consumes the schedule, then the lanes and the queue of the raises of a
version, the notifications first so that a relying party learns of a logout without waiting behind a batch of
enrichments:

``` bash
bin/console messenger:consume scheduler_beffroi async_notifications async_priority_high version_raises async_priority_medium async_priority_low --time-limit=3600 --memory-limit=256M
```

A worker that names its transports names `version_raises` among them: a raise nobody consumes waits in its
queue, and the versions it would raise stay behind.

One process at a time consumes `scheduler_beffroi`: the steps of the schedule are idempotent, not
concurrent. The lanes may have more consumers than one. A worker asks the key management service once per key
it opens and keeps the key for as long as it lives, which is what keeps the service off the path of every
message.

## What time does on its own

The schedule `beffroi`, which `App\Scheduler\BeffroiSchedule` declares, is one recurring message per step. Its
transport is `scheduler_beffroi`, and `BeffroiExtension` prepends `use_messenger_routing: true` to the
scheduler, so each message is routed by its class like every other: the worker that holds the clock only says
when, and the step is handled on `async_priority_medium`.

| Step | Every | What it does |
|---|---|---|
| `AdvanceKeyLifecycle` | Minute | Stages a successor for every key past its age, activates every staged key whose delay has elapsed, retires every key past its retirement date |
| `SignTheChains` | Five minutes | Signs the head of each [chain of records](persistence.md#the-chained-records), and writes a copy of each signature to the log channel `chain` |
| `ForgetTheRecordsThatAreDead` | Hour | Drops the rows of the protocol that nothing alive needs any more |
| `ForgetTheExpiredArchives` | Hour | Forgets the archives of persons past their week |
| `RemoveUnusedClients` | Hour | Deletes the clients that registered themselves and nobody uses |
| `RefreshTheSamlMetadata` | Hour | Reads again the metadata of the SAML peers of both roles |
| `ForgetTheActsPastTheirRetention` | Day | Walks the chains of the journal and of the disclosures whole, forgets the rows of each past the retention of the journal, in the order of the chain, and signs the cut |
| `ForgetTheChangesPastTheirRetention` | Day | Walks the chain of the history of claims whole, forgets its changes past their retention, in the order of the chain, and signs the cut |
| `RefreshTheAddressDatabases` | Week | Downloads the databases of addresses again, for a deployment that names a licence key |

A deployment whose worker does not consume the schedule rotates nothing on its own, and `beffroi:keys:list
--check` fails on the first key that works past its age with nothing staged behind it, naming the transport
to consume. It signs no chain either, and `beffroi:doctor` is red on a chain last signed more than two passes
ago, ten minutes.

[:beffroi-arrow-right: The rotation of a key](console-commands.md#rotating-a-key)

## What leaves the process is sealed

What a column seals, a queue does not carry in the clear. **The body of every message is a compact JWE**,
sealed to the key the tenant keeps for it, `MESSAGE-SEAL`, under `ECDH-ES+A256KW` and `A256GCM`: what the
table of a transport holds and what waits in the failure transport is worth nothing without the key management
service.

- **The sender asks the key management service for nothing.** It seals to the public half of the newest key
  of that algorithm in service, a staged one included, so the event that announces the first key of a tenant
  is sealed to that key.
- **The consumer opens the key the body names**, by its `kid`, once per process. A body sealed to a key that
  has retired since does not open. A message key is therefore not retired while a message waiting in the
  failure transport is sealed to it, unless an operator forces it or rotates it as compromised, so that
  `messenger:failed:retry` still replays it: [keys](../tenant/keys.md#the-life-of-a-key) says how.
- **The key is never published in the JWK Set**: a key published there would let any reader of the discovery
  document seal a body the provider opens. It rotates like every other key of the tenant.
- **A tenant that holds no such key writes no message at all**, rather than one in the clear, which is why it
  is the first key a tenant is given.

**Four stamps travel in the clear, and the rest is sealed with the body.** A stamp is written in a header
of its own, `X-Message-Stamp-` followed by its class, only when it is read before a body opens or when a body
never does, and none of the four carries anything of the message:

| Stamp | What it says |
|---|---|
| `App\Messenger\TenantStamp` | The slug of the tenant the body opens under |
| `RedeliveryStamp` | How many times the message was retried |
| `BusNameStamp` | The bus a worker hands it to |
| `SentToFailureTransportStamp` | The transport a failure came from |

Beside them, `type` names the class of the message. Every other stamp, of Messenger or of the provider, named
or not, is sealed to the same message key as the body, together, in one header, `X-Message-Sealed-Stamps`:
among them the error details Messenger adds when a handler fails, whose message can name a person. The seal is
bound to the body it was written with, so a seal copied from another message, or from an earlier write of a
message whose body was sealed again, does not open with it. A row of the failure transport therefore says in
the clear what failed, for which tenant, how many times and on which transport, and why only to a process that
opens it with the key management service, `messenger:failed:show` among them. What decides is not a header:
the protected header of the JWE names the tenant as well, and being the authenticated data of the body, a
header swapped on a transport makes the opening fail rather than succeed somewhere else.

**A message that does not open is a failure of that message**, and ends in the failure transport with the
headers it arrived with: a body that is not a JWE, a message written for another tenant than the one the
process serves, a key that has retired, a body that opens as another class than its header names, a seal of
its stamps that does not open or that was written with another body. A header of a stamp, in the clear or
sealed, that does not read back as a stamp of the class it names fails its message at every write, the other
stamps kept, so that the message goes through the retry strategy of its transport; when that header is the
count of its retries, the message goes to the failure transport at once, since retried without its count it
would be retried forever. A header is read with that class alone and what a stamp of Messenger holds besides
scalars, so a row written into the table of a transport builds no other object in the worker. A key
management service that does not answer is a failure of the process and not of the message, and is not turned
into a failed message nobody would replay.
