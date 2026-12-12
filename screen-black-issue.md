# Screen Blanking Briefly After Tuesday Updates – Priya

## Situation

Priya reported that since about **Tuesday** her laptop screen **keeps going completely black for a second or two, a few times an hour**, then comes back with everything still there.

It was **worse when she had the big spreadsheet and a Meetly call going at the same time**. She **restarted it yesterday** and it **still did it**. It had **installed a load of updates on Tuesday morning**.

## Diagnosis

The screen blanking started **after Tuesday's updates**, persisted **across a restart**, and was worse **under graphics load** (large spreadsheet + video call). That pattern points to the **display driver** installed or updated by the update, not the screen hardware — a hardware fault wouldn't start the day of the updates, and a restart wouldn't fix a driver that reinstalls itself.

The fix was to **roll the display driver back** to the previous working version.

## Resolution Steps

1. Confirmed the blanking started after Tuesday's updates and persisted across restarts.
2. Opened **Device Manager → Display adapters**.
3. Opened the **display adapter properties → Driver** tab.
4. Attempted a **driver update** and, when that did not resolve it, used **Roll Back Driver** to revert to the previous version.
5. Restarted the laptop.
6. Confirmed the screen no longer blanked, including during the **big spreadsheet and Meetly call** that previously triggered it.
7. Verified with Priya that the display was stable.

## Outcome

- Display driver rolled back to the previous working version.
- Screen blanking stopped.
- Issue confirmed fixed under the conditions that previously triggered it.

## Notes

- The fault was caused by the **display driver** delivered/updated with Tuesday's updates, not by the hardware.
- **Roll Back Driver** reverts to the prior driver version and is the quickest fix when a driver update causes display issues.
- If the blanking returns after a future update, check **Device Manager → Display adapters → Driver** and roll back again, or install the **manufacturer's recommended driver**.
- Consider **pausing driver updates** for this model until a known-good version is available.
- Related: see the **Noah screen flicker** ticket — same symptom pattern (graphics load, after update) and same fix (driver rollback).
