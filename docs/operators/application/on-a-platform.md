---
title: The image on a platform
description: 'What the published image needs from a platform that is not Docker Compose on one host: directories that persist, a second process for the worker, the proxy, the probe, and the connections to PostgreSQL.'
---

# The image on a platform

The published image, `ghcr.io/beffroi-auth/beffroi`, is run by
[`compose.prod.yaml`](../getting-started/the-standalone-application.md#the-compose-file-of-the-image) on one
host. That file is not part of the image: it gives the image what the image does not carry, and an
orchestrator, a container service or a platform that runs the image another way gives it the same things.
The image itself is run unchanged, with its entrypoint and its command.

## What Compose gives the image

| What | In `compose.prod.yaml` | Without it |
|---|---|---|
| `var/keys`, kept and seen by every process | The volume `keys_data`, mounted on the server and on the worker | The keys of the tenant go with the container: in the one that replaces it, the JWK Set is empty, and the token endpoint and the sign-in answer `500` |
| `var/kms`, under the file backend | The volume `kms_data` | The master key goes with the container, and nothing it sealed opens |
| `var/share` | The volume `share_data` | The guards against replay and the counts of the limits forget with each container replaced, and two containers each hold their own |
| `var/geoip`, `var/webauthn` | A volume each | What they hold is downloaded again |
| The worker | A second service of the same image, with the same volumes and a restart policy | No act of the journal, no notification, no timed step |
| PostgreSQL | The service `database` | A database the platform provides |
| TLS | Caddy, which obtains the certificate of `SERVER_NAME`, on ports 80 and 443 | The proxy of the platform, and `TLS_TERMINATION=proxy` |
| The health of the server | Docker, which runs the `HEALTHCHECK` of the image | The probe of the platform, which asks what it is told to |
| The issuer and the URL of the database | Written from `SERVER_NAME` and the `POSTGRES_*` variables | `BEFFROI_ISSUER`, `DEFAULT_URI` and `DATABASE_URL`, each written whole |

## The directories that persist

**`var/keys` comes first.** The sealed keys of the tenant, its pairwise salt and the signatures of its
chains are files of `/app/var/keys`, a path no variable moves, so the platform mounts something that
persists there, on the server and on the worker alike. It is as much a part of the deployment as the
database, and is backed up and restored with it.

!!! danger "A container with nothing mounted on `/app/var/keys`"

    The first start works, the keys are drawn, the discovery document answers and a person signs in. The
    keys are then lost with the container, at the first redeployment that replaces it: the JWK Set answers
    `{"keys":[]}`, the token endpoint and the sign-in answer `500`, and no command brings back what the
    keys signed or sealed. A platform that gives a container no directory that persists cannot run the provider.

**Then `var/share`**, where the provider remembers the assertions, request objects and DPoP proofs it has
seen and counts the attempts at a password or a code. **Then `var/kms`**, for a deployment that seals with
the file backend, which keeps its master key there. `var/geoip` and `var/webauthn` hold what a command
downloads again. [Which directories persist](deployment.md#which-directories-persist) says what a restart
without each one loses.

The processes run as `www-data`, uid 33: what the platform mounts is readable and writable by that uid. In
the image, group 0 holds on `var/` what `www-data` holds, for a platform that runs a container under a uid
it draws itself.

## The worker is a second process

The server answers requests and nothing else. The worker is a second container of the same image, with the
same environment and the same directories, whose command is the consumer:

``` bash
bin/console messenger:consume scheduler_beffroi async_notifications async_priority_high version_raises async_priority_medium async_priority_low --time-limit=3600 --memory-limit=256M
```

It stops by itself after an hour, or once it holds 256 MB, and that stop is no failure: what runs it starts
it again whenever it stops, as the restart policy of the Compose file does. One worker consumes the schedule.
It mounts `var/keys` as the server does, since it rotates the keys the server signs with, and it has no use
for the health check of the image, which asks Caddy: [the worker](deployment.md#the-worker).

A deployment without a worker still answers: the discovery document is served and a person signs in. What
the worker does is what does not happen:

- **No act is written to the journal.** The events wait in their lane, `async_priority_low`, for as long as
  nothing consumes it.
- **Nobody is told anything.** No logout token reaches a client, no backchannel request is notified, no web
  push, mail or text leaves.
- **No version is raised on the other side of a change of membership.** The raise waits in `version_raises`.
- **No timed step runs.** A key that has worked its age gets no successor, no chain is signed, nothing is
  forgotten at the end of its retention, and the metadata of the SAML peers and the databases of addresses
  are not refreshed ([what time does on its own](operating.md#what-time-does-on-its-own)).

`beffroi:statistics` gives the messages waiting in each lane, which is where a worker that does not run
shows: [`beffroi:doctor` does not look at the lanes](operating.md#when-something-fails).

## The environment

Compose writes the issuer and the URL of the database from `SERVER_NAME` and the `POSTGRES_*` variables.
Without it, the two processes are given each variable whole, the same values on both:

``` dotenv
APP_SECRET=<drawn once and kept>
BEFFROI_ISSUER=https://op.example.com
DEFAULT_URI=https://op.example.com
DATABASE_URL=postgresql://<role>:<password>@<host>:5432/<database>?serverVersion=<version>&charset=utf8
BEFFROI_KMS_DSN=<the key management service>
BEFFROI_KMS_KEY_ID=<its master key>
BEFFROI_REGISTRATION_MODE=initial_access_token
```

The image sets `APP_ENV=prod` itself. The server takes what Caddy and Symfony read behind the proxy of the
platform, and the number of its threads when the database counts its connections:

``` dotenv
SERVER_NAME=op.example.com:8080
TLS_TERMINATION=proxy
SYMFONY_TRUSTED_PROXIES=127.0.0.1,203.0.113.0/24
SYMFONY_TRUSTED_HOSTS=^op\.example\.com$
FRANKENPHP_WORKER_NUM=2
```

- **`APP_SECRET` is drawn once and kept.** Every data key is bound under it: replaced alone, it leaves the
  personal data sealed in the database unreadable.
- **The key management service is a service, or a key.** The file backend keeps its key in a directory,
  `var/kms`, which persists as `var/keys` does. Where the platform has no place for it, the sodium key is
  written in the DSN, and whoever reads the environment of the container holds it:
  [the backends](key-management.md#the-backends).
- **No client exists until `BEFFROI_REGISTRATION_MODE` names a mode**, the image declaring none.
- **A secret may be a file**, where the platform mounts its secrets as files: the `_FILE` twin of the
  variable names it ([a secret in a file](configuration.md#a-secret-in-a-file)).

Every other variable is in [configuration](configuration.md).

## Behind the proxy of the platform

- **`TLS_TERMINATION=proxy` serves plain HTTP**, which is what a proxy that terminates TLS sends. Without
  it, Caddy terminates TLS itself and obtains a certificate for `SERVER_NAME`.
- **`SERVER_NAME` names the host the proxy asks for, and the port when it is not 80.** `op.example.com:8080`
  serves `http://op.example.com:8080`, for a platform that reaches the container on port 8080. The issuer
  names no port. `:8080` alone answers every host.
- **`SYMFONY_TRUSTED_PROXIES` names where the proxy connects from**, and the loopback address beside it.
  `private_ranges` covers a proxy on a private network. The load balancer of a platform may reach the
  container from public addresses, which `private_ranges` does not hold: every `GET` is then answered with a
  redirection to the same address over HTTPS, without end. The platform documents the addresses or the
  network its proxy connects from, and the variable names them.
- **`SYMFONY_TRUSTED_HOSTS` refuses with `400` a host that is not the one of the issuer**, which matters
  under `SERVER_NAME=:8080`, where Caddy lets every host through.

[:beffroi-arrow-right: Behind a proxy, in full](deployment.md#behind-a-proxy)

## What the probe of the platform sees

The `HEALTHCHECK` of the image is an instruction to Docker, and a platform that probes a container its own
way does not run it. What such a probe asks decides what it learns:

| The probe asks | What answers |
|---|---|
| `/`, under a host `SERVER_NAME` does not name, such as the address of the container | Caddy, with an empty `200`, whatever the provider does: the probe passes on a provider that answers `500` to every request |
| The discovery document, `/.well-known/openid-configuration`, under the host of the issuer and with `X-Forwarded-Proto: https` | The provider, with `200` and a body once the kernel accepts its configuration, the database answers and the row of the tenant is written. From an address `SYMFONY_TRUSTED_PROXIES` does not name, the answer is a redirection to HTTPS |

A platform whose probe takes a path, a host and a header is given the second. One that takes none of them
says that the container listens, and nothing of the provider: `/usr/local/bin/docker-healthcheck`, run in
the container, asks the question of the image and ends with a failure when the answer is no, and
[`beffroi:doctor`](operating.md#when-something-fails) and `beffroi:keys:list --check` say the rest.

[:beffroi-arrow-right: The health check of the image](deployment.md#the-health-check)

## The connections to PostgreSQL

A managed database may limit the connections of a role well below the 100 PostgreSQL allows by default.
The server holds one per thread of its worker, 4 unless `FRANKENPHP_WORKER_NUM` names another number, the
worker one, a console command one while it runs, and a platform that starts the new container before it
stops the old one holds the connections of both servers at once. Under a limit of five, a server of two
threads, its worker and a second server during a redeployment hold all five:
[the connections to PostgreSQL](deployment.md#the-connections-to-postgresql).

The migrations are played as the role of `DATABASE_URL` unless `BEFFROI_MIGRATIONS_DATABASE_URL` names the
role that owns the tables, which supposes a database where a second role can be created:
[the role the processes connect as](persistence.md#the-role-the-processes-connect-as).

## The first start

The order is the one of [every deployment](../getting-started/the-standalone-application.md#the-first-start-in-order):
the server first, then the keys, the key messages are sealed to before any other, then a person and a
client, and the worker last. The server waits for the database, plays the migrations, writes the row of
the tenant and derives the blind indexes when they are due, as it starts. The commands then run in a
shell of its container, from `/app`:

``` bash
bin/console beffroi:keys:generate --algorithm=MESSAGE-SEAL
bin/console beffroi:keys:generate
bin/console beffroi:keys:generate --algorithm=VAPID
bin/console beffroi:keys:generate --algorithm=SAML-SIGNING
bin/console beffroi:user:create alice --email alice@example.com
bin/console beffroi:user:set-password alice
bin/console beffroi:client:token:issue 'My application'
bin/console beffroi:keys:list --check
```

`beffroi:user:set-password` asks for the password on the terminal. In a shell that has none, it reads it
from its standard input, up to the end of the first line, with `--password-stdin`.

Then comes the test that tells a deployment that holds from one that only started: redeploy, so that a new
container replaces the first, and read the JWK Set again. Restarting the same container proves nothing: it
keeps its files, with or without a volume.

``` bash
curl -s https://op.example.com/jwks
```

A key set that still holds its keys says `var/keys` persists. `{"keys":[]}` says it does not.
