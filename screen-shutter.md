# Screen Stuttering When Dragging Windows Between Monitors – Hannah

## Situation

Since an update last week, Hannah reported that her screen stutters when dragging windows between monitors. It happens several times a day, mostly when she has a video call or a big spreadsheet open. Restarting does not stop it.

## Diagnosis

The stuttering started after an update, persists across restarts, and is worse under graphics-intensive load (video calls, large spreadsheets) and when moving windows between monitors. That pattern points to the display driver installed or updated by the update, rather than the screen hardware — a hardware fault would not start the day after an update, and restarting would not resolve a driver issue that reinstalls itself. The fix was to roll back the display driver to the previous working version.

## Resolution Steps

1. Confirmed the stuttering started after the recent update and persisted across restarts.
2. Opened Device Manager → Display adapters.
3. Opened the display adapter properties → Driver tab.
4. Selected Roll Back Driver to revert to the previous version.
5. Restarted the laptop.
6. Confirmed the stuttering no longer occurred, including during video calls, large spreadsheets and dragging windows between monitors.
7. Verified with Hannah that the display was stable.

## Outcome

- Display driver rolled back to the previous working version.
- Screen stuttering stopped when dragging windows between monitors.
- Issue confirmed fixed under the conditions that previously triggered it.

## Notes

- The fault was caused by the display driver delivered/updated with last week's update, not by the hardware.
- Roll Back Driver reverts to the prior driver version and is the quickest fix when a driver update causes display issues.
- If the stuttering returns after a future update, check Device Manager → Display adapters → Driver and roll back again, or install the manufacturer's recommended driver.
- Consider pausing driver updates for this model until a known-good version is available.
- Related: see the Noah screen flicker and Priya screen blanking tickets — same pattern (graphics load, after update) and same fix (driver rollback).
