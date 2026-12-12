# Start Menu Unresponsive / Critical Error – Elena

## Situation

Elena reported that since about **10am**, **clicking the Start button did nothing at all**. She couldn't reach any apps except the ones **already open**.

On one occasion a **black box appeared saying Critical Error**. Elena asked **not to restart the computer** — she had **six spreadsheets open for month-end**, some **unsaved**.

## Diagnosis

The Start button doing nothing, with an intermittent **Critical Error** dialog, is the classic symptom of **Explorer.exe (the Windows shell) having crashed or stopped responding** — or a related shell process failing.

Since the Start menu and taskbar are hosted by Explorer, a crashed shell leaves open apps running but makes the Start button and taskbar unresponsive.

**Restarting the machine would have risked losing Elena's unsaved spreadsheets** — so the fix had to restart the **shell**, not the PC.

## Resolution Steps

1. Acknowledged the constraint: **do not restart the PC** — unsaved month-end spreadsheets open.
2. Opened **Task Manager** (Ctrl+Shift+Esc).
3. Located **Windows Explorer** (`explorer.exe`) in the process list.
4. **Restarted Windows Explorer** from Task Manager (End task → restart, or File → Run new task → `explorer.exe`).
5. Confirmed the **Start button and taskbar responded** again.
6. Confirmed **all six spreadsheets were still open and unsaved data preserved**.
7. Advised Elena to **save her spreadsheets** before any further troubleshooting or restart.

## Outcome

- Windows Explorer (shell) restarted via Task Manager.
- Start button and taskbar working again.
- **Open spreadsheets and unsaved data preserved** — no restart required.
- Issue confirmed fixed.

## Notes

- The **Start button + Critical Error** combination points to a **shell (explorer.exe) crash**, not a fault with the Start menu itself.
- **Restarting Explorer via Task Manager preserves open applications and unsaved data** — the correct approach when the user has unsaved work.
- The **"don't restart" constraint was critical** — a reboot would have lost Elena's unsaved month-end spreadsheets.
- If this recurs, check the **Event Viewer** for explorer.exe crash details and the **reliability history** for the failing module (often a shell extension).
- Related: see the **Priya no sound** and **Fatima print spooler** tickets — other cases where a **stopped/crashed component** was restarted without rebooting the machine.
