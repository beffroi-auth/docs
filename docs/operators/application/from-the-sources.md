---
title: From the sources
description: 'The provider run from a working copy of the monorepo where the image cannot run: the PHP it requires, the build, what runs before each start, the PHP settings, the directories that persist, the worker, and the server, FrankenPHP in classic mode or PHP-FPM behind a web server.'
---

# From the sources

[The published image](deployment.md#the-image) is the one to deploy: it is what the project builds and
publishes, and it serves the provider in worker mode. Where a machine or a platform runs no container, the
provider runs from a working copy of the monorepo, and the deployment does itself what the image does. The
reference is the image: `apps/beffroi/Dockerfile` for the build, `apps/beffroi/frankenphp/docker-entrypoint.sh`
for what runs before the server, and `apps/beffroi/frankenphp/conf.d/` for the PHP settings. This page follows
them step by step.

## What the image does for a deployment

| What | In the image | From the sources |
|---|---|---|
| PHP and its extensions | Installed by the `Dockerfile` | [What PHP it needs](#what-php-it-needs) |
| The dependencies, the compiled `.env`, the stylesheet and the assets | Built into the image | [The build](#the-build), at each deployment |
| The migrations, the row of the tenant and the blind indexes | Played by the entrypoint each time the server starts | [Before each start](#before-each-start) |
| The PHP settings | `10-app.ini` and `20-app.prod.ini` | [The PHP settings](#the-php-settings) |
| `var/keys` and the directories beside it | Volumes of the Compose file | [The directories that persist](#the-directories-that-persist) |
| The worker | A second container, restarted by its policy | [The worker](#the-worker), under a supervisor |
| The HTTP server | FrankenPHP in worker mode, inside the `Caddyfile` of the image | [The server](#the-server): FrankenPHP in classic mode, or PHP-FPM behind a web server |
| The bounds of a request, the access log, `gpg` | The `Caddyfile` and a wrapper of the image | [What the image has that this does not](#what-the-image-has-that-this-does-not) |

## What PHP it needs

**PHP 8.4 or later**, which the `composer.json` of the application and of each package requires. The image
is built on PHP 8.5.

| Extension | What asks for it |
|---|---|
| `ctype`, `iconv`, `intl`, `zip` | The `composer.json` of the application |
| `dom`, `libxml`, `mbstring`, `openssl`, `zlib` | The packages beside it, `beffroi/xml-security`, `beffroi/saml2-bindings` and `beffroi/scim` |
| `pdo_pgsql` | No `composer.json`: it is how Doctrine reaches PostgreSQL, the one database the migrations are written for |
| `sodium` | The two sodium backends of the [key management service](key-management.md#the-backends) |

The locked packages require a few more, `xml` and `simplexml` among them. Before the dependencies are
installed, Composer checks the PHP at hand against all of them:

``` bash
composer check-platform-reqs --no-dev --lock
```

Beside those of the table, the image installs four extensions, which no `composer.json` of the repository
requires: `opcache`, which [the PHP settings](#the-php-settings) tune, `apcu`, `gmp` and `uuid`. Several
locked libraries recommend `gmp` or `bcmath`, those that read CBOR, COSE and JOSE among them. The
application runs without `uuid`.

**The Argon2 of that PHP hashes on four lanes.** The provider hashes a password and the secret of a client
with Argon2id on four lanes, the `threads` of `password_hash()`, and its hasher refuses to be built with
fewer (RFC 9106 §4). Which library gives PHP its Argon2 is a choice of whoever built that PHP, and PHP
names it:

``` bash
php -r 'echo PASSWORD_ARGON2_PROVIDER, PHP_EOL;'
```

| `PASSWORD_ARGON2_PROVIDER` | What happens |
|---|---|
| `standard` | The provider hashes. It is what the PHP of the image answers |
| `openssl` | The provider hashes |
| `sodium` | `password_hash()` refuses any number of lanes but one, with `ValueError: A thread value other than 1 is not supported by this implementation` |

On a PHP that answers `sodium`, `beffroi:user:set-password` fails, a person who posts a password to the
login page is answered `500`, and no secret of a client can be hashed.
The discovery document, the JWK Set and the pages answer all the same, and `beffroi:doctor`, which hashes
nothing, answers for every point it looks at. The question is asked of each PHP the deployment runs, the
one that serves requests and the one of the console, before anything else.

**A PHP that answers `sodium` is replaced, as no setting changes its answer.** It was built with neither
`--with-password-argon2` nor `--with-openssl-argon2`. The official Docker images of PHP, the packages of
Debian and the `frankenphp` binary all hash on four lanes. That binary carries a PHP of its own, whatever
the `php` of the machine answers. It is asked the same question, and runs the console too:

``` bash
frankenphp php-cli -r 'echo PASSWORD_ARGON2_PROVIDER, PHP_EOL;'
frankenphp php-cli bin/console beffroi:doctor
```

## The working copy

The application is the `apps/beffroi` directory of the monorepo, and its `composer.json` resolves the
`beffroi/*` packages through path repositories to `../../src/*`: Composer links each one into `vendor/`, so
the whole working copy is on the machine that serves, at the commit the deployment runs, and not
`apps/beffroi` alone. [beffroi-auth/application](https://github.com/beffroi-auth/application), the mirror of
that directory, installs nothing on its own.

``` bash
git clone --branch 0.2.x https://github.com/beffroi-auth/beffroi.git
cd beffroi/apps/beffroi
```

Every command of this page runs from `apps/beffroi`, the directory of the application.

## The build

The build is the one of the stage `frankenphp_prod_builder` of the `Dockerfile`, with `APP_ENV=prod` in its
environment as in the one of every process. `.env` says `dev`: until `composer dump-env prod` has run, a
command that finds no `APP_ENV` in its environment runs in the development environment, whose bundles
`--no-dev` does not install.

``` bash
export APP_ENV=prod
composer install --prefer-dist --no-dev --no-autoloader --no-scripts --no-progress
composer dump-autoload --classmap-authoritative --no-dev
composer dump-env prod
composer run-script --no-dev post-install-cmd
php bin/console tailwind:build --minify --no-debug
php bin/console asset-map:compile --no-debug
```

| Step | What it does |
|---|---|
| `composer install` | Installs the locked dependencies without those of development, and links the packages of `../../src` |
| `composer dump-autoload` | Writes an authoritative class map: a class the map does not hold is not looked for on the disk |
| `composer dump-env prod` | Compiles `.env` into `.env.local.php`, the values a process takes when its environment names none. A real environment variable still wins |
| `composer run-script post-install-cmd` | The three scripts of the application: `cache:clear`, which compiles the container, `assets:install public` and `importmap:install`, which downloads what the import map names |
| `tailwind:build` | Downloads the standalone binary of Tailwind into `var/tailwind`, once, and builds the stylesheet of the pages |
| `asset-map:compile` | Compiles the assets into `public/assets/`, which the server answers without asking PHP |

The build reaches the network, for the dependencies, the scripts of the import map and the binary of
Tailwind. A platform that runs `composer install --no-dev` itself, with or without the scripts, is followed
by the steps it did not run, in this order.

**The configuration files are compiled by the build.** A change to a file under `config/` reaches the
processes with a new build, and a change to an environment variable with a restart:
[configuration](configuration.md). A working copy holds what the image leaves out: the suite of the
application, and the configuration, the routes and the code of the demonstrations and of the lab, each
declared for the development or the test environment alone.

## Before each start

Three commands run before the server starts, each time it starts, as the entrypoint of the image runs them:

``` bash
php bin/console doctrine:migrations:migrate --no-interaction --all-or-nothing
php bin/console beffroi:tenant:synchronize --no-interaction
php bin/console beffroi:user:reindex --when-due --no-interaction
```

- **The migrations first**, as the role that owns the tables. They are written for PostgreSQL and refuse
  any other platform.
- **Then the row of the tenant**, which the command writes from the environment and changes only where the
  environment changed. The provider serves nothing while the row and the environment disagree.
- **Then the blind indexes of the persons**, derived again once per change of what they derive. Until then a
  person whose username is not in its enforced form is found under it as written only, and nobody is created
  or renamed. The status `3` names persons whose username or address an administrator has to change, and
  the start goes on; any other status than `0` is a failure
  ([the blind indexes](console-commands.md#the-blind-indexes)).
- **A start stops when one fails.** The image stops its container there, before FrankenPHP starts: a
  server started past a failed migration serves code the schema does not match, and one started past a
  tenant the command refused answers every request with an error.
- **The server alone runs them.** The worker plays no migration and writes no tenant, and is restarted
  once they have run: a process that booted before a migration changing the type of a column reads that
  column with the type it booted with.

`BEFFROI_MIGRATIONS_DATABASE_URL` is read by the entrypoint of the image and by nothing else. A deployment
whose processes connect as [a role of their own](persistence.md#the-role-the-processes-connect-as) plays
the migrations, then the grant, with `DATABASE_URL` set to the URL of the role that owns the tables:

``` bash
DATABASE_URL='<the URL of the owner>' php bin/console doctrine:migrations:migrate --no-interaction --all-or-nothing
DATABASE_URL='<the URL of the owner>' php bin/console beffroi:database:grant <the role of the processes> --no-interaction
```

## The PHP settings

The image gives PHP `php.ini-production`, then the settings of the application, `10-app.ini`, and those of
production, `20-app.prod.ini`. From the sources, the first file whole and `opcache.validate_timestamps` of
the second are given to PHP wherever the server and the console read their `php.ini`:

``` ini title="php.ini"
expose_php = 0
date.timezone = UTC
apc.enable_cli = 1
session.use_strict_mode = 1
zend.detect_unicode = 0

realpath_cache_size = 4096K
realpath_cache_ttl = 600
opcache.interned_strings_buffer = 16
opcache.max_accelerated_files = 20000
opcache.memory_consumption = 256
opcache.enable_file_override = 1

opcache.validate_timestamps = 0
```

- **`session.use_strict_mode = 1`** has PHP refuse a session identifier it did not issue. It is off by
  default up to PHP 8.5.
- **`expose_php = 0`** keeps the version of PHP out of the answers. A server whose answers carry an
  `X-Powered-By: PHP/<version>` header has not read these settings, which is the quickest way to tell.
- **`opcache.validate_timestamps = 0`** has PHP read a file once: the files change with a build only, so a
  build is followed by a restart of the server and of the worker.

`php --ini` names the files the console reads, which are not always the ones the server reads. The image
also preloads the classes of the container into OPcache, `opcache.preload = /app/config/preload.php` in
`20-app.prod.ini`, a path of the image. The application runs without preloading.

## The directories that persist

The directories of [what the processes share](deployment.md#what-the-processes-share) are directories of
the application, under `apps/beffroi/var`. A build on a new machine, or a working copy checked out again,
starts with none of them, so what persists is mounted there, at the same path for the server, the worker
and the console.

| Directory | What it holds | Without it after a new build |
|---|---|---|
| `var/keys` | The sealed keys of the tenant, its pairwise salt and the signatures of its chains | No key: the JWK Set is empty and the token endpoint answers `500`. Nothing brings them back |
| `var/share` | The caches of the provider: what the guards against replay have seen, and the counts of the limits and budgets | The guards and the counts start again from nothing |
| The directory of the file backend, when `BEFFROI_KMS_DSN` names one | The master key | Nothing that was sealed opens |
| `var/geoip`, `var/webauthn` | What the console downloads | Downloaded again by the commands that wrote it |

`var/keys` is backed up with the database and restored with it:
[what to back up](operating.md#what-to-back-up). The directories may be mounts of a network filesystem, NFS
for instance, as long as it supports file locks: the provider locks a key file while it writes it, and the
write fails when the lock does. The locks between processes are advisory locks of PostgreSQL
(`config/packages/lock.yaml`).
The user the processes run as writes `var/`, where the build also compiled the container, and reads the
rest of the working copy.

## The worker

The worker is the same working copy and the same environment, running the consumer of Messenger on the
schedule, the four lanes and the queue of the raises of a version:

``` bash
php bin/console messenger:consume scheduler_beffroi async_notifications async_priority_high version_raises async_priority_medium async_priority_low --time-limit=3600 --memory-limit=256M
```

- **A supervisor runs it, and starts it again whenever it stops.** The consumer stops by itself after an
  hour, or once it holds 256 MB, and that stop is no failure: a supervisor that restarts a process on a
  failure alone leaves the provider without a worker an hour after it started.
- **One process consumes the schedule.** The lanes may have more consumers than one.
- **It is started last at the first start**, once the tenant holds the key its messages are sealed to, and
  it does not start while `BEFFROI_KMS_DSN` names no key management service.
- **It is restarted after a build**, as any process that loaded the code before it changed.

Without it the provider answers and writes no act to its journal, tells no client and no person anything,
and runs no timed step, the rotation of its keys among them: [the worker](deployment.md#the-worker) and
[what time does on its own](operating.md#what-time-does-on-its-own).

## The environment

The processes read the variables every deployment sets, from their real environment:
[what a deployment sets](configuration.md#what-a-deployment-sets).

``` dotenv
APP_ENV=prod
APP_SECRET=<drawn once and kept>
BEFFROI_ISSUER=https://op.example.com
DEFAULT_URI=https://op.example.com
DATABASE_URL=postgresql://<role>:<password>@<host>:5432/<database>?serverVersion=<version>&charset=utf8
BEFFROI_KMS_DSN=<the key management service>
BEFFROI_KMS_KEY_ID=<its master key>
BEFFROI_REGISTRATION_MODE=initial_access_token
SYMFONY_TRUSTED_PROXIES=<where the proxy connects from>
SYMFONY_TRUSTED_HOSTS=^op\.example\.com$
```

- **The server, the worker and the console read the same values.** A console command run in a shell that
  does not carry them reads those of `.env.local.php`, the issuer and the database of the development
  stack, and no key management service.
- **The variables of the web server do nothing here.** `SERVER_NAME`, `TLS_TERMINATION`, the `CADDY_*`
  variables, `FRANKENPHP_CONFIG`, `FRANKENPHP_WORKER_NUM` and `FRANKENPHP_WORKER_CONFIG` are read by the
  `Caddyfile` of the image, which this deployment does not run.
- **Behind a proxy that terminates TLS, `SYMFONY_TRUSTED_PROXIES` names it** by the addresses or the network
  it connects from. `private_ranges` stands for the private networks and the loopback address, and holds
  no public address: a proxy Symfony does not trust has every `GET` sent to HTTPS without end
  ([behind a proxy](deployment.md#behind-a-proxy)).
- **`SYMFONY_TRUSTED_HOSTS` refuses with `400` a request for any other host**, nothing in front of Symfony
  doing it here.

## The server

### FrankenPHP in classic mode

FrankenPHP serves the application without a `Caddyfile`, from the `public` directory of the application,
on the address and the port the proxy of the deployment reaches:

``` bash
frankenphp php-server --listen 0.0.0.0:8080 --root /srv/beffroi/apps/beffroi/public
```

It answers plain HTTP, and the files of `public/`, the compiled assets among them, without asking PHP. A
proxy in front of it terminates TLS, the specifications requiring HTTPS on every endpoint.

FrankenPHP carries its own PHP. `frankenphp php-cli bin/console` runs the console and the worker on that
same build; a `php` of the machine is another build, with its own extensions, its own settings and its own
Argon2, each checked as [above](#what-php-it-needs).

**Classic mode is not the mode of the image.** The image turns worker mode on with a `worker` block of its
`Caddyfile`, and the runtime of the application, `App\Runtime\Runtime`, acts on it there alone: in a worker
thread of FrankenPHP it boots the kernel once and opens the keys of the tenant before the first request,
and anywhere else it is the runtime of Symfony unchanged. In classic mode:

| | Worker mode, in the image | Classic mode, and PHP-FPM |
|---|---|---|
| The kernel | Booted once per thread, and kept | Booted at each request |
| The keys of the tenant | Opened once per thread, before its first request | Opened at each request that needs one, so the key management service is asked at each of those requests |
| The connection to PostgreSQL | One per thread, held as long as the thread lives | At most one per request being served, for the time of that request |
| `FRANKENPHP_LOOP_MAX`, `FRANKENPHP_WORKER_NUM` | Read | Not read |

So the server holds no connection at rest, and as many as it serves requests at once. The worker holds one,
a console command one while it runs, and the three commands that run before a start one at a time.

**A probe of the platform reaches Symfony directly.** Nothing answers for an unknown host in front of it: a
request for `/` under a host `SYMFONY_TRUSTED_HOSTS` does not name is answered `400`. The request that says
the provider serves is the discovery document, `/.well-known/openid-configuration`, under the host of the
issuer, with `X-Forwarded-Proto: https` from an address `SYMFONY_TRUSTED_PROXIES` names.

### PHP-FPM behind a web server

A web server answers the files of `public/` itself and hands every other request to PHP-FPM, which runs
`public/index.php`. The kernel, the keys and the connection to PostgreSQL are those of classic mode above:
built, opened and held for one request. The repository holds no configuration of such a web server and none
of a pool, and five things are the deployment's to set.

**The Argon2 of the PHP of the pool, before anything else.** The PHP of a pool is a build of its own, and
one whose Argon2 comes from libsodium [cannot hash for the provider](#what-php-it-needs): the pages answer,
and nobody signs in with a password. The question is asked with the `php` of the same build as the pool.
No setting and no variable lowers the four lanes the provider asks for, so a build that answers `sodium` is
replaced by one that does not.

**The front controller.** Every request that names no file of `public/` reaches `public/index.php` with its
path and its query. Under Apache, a file the deployment adds does it, where `AllowOverride` lets it:

``` apacheconf title="public/.htaccess"
FallbackResource /index.php
CGIPassAuth On
```

The `Authorization` header has to reach PHP as the client sent it: the token endpoint reads the secret of a
client there (RFC 6749 §2.3.1), and the endpoints that take an access token read it there (RFC 6750 §2.1).
Apache keeps the header from PHP-FPM unless `CGIPassAuth On` says otherwise, and the token endpoint then
answers `401` to a client whose secret is right.

**The settings a directory can carry.** PHP-FPM reads a `.user.ini` in the directory of the script, for the
settings PHP lets a directory change. Three of [the settings of the image](#the-php-settings) are of that
kind:

``` ini title="public/.user.ini"
session.use_strict_mode = 1
date.timezone = UTC
zend.detect_unicode = 0
```

`expose_php`, the realpath cache and the sizes of OPcache are read from the `php.ini` of the pool alone,
which is written where the platform lets a deployment write it. The console and the worker read no
`.user.ini`: their settings are those of `php --ini`.

**The size of the pool.** A child of the pool serves one request at a time and holds one connection to
PostgreSQL while it does, so `pm.max_children` is the most the server holds. The worker holds one more, a
console command one while it runs, and a redeployment that runs the old pool beside the new one holds the
children of both. Under a role the database holds to five connections, a pool of three leaves one to the
worker and one to a command:

``` ini
pm.max_children = 3
```

**Where the log goes.** In production the application writes its log to the standard error of the process,
`php://stderr` ([the logs](observability.md#the-logs)). In a child of a pool, that stream goes where the
pool sends it, and PHP-FPM discards it unless the pool sets `catch_workers_output = yes`. Where it is
discarded, a request that fails leaves no line anywhere: the `500` is all there is to read, and the
exception is read only by playing the request again in a process whose standard error is at hand. The
worker and the console are processes of their own, whose standard error is the one of what started them.

## What the image has that this does not

The `Caddyfile` of the image, its entrypoint and its wrapper of `gpg` are written for the paths of the
image, `/app` and `/etc/frankenphp`. A deployment from the sources runs none of them, and answers for what
they did:

| In the image | From the sources |
|---|---|
| Caddy bounds a request before PHP reads it: `431` past about 20 KiB of request line and headers, the 16 KiB of `max_header_size` and the margin Go adds, `413` past 2 MiB of body | The bounds are those of the server and of the proxy in front, which the deployment sets itself |
| The access log of Caddy keeps the name of every parameter of the query and no value, nor the value of a ticket in a path | An access log written by another server or by the proxy keeps them: a `login_hint`, an `id_token_hint`, a request object, a ticket |
| `gpg`, which encrypts the mail written to a person who gave an OpenPGP key, starts with its `PATH` and its `GNUPGHOME` and nothing else of the environment | The `gpg` of the machine, when it has one, starts with the environment of the provider, its secrets among them |
| The entrypoint waits for the database, sixty attempts one second apart | The first command that needs the database fails when it does not answer |
| OPcache preloads the classes of the container | No preloading, unless the settings name the file |
| The host that asks for a client certificate, and the site of the administration API, are sites of `mtls.Caddyfile` and `administration.Caddyfile` | Neither is served. This page does not cover them |
| The `HEALTHCHECK` asks the provider for its discovery document | The probe of the platform, told what to ask |

## The first start

The order is the one of [every deployment](../getting-started/the-standalone-application.md#the-first-start-in-order):
the build, the three commands that run before a start, the server, then the keys, a person and a client, and
the worker last. The commands run from `apps/beffroi`, in a shell that carries the environment of the
deployment:

``` bash
php bin/console beffroi:keys:generate --algorithm=MESSAGE-SEAL
php bin/console beffroi:keys:generate
php bin/console beffroi:keys:generate --algorithm=VAPID
php bin/console beffroi:keys:generate --algorithm=SAML-SIGNING
php bin/console beffroi:user:create alice --email alice@example.com
php bin/console beffroi:user:set-password alice
php bin/console beffroi:client:token:issue 'My application'
```

`beffroi:user:set-password` asks for the password on the terminal, and reads it from its standard input, up
to the end of the first line, with `--password-stdin`. It is also the first command that hashes: on a PHP
whose Argon2 comes from libsodium, it is where [the requirement](#what-php-it-needs) shows.

Then two questions that write nothing, and a restart that tells whether `var/keys` persists: after it, the
JWK Set still holds its keys.

``` bash
php bin/console beffroi:keys:list --check
php bin/console beffroi:doctor
curl -s https://op.example.com/jwks
```

[:beffroi-arrow-right: The tenant and its keys](../getting-started/tenant-and-keys.md)
