---
title: Endpoints
description: Every route of the provider, its method, the plane it belongs to and the specification it answers.
---

# Endpoints

Paths are relative to the issuer, at whose root the application imports the routes of the provider, and the
paths of the [administration plane](#the-administration-plane) to the host of the administration API. A
deployment whose issuer is `https://op.example.com` serves the token endpoint at
`https://op.example.com/token`. The root itself, `/`, is `beffroi_interaction_home`, a route of the application
that sends a browser to the home of its account.

Every route name of the provider carries its plane. `beffroi_protocol_*` is server to server, called by a
client or a resource server; `beffroi_interaction_*` is a browser, where a person reads a page and answers;
`beffroi_administration_*` is the administration API of the tenant, served on a host of its own. The
`BEFFROI_PLANE` environment variable restricts a process to its planes, so an interaction never reaches a
machine that only serves the protocol, and the other way round. One more route of the application carries the
interaction plane, as the root does: `POST /theme`, `beffroi_interaction_theme`, where a visitor chooses the
theme of the pages.

## The protocol plane

| Method | Path | Route | Specification |
|---|---|---|---|
| `GET` | `/.well-known/openid-configuration` | `beffroi_protocol_discovery` | OIDC Discovery 1.0 §4 |
| `GET` | `/.well-known/oauth-authorization-server` | `beffroi_protocol_authorization_server_metadata` | RFC 8414 |
| `GET` | `/jwks` | `beffroi_protocol_jwks` | RFC 7517 |
| `POST` | `/token` | `beffroi_protocol_token` | RFC 6749 §3.2 |
| `GET` `POST` | `/userinfo` | `beffroi_protocol_userinfo` | OIDC Core §5.3 |
| `POST` | `/introspect` | `beffroi_protocol_introspection` | RFC 7662, RFC 9701 |
| `POST` | `/revoke` | `beffroi_protocol_revocation` | RFC 7009 |
| `POST` | `/par` | `beffroi_protocol_pushed_authorization_request` | RFC 9126 |
| `POST` | `/device_authorization` | `beffroi_protocol_device_authorization` | RFC 8628 §3.1 |
| `POST` | `/backchannel_authentication` | `beffroi_protocol_backchannel_authentication` | CIBA Core §7 |
| `POST` | `/register` | `beffroi_protocol_client_registration` | RFC 7591 |
| `GET` | `/register/{client_id}` | `beffroi_protocol_client_configuration_read` | RFC 7592 §2.1 |
| `PUT` | `/register/{client_id}` | `beffroi_protocol_client_configuration_update` | RFC 7592 §2.2 |
| `DELETE` | `/register/{client_id}` | `beffroi_protocol_client_configuration_delete` | RFC 7592 §2.3 |
| `GET` | `/mail/pgp-keys` | `beffroi_protocol_mail_pgp_keys` | RFC 3156 §7: the OpenPGP key the tenant signs its mail with, then the keys it replaced, newest first, so that a mail signed before a replacement still verifies; `404` for a tenant that holds none |
| `GET` | `/mail/smime-certificate` | `beffroi_protocol_mail_smime_certificate` | RFC 8555 §9.1: the certificate the tenant signs its S/MIME mail with, then the chain above it; `404` for a tenant that holds none |

The endpoints a deployment announces are the ones the application wires and its configuration turns on. The
discovery document is built from what is wired, never from a list kept beside it, so an endpoint the
configuration does not turn on, the registration endpoint without a registration `mode` for one, is not
advertised.

## The interaction plane

| Method | Path | Route | What it is |
|---|---|---|---|
| `GET` `POST` | `/authorize` | `beffroi_interaction_authorize` | The authorization endpoint, OIDC Core §3.1.2 |
| `GET` `POST` | `/login` | `beffroi_interaction_login` | Where a person proves who they are |
| `POST` | `/login/address` | `beffroi_interaction_login_address` | The address typed first, on a tenant that federates domains to upstream identity providers |
| `GET` `POST` | `/login/code` | `beffroi_interaction_login_code` | The second factor, when one is asked for |
| `POST` | `/login/passkey/options` | `beffroi_interaction_passkey_login_options` | The assertion options of a passkey ceremony |
| `POST` | `/login/passkey` | `beffroi_interaction_passkey_login` | The assertion itself |
| `GET` `POST` | `/consent` | `beffroi_interaction_consent` | What a client is asking for, and the answer |
| `GET` `POST` | `/logout` | `beffroi_interaction_logout` | RP-initiated logout, OIDC RP-Initiated Logout 1.0 |
| `GET` `POST` | `/device` | `beffroi_interaction_device` | Where the code shown by a device is confirmed, RFC 8628 §3.3 |
| `GET` | `/initiate-login` | `beffroi_interaction_initiate_login` | Third party initiated login, OIDC Core §4 |
| `GET` | `/enrol/{ticket}/{value}` | `beffroi_interaction_enrolment_ticket` | The page an enrolment ticket opens, where a person poses a passkey without a session |
| `POST` | `/enrol/{ticket}/{value}/options` | `beffroi_interaction_enrolment_ticket_options` | The creation options of that passkey |
| `POST` | `/enrol/{ticket}/{value}` | `beffroi_interaction_enrolment_ticket_enrol` | The passkey itself, which spends the ticket |
| `GET` | `/password/{ticket}/{value}` | `beffroi_interaction_password_ticket` | The page a password ticket opens, where a person poses a new password without the one in use and without a session |
| `POST` | `/password/{ticket}/{value}` | `beffroi_interaction_password_ticket_set` | The password, typed twice, which spends the ticket and ends every session of the person |
| `GET` | `/two-factor/{ticket}/{value}` | `beffroi_interaction_totp_ticket` | The page a ticket for an authenticator application opens, where a person sets one up in place of the one they hold, without a session |
| `POST` | `/two-factor/{ticket}/{value}` | `beffroi_interaction_totp_ticket_enrol` | The first code of that application, which spends the ticket, revokes the application held and ends every session of the person |
| `POST` | `/locale` | `beffroi_interaction_locale` | The language a visitor chose for the pages |

### The account pages

A person reads what the provider holds of them, and takes it back, without an administrator. Each page
belongs to no client and to no interaction, and each one but the home refuses a browser that holds no
session rather than sending it to a login.

| Method | Path | Route | What is on it |
|---|---|---|---|
| `GET` | `/account` | `beffroi_interaction_account` | One card per page below, with what the account holds there |
| `GET` `POST` | `/account/approvals` | `beffroi_interaction_account_approvals` | What somebody is waiting on an answer for now, CIBA Core §7.1 |
| `GET` | `/account/profile` | `beffroi_interaction_account_profile` | What the provider holds of this person, one line per claim |
| `GET` | `/account/profile/changes` | `beffroi_interaction_account_profile_changes` | What those claims said before, when they changed, and whether the person or an administrator changed them |
| `GET` | `/account/addresses/{claim}/confirmation` | `beffroi_interaction_account_address_confirmation` | Where the person types the code sent to an address of theirs |
| `GET` | `/account/addresses/{claim}/{confirmation}/{value}` | `beffroi_interaction_account_address_link` | The page the link of a confirmation opens, which confirms nothing until its form is sent |
| `GET` | `/account/mail-encryption` | `beffroi_interaction_account_mail_encryption` | Whether the mail of the provider is encrypted to this person, and to what |
| `GET` | `/account/password` | `beffroi_interaction_account_password` | When the password was last written, and the form that replaces it |
| `GET` | `/account/passkeys` | `beffroi_interaction_account_passkeys` | The passkeys of this person, with their names, dates and state |
| `GET` | `/account/two-factor` | `beffroi_interaction_account_two_factor` | The second factor, and the backup codes that go with it |
| `GET` | `/account/two-factor/enrol` | `beffroi_interaction_account_two_factor_enrolment` | The two steps of a TOTP enrolment, the key and the first code |
| `GET` | `/account/consents` | `beffroi_interaction_account_consents` | One line per client this person agreed to, with the scopes, the claims by name and the authorization details it holds |
| `GET` | `/account/applications/{id}` | `beffroi_interaction_account_application` | What one of those applications holds, behind its line |
| `GET` | `/account/sessions` | `beffroi_interaction_account_sessions` | Where this person is signed in, and what each session proved |
| `GET` | `/account/acts` | `beffroi_interaction_account_acts` | What happened to the account: who signed in and how, the refused attempts, what signed out, what changed of the account and of its means of signing in, the consents given and taken back, what the person did of their own record, and what an administrator of their organisation consulted or changed of them |
| `GET` | `/account/notifications` | `beffroi_interaction_account_notifications` | The browsers the provider can reach by web push |
| `GET` | `/account/archive` | `beffroi_interaction_account_archive` | The file holding everything the provider knows of them |
| `GET` | `/account/archive/file` | `beffroi_interaction_account_archive_file` | That file, downloaded as it was built |

An action is taken where it is read, so each page posts to a route of its own. A form answers `303 See
Other` towards the page it came from, accepted or refused, which is what RFC 9110 §15.4.4 says of a
response to a POST that is not its result: a reload reads a page again instead of sending the form a
second time. Three answers are the response itself rather than a redirection, each one read once: the
backup codes that end an enrolment, the notice that the session this browser was reading on has ended, and
the archive wrapped under a passphrase, which is the file.

| Method | Path | Route |
|---|---|---|
| `POST` | `/account/profile/{claim}` | `beffroi_interaction_account_profile_describe` |
| `POST` | `/account/addresses/{claim}/confirmation` | `beffroi_interaction_account_address_confirmation_send` |
| `POST` | `/account/addresses/{claim}/confirmation/code` | `beffroi_interaction_account_address_confirmation_code` |
| `POST` | `/account/addresses/{claim}/{confirmation}/{value}` | `beffroi_interaction_account_address_link_confirm` |
| `POST` | `/account/mail-encryption` | `beffroi_interaction_account_mail_encryption_give` |
| `POST` | `/account/mail-encryption/remove` | `beffroi_interaction_account_mail_encryption_remove` |
| `POST` | `/account/password` | `beffroi_interaction_account_password_change` |
| `POST` | `/account/passkeys/options` | `beffroi_interaction_account_passkeys_options` |
| `POST` | `/account/passkeys` | `beffroi_interaction_account_passkeys_enrol` |
| `POST` | `/account/passkeys/{id}/name` | `beffroi_interaction_account_passkeys_rename` |
| `POST` | `/account/passkeys/{id}/revoke` | `beffroi_interaction_account_passkeys_revoke` |
| `POST` | `/account/two-factor/begin` | `beffroi_interaction_account_two_factor_begin` |
| `POST` | `/account/two-factor` | `beffroi_interaction_account_two_factor_enrol` |
| `POST` | `/account/two-factor/revoke` | `beffroi_interaction_account_two_factor_revoke` |
| `POST` | `/account/two-factor/backup-codes` | `beffroi_interaction_account_two_factor_backup_codes` |
| `POST` | `/account/consents/{id}/revoke` | `beffroi_interaction_account_consents_revoke` |
| `POST` | `/account/sessions/{id}/revoke` | `beffroi_interaction_account_sessions_revoke` |
| `POST` | `/account/sessions/revoke-others` | `beffroi_interaction_account_sessions_revoke_others` |
| `POST` | `/account/notifications` | `beffroi_interaction_account_notifications_subscribe` |
| `POST` | `/account/notifications/channels` | `beffroi_interaction_account_notifications_channels` |
| `POST` | `/account/notifications/{id}/name` | `beffroi_interaction_account_notifications_name` |
| `POST` | `/account/notifications/{id}/revoke` | `beffroi_interaction_account_notifications_revoke` |
| `POST` | `/account/archive` | `beffroi_interaction_account_archive_ask` |
| `POST` | `/account/archive/file` | `beffroi_interaction_account_archive_wrapped_file` |
| `POST` | `/account/archive/drop` | `beffroi_interaction_account_archive_drop` |

[:beffroi-arrow-right: The account pages](../../operators/application/account.md)

### The scripts the pages load

Served by the application from its `scripts/` directory, outside the asset pipeline, so no build step
produces them.

| Method | Path | Route |
|---|---|---|
| `GET` | `/passkey.js` | `beffroi_interaction_passkey_script` |
| `GET` | `/push.js` | `beffroi_interaction_push_script` |
| `GET` | `/push-worker.js` | `beffroi_interaction_push_worker` |
| `GET` | `/copy.js` | `beffroi_interaction_copy_script` |
| `GET` | `/password-strength.js` | `beffroi_interaction_password_strength_script` |

## SAML 2.0

The metadata are read server to server and belong to the protocol plane; everything a browser carries
belongs to the interaction plane. A role the deployment did not turn on answers `404` at its metadata, and so
do the sign-on and the assertion consumer service of the service provider; the single sign-on and single
logout services of the identity provider refuse every message, nobody being declared to send one.

| Method | Path | Route | What it is |
|---|---|---|---|
| `GET` | `/saml/metadata` | `beffroi_protocol_saml_metadata` | The metadata of the identity provider, whose URL is its entity ID, SAML Metadata §2 |
| `GET` `POST` | `/saml/sso` | `beffroi_interaction_saml_single_sign_on` | Single sign-on, over HTTP-Redirect and HTTP-POST, SAML Profiles §4.1 |
| `GET` | `/saml/sso/resume` | `beffroi_interaction_saml_single_sign_on_resume` | Where the login sends the browser back to answer the request that waited for it |
| `GET` `POST` | `/saml/slo` | `beffroi_interaction_saml_single_logout` | Single logout, a request or an answer, over both bindings, SAML Profiles §4.4 |
| `GET` | `/saml/slo/continue` | `beffroi_interaction_saml_single_logout_continue` | The next step of a logout the provider tells the service providers of a session about |
| `GET` | `/saml/sp/metadata` | `beffroi_protocol_saml_service_provider_metadata` | The metadata of the service provider of the tenant, whose URL is its entity ID unless the deployment names another |
| `GET` | `/saml/sp/metadata/{identityProvider}` | `beffroi_protocol_saml_service_provider_metadata_for_identity_provider` | The same, with the encryption certificates meant for one upstream identity provider, named by its entity ID in base64url |
| `GET` | `/saml/sp/sign-on` | `beffroi_interaction_saml_upstream_sign_on` | Where the login page sends a browser to an upstream identity provider, under a reference drawn for that login |
| `POST` | `/saml/sp/acs` | `beffroi_interaction_saml_assertion_consumer_service` | The assertion consumer service, over HTTP-POST, SAML Profiles §4.1.4 |

[:beffroi-arrow-right: SAML 2.0](../../operators/saml/index.md)

## SCIM 2.0

The routes of SCIM are under `/scim/v2`, the version segment right before the endpoint (RFC 7644 §3.13), and belong
to the protocol plane. `BEFFROI_SCIM` turns them on, and is off by default: while it is off, every path under
`/scim/v2` answers `404`, as a path no route serves, whatever its method.

While it is on, the budget of the origin is spent first, and every answer is the error document of RFC 7644 §3.12,
in `application/scim+json` with `Cache-Control: no-store`. No token of a directory is read yet, and no operation is
served: a write reads its body within the bounds of [the SCIM package](../scim/package.md#reading-a-body) and
answers its refusal or `501`, and every other route answers `501`. A path no route serves answers `404`, the base
path and a path that ends with a slash included, and a method an endpoint does not serve answers `405` with
`Allow`.

| Method | Path | Route | Specification |
|---|---|---|---|
| `GET` | `/scim/v2/Users` | `beffroi_protocol_scim_users` | RFC 7644 §3.4.2 |
| `POST` | `/scim/v2/Users` | `beffroi_protocol_scim_user_creation` | RFC 7644 §3.3 |
| `GET` | `/scim/v2/Users/{id}` | `beffroi_protocol_scim_user` | RFC 7644 §3.4.1 |
| `PUT` | `/scim/v2/Users/{id}` | `beffroi_protocol_scim_user_replacement` | RFC 7644 §3.5.1 |
| `PATCH` | `/scim/v2/Users/{id}` | `beffroi_protocol_scim_user_patch` | RFC 7644 §3.5.2 |
| `DELETE` | `/scim/v2/Users/{id}` | `beffroi_protocol_scim_user_deletion` | RFC 7644 §3.6 |
| `GET` | `/scim/v2/Groups` | `beffroi_protocol_scim_groups` | RFC 7644 §3.4.2 |
| `POST` | `/scim/v2/Groups` | `beffroi_protocol_scim_group_creation` | RFC 7644 §3.3 |
| `GET` | `/scim/v2/Groups/{id}` | `beffroi_protocol_scim_group` | RFC 7644 §3.4.1 |
| `PUT` | `/scim/v2/Groups/{id}` | `beffroi_protocol_scim_group_replacement` | RFC 7644 §3.5.1 |
| `PATCH` | `/scim/v2/Groups/{id}` | `beffroi_protocol_scim_group_patch` | RFC 7644 §3.5.2 |
| `DELETE` | `/scim/v2/Groups/{id}` | `beffroi_protocol_scim_group_deletion` | RFC 7644 §3.6 |
| `GET` | `/scim/v2/ServiceProviderConfig` | `beffroi_protocol_scim_service_provider_config` | RFC 7644 §4, RFC 7643 §5 |
| `GET` | `/scim/v2/ResourceTypes` | `beffroi_protocol_scim_resource_types` | RFC 7644 §4, RFC 7643 §6 |
| `GET` | `/scim/v2/ResourceTypes/{name}` | `beffroi_protocol_scim_resource_type` | RFC 7644 §4, RFC 7643 §6 |
| `GET` | `/scim/v2/Schemas` | `beffroi_protocol_scim_schemas` | RFC 7644 §4, RFC 7643 §7 |
| `GET` | `/scim/v2/Schemas/{urn}` | `beffroi_protocol_scim_schema` | RFC 7644 §4, RFC 7643 §7 |
| any | `/scim/v2/Bulk` | `beffroi_protocol_scim_bulk` | RFC 7644 §3.7, never served |
| any | `/scim/v2/.search` | `beffroi_protocol_scim_search` | RFC 7644 §3.4.3, never served |
| any | `/scim/v2/Users/.search` | `beffroi_protocol_scim_user_search` | RFC 7644 §3.4.3, never served |
| any | `/scim/v2/Groups/.search` | `beffroi_protocol_scim_group_search` | RFC 7644 §3.4.3, never served |
| any | `/scim/v2/Me` | `beffroi_protocol_scim_me` | RFC 7644 §3.11, never served |

A process of the interaction plane answers every path under `/scim/v2` as a path no route serves, and a process of
the administration plane leaves it to the guard of the administration API, as every path it does not serve.

[:beffroi-arrow-right: SCIM](../../administrators/scim/index.md)

## The administration plane

The paths are relative to the host of the administration API, the URL `BEFFROI_TENANT_ADMINISTRATION_RESOURCE`
names, which a deployment serves by importing `administration.Caddyfile`
([deployment](../../operators/application/deployment.md#the-host-of-the-administration-api)). Every request is held to its
access token before its controller runs, whatever its path: a token of this provider addressed to that API,
bound to a key and presented with its proof, for a person who administers the tenant at that moment ([the
administration API](../oidc/resources.md#the-administration-api)). An answer is JSON, but for a request that
presents no token, answered with the bare challenge (RFC 6750 §3.1), and a path the API does not serve is
answered `404` once the token has been read.

| Method | Path | Route |
|---|---|---|
| `GET` | `/tenant` | `beffroi_administration_tenant` |
| `PUT` | `/tenant/contact` | `beffroi_administration_tenant_contact` |
| `DELETE` | `/tenant/contact` | `beffroi_administration_tenant_contact_removal` |
| `GET` | `/tenant/mail-signing-keys` | `beffroi_administration_mail_signing_keys` |
| `PUT` | `/tenant/mail-signing-keys/smime` | `beffroi_administration_mail_smime_signing_key` |
| `POST` | `/tenant/mail-signing-keys/pgp` | `beffroi_administration_mail_pgp_signing_key` |
| `DELETE` | `/tenant/mail-signing-keys/{format}/{fingerprint}` | `beffroi_administration_mail_signing_key_removal` |
| `GET` | `/keys` | `beffroi_administration_keys` |
| `GET` | `/statistics` | `beffroi_administration_statistics` |
| `GET` | `/health` | `beffroi_administration_health` |
| `GET` | `/clients` | `beffroi_administration_clients` |
| `GET` | `/clients/{clientId}` | `beffroi_administration_client` |
| `DELETE` | `/clients/{clientId}` | `beffroi_administration_client_removal` |
| `GET` | `/initial-access-tokens` | `beffroi_administration_initial_access_tokens` |
| `POST` | `/initial-access-tokens` | `beffroi_administration_initial_access_token_issuance` |
| `DELETE` | `/initial-access-tokens/{id}` | `beffroi_administration_initial_access_token_revocation` |
| `GET` | `/users?username=` | `beffroi_administration_user` |
| `POST` | `/users` | `beffroi_administration_user_creation` |
| `PATCH` | `/users/{id}` | `beffroi_administration_user_description` |
| `PUT` | `/users/{id}/disabled` | `beffroi_administration_user_disabling` |
| `DELETE` | `/users/{id}/disabled` | `beffroi_administration_user_enabling` |
| `GET` | `/users/{id}/sessions` | `beffroi_administration_user_sessions` |
| `DELETE` | `/users/{id}/sessions/{session}` | `beffroi_administration_user_session_end` |
| `DELETE` | `/users/{id}/credentials/{credential}` | `beffroi_administration_user_credential_revocation` |
| `GET` | `/users/{id}/journal` | `beffroi_administration_user_journal` |
| `GET` | `/users/{id}/consents` | `beffroi_administration_user_consents` |
| `DELETE` | `/users/{id}/consents/{consent}` | `beffroi_administration_user_consent_revocation` |
| `POST` | `/users/{id}/enrolment-ticket` | `beffroi_administration_user_enrolment_ticket` |
| `POST` | `/users/{id}/password-ticket` | `beffroi_administration_user_password_ticket` |
| `POST` | `/users/{id}/totp-ticket` | `beffroi_administration_user_totp_ticket` |
| `GET` | `/groups` | `beffroi_administration_groups` |
| `POST` | `/groups` | `beffroi_administration_group_creation` |
| `GET` | `/groups/{id}/members` | `beffroi_administration_group_members` |
| `POST` | `/groups/{id}/members` | `beffroi_administration_group_member_addition` |
| `DELETE` | `/groups/{id}/members/{person}` | `beffroi_administration_group_member_removal` |
| any | Any other path | `beffroi_administration_unknown_path` |
