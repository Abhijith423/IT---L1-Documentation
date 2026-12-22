# OfficeSuite Locked Up with Q4 Forecast.xlsx Open – Keisha Brown (HR)

## Situation

Keisha Brown from Human Resources reported that **OfficeSuite had locked up with Q4 Forecast.xlsx open**. The **window went white** when clicked, and **everything else on the laptop had slowed right down**.

She had **left it open** in case there was a way to save it. She asked for help getting it back to normal.

## Diagnosis

The **white window** and the **slowdown across the whole laptop** are consistent with OfficeSuite having **hung or stopped responding**, consuming CPU and memory while stuck. The rest of the machine slowing down is a side effect of that — not a separate fault.

Because the file was **still open**, there was a chance the working state could be recovered by ending the hung process and reopening the document.

## Resolution Steps

1. Opened **Task Manager** (Ctrl+Shift+Esc).
2. Located the **OfficeSuite process** that was not responding.
3. **Ended the task** for the hung OfficeSuite process.
4. Waited for the machine's performance to return to normal.
5. **Reopened `Q4 Forecast.xlsx`** in OfficeSuite.
6. Confirmed the document opened and recent work was recoverable (via OfficeSuite's recovery/autosave where applicable).
7. Confirmed with Keisha that the forecast could be resumed.

## Outcome

- Hung OfficeSuite process ended.
- Laptop performance returned to normal.
- `Q4 Forecast.xlsx` reopened and work resumed.
- Issue confirmed fixed.

## Notes

- The **white window + machine slowdown** pointed to a **hung process**, not a fault with the file or the machine.
- Ending the task and reopening is the standard fix — **do not restart the PC** first, as that risks losing unsaved work.
- **Autosave / document recovery** is worth checking after an OfficeSuite hang — the file may recover a recent version even if not saved manually.
- If this recurs, check the **file size and complexity** of the forecast and the **OfficeSuite version** (large complex workbooks can hang older builds).
- Related: see the **Ravi Patel Q4 Forecast** ticket — identical symptom and fix.
