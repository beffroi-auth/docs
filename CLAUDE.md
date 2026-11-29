# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

The public documentation of Beffroi, an identity provider for the Symfony ecosystem. It documents the
application `beffroi/beffroi`, which is the provider and alone carries the Symfony integration, and the pure-PHP
packages it is built on: `beffroi/core` (identity), `beffroi/oidc` (OAuth 2.0 and OpenID Connect),
`beffroi/saml` (SAML 2.0) and the three packages under it, and `beffroi/scim` (SCIM 2.0). There is no bundle:
nothing installs the provider inside another application. SCIM is half built: its package and its endpoints,
served behind their switch, exist, and the resources a directory writes are not built, which its pages say.

The site is four documentations, one per reader, each a tab of its own after the home and the pages of
the project:

| Directory | Its reader |
|---|---|
| `docs/developers/` | Whoever writes an application that signs people in with Beffroi, a resource server that reads its tokens, or code on its packages |
| `docs/operators/` | Whoever installs an instance, sets it through its environment and keeps it running, with the tenants, keys and SAML partners the environment declares |
| `docs/administrators/` | Whoever administers the tenants of an instance and their people, through the administration API and its terminal client |
| `docs/users/` | A person with an account at a tenant: signing in, their means of signing in, what they allowed, what is held about them |

The code lives in `beffroi-auth/beffroi`, cloned at `~/Projects/idp/code`. Its design, its decisions and its
spikes live in `beffroi-auth/design`, cloned at `~/Projects/idp`. **Neither of those is this repository, and
neither is the audience of this one**: `design` is internal and in French, this site is public and in
English.

A static site built with MkDocs and Material for MkDocs, published on GitHub Pages, one version per branch
through mike. `README.md` has the commands.

## Non-negotiables

- **A page states the present state, as if it had always been so.** It never tells how it got there: no
  "was renamed", no "since version X this is", no amendment appended under a section. When something
  changes, the page is rewritten and the previous version lives in the git history.
- **A figure, a default, a limit, a route or an option on a page is the one the code applies.** Read it in
  `~/Projects/idp/code` before writing it here. Never infer an option name, a command signature or a claim
  from what would be reasonable.
- **What is not written yet says so.** `status: draft` in the front matter, and a stub that states the
  subject of the page and the specification it follows. Never a page that sounds finished and is not, and
  never a sentence invented to fill one.
- **A page belongs to one documentation**, the one whose reader acts on what it says. A fact that two
  readers need is written once, in the page of the one who acts on it, and the other page links it: the
  page of an operator says what the tenant allows, the page of a user says what the person does with it.
- **None of the readers is the team that writes Beffroi.** No spike number, no decision number, no issue
  number, no internal date, no name of a person on any page.
- **Specifications are cited by number and section** on the pages for developers, operators and
  administrators: `RFC 9449 §4.3`, `OIDC Core §3.1.3.7`.
- **English, full sentences, no dash used as punctuation** (no em dash, no en dash). Same house style as
  the design repository, in the other language.

## The shape of a page

```markdown
---
title: The title in the navigation and in the browser tab
status: draft          # only while the page is a stub
description: One sentence, used by search engines and by the social card.
---

# The title again

...
```

- One page, one subject, named by its title. The navigation in `mkdocs.yml` is the table of contents, and a
  page absent from it fails the build.
- Internal links are relative paths to the `.md` file (`../tenant/keys.md`), never to the built URL.
- Hints are Material admonitions, not GitBook `{% hint %}` blocks, and there are three: `!!! note` (or
  `info`, `tip`), `!!! warning` and `!!! danger`. Each one shows its word above its title.
- Tabs for alternatives the reader chooses between (`=== "On your machine"`), a table for facts.
- A code block carries its filename when the reader has to put it somewhere:
  ` ```yaml title="config/packages/beffroi.yaml" `.

## The pages for users

- They speak to the person, as "you". That person may not know the provider is called Beffroi, since the
  sign-in pages show the look of their organisation: the tenant is "your organisation".
- Every page, heading, button and message is quoted with the words of the English catalogue of the
  application, so that the reader recognises what they see.
- No environment variable, route, class, command, configuration key or specification section. What the
  organisation decides is said as such ("if your organisation allows it"), and how it is set belongs to
  the documentation for operators or for administrators.

## Adding a page

1. Write `docs/<documentation>/<section>/<page>.md` with the front matter above, in the documentation of
   its reader.
2. Add it to `nav:` in `mkdocs.yml`, under the tab of that documentation, in the place the reader would
   look for it.
3. `make check`. Strict mode fails on a broken link, a missing anchor, a page outside the navigation and a
   navigation entry without a page.

A page that moves keeps its address: its former path goes to `redirect_maps` in `mkdocs.yml`, pointing at
the new one.

## The look

The site follows the brand guidelines of Beffroi, v1.0. The kit lives in the private repository
`beffroi-auth/brand`, cloned at `~/Projects/idp/Design`. There, `v1.0/Charte Graphique.md` states every rule
as text, and its section on the documentation (p. 47) is the one this site follows.

`docs/assets/stylesheets/beffroi.css` applies them on top of Material. Its first blocks are the tokens: the
brand colours, then the roles they play on paper and on ink. Change a value there and the whole site
follows; do not add a hex value further down the file.

- Light by default. The ink scheme follows the rules of the dark grounds: paper text, cold light for
  accent text.
- One accent, ultramarine: the active page, the primary button, the note, the square of a label. Accent
  text on paper is accent ink.
- Chakra Petch for headings and buttons, Archivo for every sentence, Martian Mono for labels and code. All
  three are served from `docs/assets/fonts`, never from a third party.
- Corners cut at 45 degrees, north-east and south-west, never rounded; 2 px rules; no shadow, glow or
  gradient.
- The lockup in the header carries the name, so a heading never spells it.
- The icons of a page come from the brand's set: copy the file from `Icones/svg/currentColor/` in the kit
  to `docs/overrides/.icons/beffroi/` and write `:beffroi-<name>:`. Third-party logos, GitHub or
  Packagist, keep their own.
- A page never says Beffroi is certified: the provider passes the OpenID conformance suite, and
  `the-project/conformance.md` says which plans.
- The logo, the favicons, the share image and the fonts are copies of files of the kit, never redrawn.

## Versions

A branch is a version of the packages: `0.1`, `0.2`, `1.0`, `1.x`. A push publishes it under its own name,
and the newest branch also carries `latest`, which the root redirects to. `edit_uri` in `mkdocs.yml` names
the branch, so it changes when a branch is created. A fix that applies to several versions is merged
forward.

## What not to do here

- Do not copy pages from `~/Projects/idp/docs`. That is the design repository: French, internal, and it
  answers a different question. A page here is written for whoever installs the thing.
- Do not document something the code does not do yet without saying it does not.
- Do not add a plugin or a theme feature without pinning it in `requirements.txt`.
