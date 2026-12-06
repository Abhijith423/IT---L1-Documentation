# Default Printer Keeps Reverting to Print to PDF – Imani (Third Report)

## Situation

Imani reported that her **default printer keeps changing** away from the **Canyon ImageWorks C5540** to **MicroCore Print to PDF**.

This was the **third time** she had raised the issue. The service desk had set it back the previous week and it lasted **until lunchtime** before reverting again. Imani asked for the fix to **stick this time**.

## Diagnosis

A default printer that reverts repeatedly is not a user error — something is **actively resetting it**. Common causes:

- **Windows "Let Windows manage my default printer"** enabled — Windows sets the default to the last-used printer
- A **printer deployment policy** (GPO / Intune / print management) pushing a default printer
- A **login script** or profile-management tool re-applying defaults
- **Roaming/flexible profile** restoring an old printer setting
- A **third-party print tool** (e.g. MicroCore) setting itself as default on launch or update

Since the setting survived only until lunchtime, a **last-used-printer rule** or a **policy re-apply** was the likely culprit.

## Resolution Steps

1. Disabled **"Let Windows manage my default printer"** so Windows no longer switches it based on last use.
2. Checked for and adjusted any **printer deployment policy** that was setting a default printer.
3. Reviewed **logon scripts / profile management** for printer default settings.
4. Set **Canyon ImageWorks C5540** as the default printer.
5. Rebooted and signed out/in to confirm the default **survived**.
6. Verified with Imani that the default held through the working day.

## Outcome

- Default printer set to **Canyon ImageWorks C5540** and confirmed to persist.
- Default no longer reverts to **MicroCore Print to PDF**.
- Issue confirmed fixed — this time with the root cause addressed, not just the symptom.

## Notes

- The previous fix (**setting the default back**) only treated the symptom — the underlying reset mechanism was never addressed, which is why it lasted until lunchtime.
- The most common cause of this exact behaviour is **"Let Windows manage my default printer"**, which switches the default to whichever printer was used last.
- If a **policy** is pushing the default, check whether other users in the same OU/site are affected — the fix may need to be made at policy level, not per-machine.
- **Third occurrence** — worth logging as a recurring issue and checking whether a broader fix is needed.
