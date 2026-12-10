# Missing Recruiting Team Emails – Mail Rule – Priya (HR)

## Situation

Priya from HR reported she had **not received a single message from the recruiting team in about a week**.

The recruiting team **showed her their sent items** — the messages **had definitely gone out**, and **other people on the thread received them**. Everything else was reaching Priya fine.

She had an **offer waiting on one of those emails**, making this **time sensitive**.

## Diagnosis

Messages were being sent and delivered to others on the thread, but not to Priya — so the issue was **not delivery or the sending side**. It was **specific to Priya's mailbox**.

Checking **NorthMail → Rules** found an **unwanted rule** that was **diverting or deleting** messages from the recruiting team before they reached her inbox.

## Resolution Steps

1. Confirmed the recruiting team's messages had been sent and received by **other people on the thread** — ruling out the sender and delivery path.
2. Confirmed other mail was reaching Priya normally — narrowing the issue to **specific messages**.
3. Opened **NorthMail → Rules**.
4. Found an **unwanted rule** affecting messages from the recruiting team.
5. **Deleted the unwanted rule**.
6. Confirmed mail from the recruiting team **now reaches Priya's inbox**.
7. Located/confirmed the **previously missing messages**, including the one with the **pending offer**.
8. Verified with Priya that the issue was resolved.

## Outcome

- Unwanted mail rule deleted.
- Recruiting team emails now arriving in Priya's inbox.
- Missing messages (including the offer email) located.
- Issue confirmed fixed.

## Notes

- **Other people on the thread receiving the messages** was the key clue — it ruled out the sender and delivery, and pointed to a **mailbox-level rule**.
- Unwanted or forgotten **mail rules** are a common cause of "missing" email: they can move, divert or delete messages silently.
- If a user reports missing mail from a **specific sender or group**, check **Rules** (and **Junk/Blocked senders**) first.
- Rules can be created by the user, by a **compromised account**, or by **malware** — worth checking whether the rule was user-created or unexplained, especially given the recent Trojan/phishing tickets.
- Related: see the **Maya Chen duplicate account** and **Maya NorthMail** tickets — other "missing mail" investigations with different causes.
