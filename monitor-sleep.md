# Laptop Sleeps When Lid Closed – External Monitor Goes Black (Aisha)

## Situation

Aisha had her laptop **plugged into the big monitor at her desk**. She wanted to **close the laptop and use only the monitor**, but **as soon as she closed the lid, the monitor went black and the laptop went to sleep**.

She had been working with the lid **half open**, which she found impractical. She asked whether it could work with the **lid shut**.

## Diagnosis

This is the default **lid-close action** in Windows: closing the lid is set to **Sleep**, which also blanks the external monitor.

To use an external monitor with the lid closed, the **lid-close action must be changed to "Do nothing"** — at least while on AC power. The setting is in the **power plan** (or Control Panel → Power Options → Choose what closing the lid does).

## Resolution Steps

1. Confirmed the laptop slept and the external monitor went black when the lid was closed.
2. Opened **Control Panel → Power Options → Choose what closing the lid does**.
3. Changed the **lid-close action to "Do nothing"** (at least for **Plugged in**).
4. Saved the changes.
5. Closed the lid with the external monitor connected and confirmed the **monitor stayed on** and the laptop did **not sleep**.
6. Confirmed with Aisha that she could now work with the lid shut.

## Outcome

- Lid-close action set to **Do nothing** when plugged in.
- External monitor stays on with the lid closed.
- Laptop no longer sleeps on lid close while docked.
- Issue confirmed fixed.

## Notes

- The behaviour was the **default lid-close action (Sleep)**, not a fault.
- The setting can be configured **separately for battery and plugged-in** — setting **"Do nothing" for Plugged in** is usually the right choice, leaving battery behaviour unchanged.
- If the setting is greyed out, it may be controlled by **Group Policy** or the manufacturer's power tool — in that case it must be changed at policy level.
- If the machine is shared or rebuilt, the setting may revert — worth noting for desks that use external monitors.
- If the external monitor still goes black with the lid closed after this change, check the **display mode** (e.g. "Second screen only" via Win+P) and the **monitor cable/connection**.
