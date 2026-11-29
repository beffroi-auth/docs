---
title: Account activity
description: What the activity page of your account lists, how it says who did each thing, and what to do about a line you do not recognise.
---

# Account activity

**Account activity** lists what happened to your account, newest first: the sign-ins, the attempts that were
refused, the changes, and what an administrator of your organisation looked at or changed. It says **If you do not
recognise a line, change your password.**

On the home of your account, its card counts the refused attempts among your last twenty attempts to sign in.

## What each line says

| Column | What it says |
|---|---|
| **Event** | What happened. A line about an application names it under the event: by the name it shows, or by its identifier once your organisation no longer has it |
| **Date** | When it happened |
| **From** | Who did it, or where it came from |

**From** names who did it when that is not you:

| **From** says | Who did it |
|---|---|
| **An administrator of your organisation** | An administrator of your organisation, who is never named, nor where they acted from |
| **This service** | The sign-in service itself, by a rule of its own or at the request of whoever runs it |
| **A sign-in through** followed by a name | Your organisation's own sign-in service, when you signed in through it |

Any other line says where it came from: the place when it is known, or **Place unknown**, the address, and the
browser and its system when the address is known. That is what you did yourself, and a **Sign-in refused**, which
anybody who typed your username may have caused.

## Narrowing the list

The fields above the table narrow it: an **Event**; **From**, which offers **All**, **You**, **An administrator of
your organisation**, **An application**, **A directory**, **An identity provider**, **Someone who was not signed in**
and **This service**; and the dates under **Date**.

Some older lines do not say who did it: they say where they came from, and are listed only under **All**. When you
choose who did it while such lines match the other fields, the page says **Older activity that does not say who did
it is listed only under All.**

## What it lists

| Kind | The events |
|---|---|
| Signing in | **Signed in**, **Sign-in refused**, **Password accepted**, **Passkey used**, **Authenticator code accepted**, **Backup code used**, **Session ended** |
| Ways of signing in | **Way of signing in added**, **Way of signing in removed**, **Way of signing in renamed**, **Way of signing in deleted, as no longer allowed**, **Password changed**, **Backup codes renewed**, **Passkey set-up link issued**, **New password link issued**, **Authenticator app set-up link issued**, **Change notification not delivered** |
| Your account | **Account created**, **Account created through your organisation**, **Information changed**, **Account disabled**, **Account enabled again**, **Added to a group**, **Taken out of a group**, **Notification channels changed**, **Confirmation code sent**, **Confirmation code not sent: limit reached**, **Address confirmed** |
| Applications | **Application allowed**, **Application access revoked**, **Application signed out with the session** |
| Your data | **Copy of your data requested**, **Copy of your data downloaded**, **Copy of your data deleted** |
| What an administrator looked at | **Account viewed**, **Sessions viewed**, **Group membership viewed**, **Allowed applications viewed**, **Account activity viewed** |

**Session ended** from **This service** can mean that somebody else signed in on the browser that held your session:
a browser holds one session at a time.

**Application signed out with the session** names an application that lost, when a session of yours ended, the access
it held through that session. Its **From** says who ended the session. [Open sessions](sessions.md) says what ends
one.

**Added to a group** and **Taken out of a group** from **A sign-in through** followed by a name are the groups your
organisation's own sign-in service gave you or took away as you signed in through it. **Account created through your
organisation** names that service the same way.

**Way of signing in deleted, as no longer allowed** means your organisation stopped allowing a way you held, such as
a password where it now asks for passkeys only.

**Change notification not delivered** means a message telling you of a change never reached you on one of your
channels, or at the address or the number the change replaced: [Notifications](notifications.md#a-message-that-could-not-be-delivered)
says what follows. **Confirmation code not sent: limit reached** means a code was asked for one of your addresses once
the limit of codes sent was reached, and none was sent.

Lines are kept for a period your organisation sets, then deleted.

## A line you do not recognise

A **Sign-in refused** alone means a sign-in as you failed, which a mistyped password of yours does too. A
**Signed in**, a change or a new way of signing in you did not make means somebody may hold a way into your
account. Then:

1. [Change your password](password.md), if you have one.
2. End the sessions you do not recognise on [Open sessions](sessions.md).
3. Revoke the passkeys you do not recognise on [Your passkeys](passkeys.md). If a code of your authenticator app or a
   backup code was used without you, [generate new backup codes](two-factor.md#generating-new-ones), or remove the
   app and set it up again.
4. Revoke the applications you did not allow on [Allowed applications](applications.md).
5. Tell your organisation.
