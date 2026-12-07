# Screen Flickering and Windows Redrawing After Update – Noah

## Situation

Since an **update last week**, Noah reported that his **screen flickers and the windows redraw**. It happens **several times a day**, mostly when he has a **video call or a big spreadsheet open**.

**Restarting did not stop it.**

## Diagnosis

The flickering started after an update, persists across restarts, and is worse under **graphics-intensive load** (video calls, large spreadsheets). That pattern points to the **display driver** installed or updated by the update, rather than the screen hardware — hardware faults usually don't start the day after an update, and restarting would not resolve a driver issue that reinstalls itself.

The fix was to **roll back the display driver** to the previous working version.

## Resolution Steps

1. Confirmed the flickering started after the recent update and persisted across restarts.
2. Opened **Device Manager → Display adapters**.
3. Opened the **display adapter properties → Driver** tab.
4. Selected **Roll Back Driver** to revert to the previous version.
5. Restarted the laptop.
6. Confirmed the flickering no longer occurred, including during **video calls and large spreadsheets**.
7. Verified with Noah that the display was stable.

## Outcome

- Display driver rolled back to the previous working version.
- Screen flickering and window redraw stopped.
- Issue confirmed fixed under the conditions that previously triggered it.

## Notes

- The fault was caused by the **display driver** delivered/updated with last week's update, not by the hardware.
- **Roll Back Driver** reverts to the prior driver version and is the quickest fix when a driver update causes display issues.
- If the flickering returns after a future update, check **Device Manager → Display adapters → Driver** and roll back again, or install the **manufacturer's recommended driver**.
- Consider **pausing driver updates** for this model until a known-good version is available.
