# Windows Updates Paused / Erroring – Henry (Compliance Deadline)

## Situation

Henry received an email from **IT compliance** stating his PC was **2 updates behind** and would be **blocked from the network on Friday**.

**Windows Update** showed either **"updates paused"** or an **error**. Henry had **not known he needed to do anything**.

## Diagnosis

The PC had **Windows Update paused**, which is why it had fallen behind and why Windows Update was not offering the required updates. The error shown alongside was a secondary symptom of the paused state, not an independent fault.

Since the machine was **2 updates behind** with a **hard compliance deadline (Friday)**, the fix was to resume updates and get the pending updates installed before the cutoff.

## Resolution Steps

1. Opened **Settings → Windows Update**.
2. Found Windows Update was **paused** and **resumed updates**.
3. Checked for updates and installed the **2 pending updates**.
4. Restarted the PC as required to complete installation.
5. Confirmed **Windows Update** showed no pending updates and no error.
6. Verified the PC was **up to date** ahead of the Friday compliance deadline.

## Outcome

- Windows Update resumed and the 2 pending updates installed.
- PC brought up to date before the network block deadline.
- Compliance requirement met.
- Issue confirmed fixed.

## Notes

- **Updates had been paused** — this is why the PC fell behind and why Windows Update showed "updates paused" or an error.
- Pausing updates is a **common cause of compliance drift**; if a PC is paused, it will never catch up on its own.
- The compliance email was **actionable** — without it, the PC would have been blocked from the network on Friday.
- If other users report the same, check **Settings → Windows Update** for paused updates and resume them before the deadline.
- Consider whether **update pausing should be restricted by policy** so machines cannot drift out of compliance.
