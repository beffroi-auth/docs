---
title: The tenant and its keys
description: Writing the row of the tenant, generating a signing key, and checking that the key management service can open it.
---

# The tenant and its keys

A provider that cannot sign cannot answer. Two things happen before the first request: the tenant the
variables declare gets its row, and it gets a key.

## The schema

The Doctrine migrations are the application's own, in its `migrations` directory under the namespace
`DoctrineMigrations`. The container that serves HTTP plays them every time it starts, and the console plays
them by hand:

``` bash
bin/console doctrine:migrations:migrate
```

They are played as the role that owns the tables. A deployment whose processes connect as another role names
the owner in `BEFFROI_MIGRATIONS_DATABASE_URL`: the server plays the migrations as that role, then grants the
role of `DATABASE_URL` what the processes serve with `beffroi:database:grant`. By hand, both run with
`DATABASE_URL` set to the URL of the owner: [the role the processes connect as](../application/persistence.md#the-role-the-processes-connect-as).

## The tenant

The tenant is declared by the variables of the deployment, `BEFFROI_ISSUER` and the `BEFFROI_TENANT_*`
variables of [configuration](../application/configuration.md), not created by a command: the issuer is a
property of the deployment. The command writes the row that matches what the variables say.

``` bash
bin/console beffroi:tenant:synchronize
```

It writes what the variables say of the tenant, its name, its look, the claims its people may change of
themselves and the classes it answers with, and prints the tenant it synchronised. The image runs it when its
server starts, right after the migrations; an application run otherwise, [from the
sources](../application/from-the-sources.md#before-each-start), runs it on every deployment, and after
a change of one of those variables. The issuer is the one thing it never changes: every
token a tenant issued names it, so an environment that gives a tenant another issuer is refused, by this
command and by the provider, which serves nothing while its row and its environment disagree. Another issuer
is another tenant, under another slug.

A tenant the command creates holds no person, and is recorded as indexed under the build that created it. The
image then runs `beffroi:user:reindex --when-due` at each start, which derives the blind indexes of the persons
again only when a later build changes what they derive; an application run otherwise runs it after every
upgrade: [the blind indexes](../application/console-commands.md#the-blind-indexes).

## Its first keys

``` bash
bin/console beffroi:keys:generate --algorithm=MESSAGE-SEAL
bin/console beffroi:keys:generate
bin/console beffroi:keys:list
```

**The key the messages are sealed to comes first.** Nothing the provider writes to a transport leaves the
process in clear, and drawing any other key announces its own staging on a transport: on a tenant that does
not hold a `MESSAGE-SEAL` key yet, that announcement has nothing to be sealed to, and the command fails. Then
comes the signing key of the default algorithm, and then a key for each further algorithm the deployment
serves, `SAML-SIGNING` among them for a tenant that speaks SAML.

`beffroi:keys:generate` draws a key, seals it with the key management service `BEFFROI_KMS_DSN` names and
makes it the active key of its algorithm at once. That is the right command for an empty deployment and the
wrong one for a live deployment, where [`beffroi:keys:rotate`](../reference/console-commands.md) replaces a
key without an outage: it stages the new key, publishes it in the JWK Set immediately, and lets it take over
once the staging delay has elapsed, so a client that cached the key set still verifies what it receives.

Check that the keys in use can actually be opened:

``` bash
bin/console beffroi:keys:list --check
```

That opens the keys in use, and the ones about to be, with the key management service, and fails on one it
cannot open or one that has worked past its age with nothing staged behind it. It is worth running in a
deployment pipeline: a key the provider cannot open is an outage at the first token request, not at the
next rotation.

A key works for an age, ninety days unless `BEFFROI_KEY_AGE` says otherwise, counted from the moment it became
active, and a year for the SAML signing key, whose family has figures of its own, `BEFFROI_SAML_KEY_AGE` among
them. Reaching it is not an outage either: a timed step stages a successor without anybody asking for one.
That is what `--check` reports of an active key, in one of three answers: it has not worked past its age, it
has and a successor is staged behind it, or it has and nothing is staged. The last one fails the run, because
a planning that has stopped looks exactly like that from outside.

## A user

``` bash
bin/console beffroi:user:create alice --email alice@example.com
bin/console beffroi:user:set-password alice
```

The subject the clients will know Alice by is generated and stable. You pass `--subject` only when you are
importing an identity that already has one somewhere else.

`beffroi:user:set-password` asks for the password twice on the terminal, and sets nothing when the two
differ. Where there is no terminal, in a script or in a shell that has none, `--password-stdin` reads the
password from the standard input, up to the end of the first line:

``` bash
printf '%s\n' "$PASSWORD" | bin/console beffroi:user:set-password alice --password-stdin
```

With `--no-interaction` and without that option, the command sets nothing and names the option.

[:beffroi-arrow-right: Keys, in full](../tenant/keys.md)
