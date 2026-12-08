---
title: "Transfer Calls"
---

Agents can transfer a call from their phone's keypad, without the dashboard.

*Available on every call from SwitchBoard 1.24.0. Earlier releases allowed keypad transfers on incoming and internal calls only.*

## Transfer from the keypad

During a call:

- **Blind transfer:** press `##`, then dial where the call should go. The call is sent there and your phone hangs up.
- **Attended transfer:** press `*2`, then dial. You talk to the other person first, then hang up to connect them with the caller.

This works on calls you receive, calls you place yourself and internal calls, from a desk phone, the web phone, or a mobile that answers through a remote extension.

## Where you can transfer to

- **Extensions, queues, phone menus and conferences:** dial their number as usual.
- **Outside numbers:** dial the full number, with or without the `+`. The person you transfer to sees your company's default caller ID, and the transferred call ends after four hours.
- **Feature codes**, such as voicemail login, can't be dialed from a transfer. The call stays with you.

The dashboard's transfer button can send a call to another agent. To transfer to an outside number, use the keypad.

## Set the company caller ID

Transfers to outside numbers need a default caller ID. Without one, a transfer to an outside number is refused and the caller stays with you.

1. Go to `Settings` -> `System` -> `General Settings`.
2. Under **Default Outbound CallerID**, enter a **Default CallerID Name** and a **Default CallerID Number**. Use a number your phone provider lets you present, such as one of your own numbers, in international format, for example `+12175550100`. It needs at least 7 digits.
3. Click **Update**.

![The Default Outbound CallerID settings](/images/docs/transfers/default_outbound_callerid.png)

## Only agents can transfer

The person on the other end of a call can't use the transfer keys, whether they called you, you called them, or they joined a conference or a Follow Me call. If they press `##`, nothing happens and the call carries on. This keeps your phone lines from being used to place calls you didn't make.
