# NorthMail Not Sending or Receiving – Marcus (Sales)

## Situation

Marcus from Sales reported that **NorthMail on his laptop had stopped both sending and receiving** some time yesterday.

A **quote he had written was still sitting there unsent**. The **exact same mail came through fine on his phone**, so his mailbox itself was working.

Marcus was **on the road** and needed the laptop working.

## Diagnosis

The mailbox working on the phone confirmed the **account, server and mail service were fine** — the problem was **local to NorthMail on the laptop**.

Both sending and receiving failing at once, with mail still working on another device, points to a **local mail client problem** rather than an account or server issue. Common causes include:

- **Outlook/NorthMail profile corruption** or a stuck send/receive
- **Cached credentials** stale or expired in the client
- **Network connection** on the laptop (e.g. connected to a guest network or no connectivity for the mail server)
- **Client in offline/work-offline mode**
- **Local data file** or send/receive settings issue

## Resolution Steps

1. Confirmed mail worked on Marcus's **phone** — ruling out the mailbox and mail server.
2. Checked the laptop's **network connection** and confirmed it could reach the mail server.
3. Checked NorthMail was **not in offline/work-offline mode**.
4. Checked **cached credentials** for the mail account and cleared/re-entered as needed.
5. Restarted NorthMail and triggered a **send/receive**.
6. Confirmed the **queued quote sent** and **new mail arrived**.
7. Verified with Marcus that sending and receiving worked.

## Outcome

- NorthMail sending and receiving working again on the laptop.
- The queued quote sent successfully.
- Issue confirmed fixed.

## Notes

- **Mail working on the phone** was the key clue — it ruled out the account and mail server and pointed to the **laptop's client**.
- Both **sending and receiving** failing together is typical of a **client-side** issue (offline mode, stale credentials, profile/send-receive problem), not a one-way server problem.
- **Check offline/work-offline mode first** — it's the quickest cause to rule out and explains why mail works elsewhere but not on the laptop.
- If the queue is stuck, **check the Outbox** for the unsent quote and confirm it sends once the client is working.
- Related: see the **Tyler mail password after change** and **Sam repeated sign-in** tickets — other local mail client issues, though different causes.
