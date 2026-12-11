# 220-Page Report Stuck on PrintStation C33 – Queue Blocked for Everyone

## Situation

A **220-page budget report** was accidentally sent to **Northline PrintStation C33**, and the printer was **stuck with an error**.

**Nobody else could print until it cleared**, and Aisha's **client brief was stuck behind it** in the queue.

## Diagnosis

A large job (220 pages) had errored on the printer, which **blocked the printer's queue** — every subsequent job, including Aisha's client brief, waited behind the stuck job. This is why the problem affected **everyone** using that printer, not just the sender.

The fix was to **cancel the stuck report** so the queue could clear and the jobs behind it could print.

## Resolution Steps

1. Confirmed the printer was showing an **error** and the queue was blocked.
2. Identified the **220-page budget report** as the stuck job.
3. **Cancelled the report job** from the print queue.
4. Cleared the error on the printer.
5. Confirmed the **queued jobs, including Aisha's client brief, began printing**.
6. Verified with Aisha that her client brief printed successfully.

## Outcome

- Stuck 220-page report cancelled.
- Printer error cleared and queue moved.
- Aisha's client brief printed successfully.
- Other users could print to the printer again.
- Issue confirmed fixed.

## Notes

- A **large errored job blocks the whole printer queue** — this affects **everyone** using that device, not just the sender.
- Cancelling the stuck job is the fix; if the job won't cancel, **restart the Print Spooler** on the sending machine or clear the queue at the printer/print server.
- To prevent recurrence, consider **limits or warnings for large jobs**, and remind users to check the **correct printer** before sending long reports.
- **Northline PrintStation C33 has had multiple tickets** (toner, factory password, queue stuck, spooler, offline, and this) — worth reviewing whether the device needs replacing or its queue management needs attention.
- Related: see the **Fatima print queue stuck** ticket — same printer, same "errored job blocks the queue" pattern.
