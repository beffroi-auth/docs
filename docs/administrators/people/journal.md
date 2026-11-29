---
title: Journal
description: The acts written in the name of a person, who did each one, and how the administration API and the terminal client read them.
---

# Journal

Every act done in the name of a person is written to their journal: a sign-in, a refused attempt, the tokens a
client was issued, a change of their account, a read an administrator made of them. Each act names its author, and
the journal keeps it for as long as the deployment keeps an act ([the
journal](../../operators/application/observability.md#the-journal)). An act that names no person, such as a refused
pushed request or a spent load budget, is in nobody's journal: the Monitoring section of the [terminal
client](../terminal-client.md#the-sections) counts it by its name.

## Reading it

`GET /users/{id}/journal` of the administration API answers the last fifty acts of the person, the most recent
first, and the key `j` of the [Users section](../terminal-client.md#users) of the terminal client reads the same.
Reading them is an act of the person, `administration.journal_read`, which names you, and spends one person of [your
budget](../terminal-client.md#how-many-persons-you-read). An identifier no person of the tenant holds answers `404`.

Each act is an object of the list `acts`:

| Member | What it holds |
|---|---|
| `id` | The identifier of the row |
| `act` | The name of the act, such as `user.authenticated`, `authentication.failed` or `person.described` |
| `occurred_at` | When it happened, in UTC, as `2026-01-31T09:30:00Z` |
| `client` | The client it concerns, by the identifier it was registered under: the application a token was issued to, or the client an administrator read the person through. `null` when it concerns none |
| `author` | [Who did it](#who-did-it), `null` for an act that names nobody |
| `provenance` | Where it came from: `address`, `user_agent` and `place`, each `null` when it was not recorded |

The journal also keeps the reason a refusal was written with and the method it refused, such as
`disallowed_character` and `pwd`. Neither is in the answer.

## Who did it

`author` is an object whose `kind` says who did the act, with what names the author among their kind:

| `kind` | Who | Named by |
|---|---|---|
| `person` | The person, through their browser: signing in and proving again, their credentials, their account, their consents, their archive, a logout they asked through an application | Nothing more |
| `administrator` | An administrator of the tenant, through the administration API: each read and each change, and a read refused past the budget | `subject`, the subject of their account |
| `client` | A client, at an endpoint where it authenticated or presented a token it was issued: tokens issued or refreshed, a code replayed, introspection, UserInfo, revocation | `client_id` |
| `directory` | A [directory](../scim/directory.md), for what it writes | `name`, the name the deployment declares it under |
| `upstream` | An upstream identity provider, at a sign-in through it: the person it created, and the memberships it grants or takes away | `name`, the name the deployment declares it under, the entity ID of an upstream SAML identity provider |
| `unauthenticated` | A caller nobody authenticated: a refused attempt to sign in as the person | Nothing more |
| `host` | The provider itself: its console, whoever runs the command, its timed steps, and a rule of its own, such as a password hashed again, a credential the floor of the tenant forgot, or a session another person's sign-in ended | Nothing more |

``` json
{
  "id": "0199f1c2-7b3a-7c4d-9e5f-1a2b3c4d5e6f",
  "act": "person.described",
  "occurred_at": "2026-01-31T09:30:00Z",
  "client": null,
  "author": {"kind": "administrator", "subject": "248289761001"},
  "provenance": {"address": "203.0.113.7", "user_agent": "beffroi-tui", "place": null}
}
```

The terminal client writes the author in the column `Done by`: the word of its kind, `the person`, `administrator`,
`application`, `directory`, `identity provider`, `not signed in` or `the host`, followed by what names it, such as
`administrator 248289761001`.

**An act written before acts named their author** names an administrator, read back as
`{"kind": "administrator", "subject": …}`, when one did it, and otherwise nobody: its `author` is `null`, and the
terminal client shows `-`. Its provenance says where it came from, and an act without an address came from the
provider itself, its console or its schedule.

## Acts to know

| Act | Done by | What it says |
|---|---|---|
| `authentication.failed` | `unauthenticated` | A sign-in as the person was refused, whatever the reason |
| `person.created` | `administrator`, or `host` at the console | The person was created |
| `person.provisioned` | `upstream` | An upstream provider created the person at their first sign-in through it |
| `person.described` | `administrator`, or `host` for `beffroi:user:rename` | Their username or their claims changed, by the names of what changed and never a value |
| `group_membership.added`, `group_membership.removed` | `administrator`, `host` at the console, or `upstream` at a sign-in | They were added to a group or taken out of one, whatever the source of the membership ([groups](groups.md#what-a-provider-asserts)) |
| `session.ended` | Whoever ended it | A session of theirs ended ([ending one](authentication-sessions.md#ending-one)) |
| `session_tokens.revoked` | Whoever ended the session | A client lost, with the session, refresh tokens or opaque access tokens that still served: one act per client, which names it |
| `logout_token.issued`, `logout_token.given_up` | Whoever ended the session | A client was sent a logout token for the session, or the provider gave up sending one |
| `administration.person_read` and the other reads of `administration.*` | `administrator` | An administrator read the person, their sessions, their journal, their consents or their membership of a group |
