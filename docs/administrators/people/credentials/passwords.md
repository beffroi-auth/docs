---
title: Passwords
description: What a password has to be, the list of compromised values it is compared against, the typed hash it is stored as, and the order of a login by password.
---

# Passwords

A person holds one password at most. It proves `pwd` (RFC 8176 §2), it is replaced and never revoked, and it is
stored as a hash that names the algorithm that produced it, so several algorithms coexist and a hash made by an
older one is replaced the next time the person signs in. What a password has to be is a rule of the core and not
an option: an option to lower it would be the option to do it wrong.

## Setting one

An operator writes the password of a person, asked twice on the terminal without being shown:

``` bash
bin/console beffroi:user:set-password alice
```

With `--password-stdin`, the command reads the password from the standard input, up to the end of its first
line, for a provisioning script. A password is never an argument nor an option, which a shell would keep in its
history, and a command run with `--no-interaction` and without `--password-stdin` is refused. The command replaces a
password the person already holds, and ends none of their sessions.

A person replaces their own on [the password page of their
account](../../../operators/application/account.md#what-the-password-page-says): they type the one in use, which is
verified, then the one they want, twice. A password that is not the one in use is refused, and so is the one they
already hold; every other browser signed in as them is signed out, and the one they asked from stays. The
password in use typed there is counted on a limit of its own, five attempts per person in a sliding window of one
minute, the sixth refused before anything is verified and the count emptied once the right one is typed. It is
not the limit of the login, so guesses made from a session never keep its owner from signing in.

A person who lost the one in use, or who never held one, is handed a password ticket, issued at the console or
by an administrator through the administration API:

``` bash
bin/console beffroi:user:password-ticket alice
```

The command prints a link, `/password/{ticket}/{value}` under the issuer, once, with the instant it opens until,
and the row keeps a hash of what the link carries. The link opens one setting of a password, once, for
seventy-two hours, without the one in use and without a session, and issuing another forgets the unspent one.
The password is typed twice, and the one already held is refused. Once it is written, every session of the
person ends, its clients told through the back channel, and the browser goes to the account, which asks it to
sign in. A link that opens nothing is answered `404`, as the link of an [enrolment
ticket](passkeys.md#a-first-passkey-from-a-ticket) is. Issuing the ticket is an act of the person,
`password_ticket.issued`. The documentation for users tells the person what the link opens: [a new password from
a link](../../../users/password.md#a-new-password-from-a-link).

The three refuse what the rules below refuse, and the three refuse to pose a password at all where the [floor of
the tenant](../../../operators/tenant/tenants.md#the-floor-of-its-logins) reads nothing a password proves, a ticket being refused at
its issuing as well. A disabled account gets no ticket.

## What a password has to be

**A password is prepared by the OpaqueString profile of PRECIS** (RFC 8265 §4.2), the profile RFC 7644 §5 asks of a
`password`, wherever it is set or typed: at the console, on the page of the account, through a password ticket and
at the sign-in. Every space of Unicode, a no-break space or an ideographic space among them, becomes a space, and
the password is brought to Normalization Form C, so a letter written with a combining accent is the composed one;
its case and its width are kept. What the rules below measure, what is hashed and verified, and what the list of
compromised passwords is asked about is that form, and the confirmation is compared to it, so a password is one
password however it is typed.

The profile refuses a password that holds a control character, an ignorable code point, such as the variation
selector U+FE0F that follows many emoji or the zero width joiner inside an emoji made of several, a code point
Unicode does not assign, or one of private use: "This password contains an invisible character or an emoji made of
several symbols. Choose another one." What it admits follows the version of Unicode of the PHP that runs it, so
every process of a deployment runs the same image.

A prospective password is refused rather than warned about when it is empty, too short, longer than 4096 bytes as
typed or once prepared, too easy to guess, or held by a list of compromised values. Nothing else is asked of it: it
is never refused for holding no digit, no capital or no symbol, the composition rules NIST SP 800-63B §3.1.1.2 asks
a verifier not to impose.

**How short is too short is two numbers**, and the floor of the logins of the tenant decides which one applies.
NIST SP 800-63B §3.1.1.2 asks fifteen characters of a password that is the whole of a login and lets a verifier
ask eight of one a second factor goes with; the provider asks twelve of that one:

| The floor of the tenant | The length a password has to reach |
|---|---|
| `single_factor`, a password being the whole of a login | fifteen characters |
| `two_factors`, a second factor going with it | twelve characters |

A floor that reads nothing a password proves, `phishing_resistant` or `phishing_resistant_hardware`, holds no
password at all. The length is counted in characters, each code point one, and the page, the console and the
core read the same number. A password already stored is left as it is when the floor moves from one of those two
to the other, since a hash says nothing of the length behind it; a floor that holds no password forgets it, row
and hash. Both numbers are in the code and not in a configuration.

**How easy to guess is an estimate of the search space**, counted over the characters of the password, each
code point one, as its length is. The pool is the sum of the alphabets the password draws from, ten for the
digits, twenty-six for the lower-case letters, twenty-six for the capitals, thirty-three for the other printable
characters, thirty-three for the control characters and 128 for the characters beyond ASCII. Each distinct
character is worth the base-2 logarithm of that pool, and each character written again the logarithm of the
number of distinct ones. Under sixty bits, the password is refused.
The length and the estimate are two rules and neither absorbs the other: the estimate is what refuses
`passwordpassword`, or one letter typed sixteen times, which no length catches.

**Held by a list of compromised values** is the rule §3.1.1.2 puts first, and the next section.

## The list of compromised passwords

The image asks nobody: calling a service the provider does not own is the deployment's decision. A deployment
that wants the list names it:

``` dotenv
BEFFROI_BREACHED_PASSWORDS_ENDPOINT=https://api.pwnedpasswords.com/range/
BEFFROI_BREACHED_PASSWORDS_TIMEOUT=2
```

| Variable | In the image | What it decides |
|---|---|---|
| `BEFFROI_BREACHED_PASSWORDS_ENDPOINT` | empty | A range endpoint in the shape of Pwned Passwords, to which the first five hexadecimal characters of the SHA-1 of a password are appended. Empty, nobody is asked |
| `BEFFROI_BREACHED_PASSWORDS_TIMEOUT` | `2` | How long one request to the list may take, in seconds with decimals, the whole exchange; 0.1 at the least |

**The list is asked by range.** The first five hexadecimal characters of the SHA-1 of the prepared password go out,
the thirty-five that are left are compared locally against every suffix the range answers, the answer is asked
padded so that its length says nothing of the range either, and no API key is needed. Nothing of the person who
typed it goes with the request.

**An unknown is a refusal.** A list that does not answer in time, answers a status other than `200`, or answers
a body that is not a range is not a clean answer: nothing is written, and whoever posed the password is told to
pose it again. A password the list counts is refused, and how many times it counts it is not said.

**A deployment that leaves the endpoint empty asks nobody** and poses passwords on the rules of the core
alone, no password and no prefix of one ever leaving it. On the page of the account, the list is asked last,
after the password in use was verified and found different from the one posed, so a person who mistyped is
answered without anything leaving.

## A password already in use

A password that passed every rule the day it was written turns up in a list published a month later. So, after a
login verified the password, a login that goes on to a code included, the SHA-1 of the prepared password is handed
to a lane that no sign-in waits on, when the deployment names a list and the password was not looked up in the last
thirty days. What the lane learns is written on the password: found, with the date, or not found. A list that could
not be asked writes nothing: the lane tries again, the password stays due, and the next login asks again.

What the list was found to hold is read on [the password page of the
account](../../../operators/application/account.md#what-the-password-page-says) rather than in the one request that
noticed it. Every later login that serves no authorization request of OpenID Connect sends the person there
before the page that was waiting for it, whatever that login used, a password, a code or a passkey, and the
single sign-on of a SAML service provider included, until the password is replaced; once it is, the browser goes
on to the page that was waiting. A new password carries no mark. A login that answers an authorization request
of OpenID Connect is not diverted.

## How it is stored

A hash is a document of three members: the name of its algorithm, the encoded hash, and the parameters an
imported format keeps apart from the digest. A name nothing wired accounts for makes a row this deployment cannot
read, refused where the row is read rather than taken for an algorithm nobody chose.

| Algorithm | What the application does with it |
|---|---|
| `argon2id` | Makes every new hash, with the parameter set of RFC 9106 §4: 64 MiB of memory and four lanes, and the four passes PHP takes by default, one more than that set asks. The hasher refuses parameters below these |
| `argon2i`, `bcrypt` | Verifies a hash of them, then stores the password again as `argon2id` at the next successful login |
| `pbkdf2-sha256`, `pbkdf2-sha512` | Verifies a hash of them as Keycloak stores one (RFC 8018 §5.2), the derived key in base64 with its `salt` in base64 and its `iterations` beside it, then stores the password again as `argon2id` at the next successful login. A hash whose key, salt or iterations cannot be read verifies no password |

A hash that is not of the algorithm and the parameters the hasher makes, another algorithm or other parameters,
is replaced at the next successful login, and the act `password.rehashed` goes to the journal of the person: the
password did not change, its hash did.

**A hash of the bytes as they were typed**, rather than of the prepared password, is marked so, `hashed_as_typed`.
While the tenant holds one, every sign-in of the tenant verifies the prepared form, then the bytes as typed when
they differ, whatever the account. The sign-in of a person whose hash is marked so replaces it by a hash of the
prepared form, `password.rehashed`, whichever form verified, so that none is left; once none is, one form is
verified. `beffroi:doctor` counts the ones the tenant still holds.

## A password the profile refuses

A password set as it was typed may hold what the profile refuses. It verifies against no hash, not even a hash of
those very bytes, so its holder no longer signs in with it, and the login page answers them as it answers a wrong
password. Each attempt is an act of their [journal](../journal.md), `authentication.failed` by an unauthenticated
caller, written with the reason `disallowed_character`, which no answer of the administration API carries. An
administrator gives them a password ticket, `p` in the Users section of the [terminal
client](../../terminal-client.md#users) or `POST /users/{id}/password-ticket`, and they set a password the profile
admits, which the documentation for users describes to them: [what a password has to
be](../../../users/password.md#what-a-password-has-to-be).

No command takes a hash: a password is set from its value, and a person who has none is given a passkey by an
[enrolment ticket](passkeys.md#a-first-passkey-from-a-ticket), a password by a password ticket, or signs in
through their organisation. An
algorithm is a class implementing `PasswordAlgorithmInterface`, tagged `beffroi.password_algorithm`; a hasher of
algorithms is a class implementing `AlgorithmPasswordHasherInterface`, tagged `beffroi.password_hasher`. The
registry hands each hash to the hasher that supports its algorithm, and every new hash to the hasher that supports
the first algorithm wired.

## The order of a login

The login page and the use case of the core play one order, written once:

1. A tenant whose floor reads nothing a password proves refuses every password, before anybody is named and
   without paying a hash, the answer depending on nobody's account.
2. The person is named by the username typed, [under any spelling](../users.md#the-username) the profile of
   usernames makes one. A username nobody holds is refused.
3. The attempt is counted against that person: five in a sliding window of one minute, the sixth refused. A
   username nobody holds is counted nowhere, so a limiter cannot be filled with what an attacker types.
4. A password the profile refuses is refused, then the hash is verified. A refusal reached before this step, an
   unknown username, too many attempts, a person who holds no password or a password the profile refuses, still
   pays the verification of a hash the hasher made of a value nobody knows, once for each form a password of the
   tenant is verified under, so the time of the answer does not say whether the account exists. A hash the hasher
   would replace, of another algorithm or other parameters, is verified in no less time than that decoy takes,
   measured in the process that answers, so its answer does not say it either.
5. A disabled account, and a person of a federated domain, are refused after the password, as a wrong password is.
6. The count of attempts is emptied, the password dated as used and stored again when its hash is not the one the
   hasher makes or is of the bytes as typed, and the act `password.used` written. A person who holds an active TOTP
   is then held at the code page rather than signed in:
   [authentication sessions](../authentication-sessions.md#opening-one) say what follows.

Every refusal of these steps is announced with the request it came from, and written to the journal as a refused
login, `authentication.failed`, with its reason and its method, `pwd`; the person is told the same thing
whatever the reason. A form without its token, or with an empty field, is refused by the login page before any of
them: it is not an attempt on an account, and costs the person it names nothing.

## A person of an organisation

A person whose address is of a domain an [upstream identity provider](../../../operators/saml/federated-sign-in.md) answers
for has no password here. One is neither set for them, by the console, by a ticket or on the page of their
account, nor accepted from them, and a password they held before their domain was federated is refused at the
login and can no longer be replaced.
