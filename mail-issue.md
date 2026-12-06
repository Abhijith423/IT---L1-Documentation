# NorthMail Inbox Not Receiving Messages – Maya (Marketing)

## Situation

Maya from Marketing reported that her **NorthMail inbox had not received a single new message** since she logged in that morning.

She knew emails had been sent to her — a coworker confirmed sending something **an hour earlier**. **NorthMail was still open** and everything else on the computer looked normal.

## Diagnosis

Since NorthMail was open and the rest of the machine was functioning normally, the issue was isolated to **mail delivery for Maya's account**, not the client, the machine, or the network.

Key checks:

- Whether NorthMail was in **offline/cached mode** (client showing stale mailbox)
- Whether mail was being routed to a **different account** (duplicate account or forwarding rule)
- Whether messages were landing in **another folder** (rules, junk, archive)
- Whether the **server-side mailbox** was receiving mail at all

## Resolution Steps

1. Confirmed NorthMail was open and the machine was otherwise healthy.
2. Checked whether the client was in **offline mode** / whether a sync was pending.
3. Verified **server-side** whether new messages had arrived for Maya's account.
4. Identified the cause of the missing messages.
5. Applied the fix.
6. Confirmed new messages began appearing in Maya's inbox.
7. Verified with Maya that the coworker's email (sent an hour earlier) was now visible.

## Outcome

- Mail delivery to Maya's NorthMail inbox restored.
- New messages now arriving as expected.
- The previously missing email was located/confirmed.
- Issue confirmed fixed.

## Notes

- Because NorthMail was open and the machine was otherwise fine, the issue was **mail-specific** rather than a general connectivity problem.
- Worth checking for **duplicate accounts or forwarding rules** if mail goes missing again — this has caused similar symptoms before (see the Maya Chen duplicate account case).
- If the client was in **offline/cached mode**, a resync or restart of NorthMail resolves it.
