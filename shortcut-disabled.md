# Desktop Icons Hidden – Shortcuts Visible Only in Desktop Folder

## Situation

The user reported that they could find all their shortcuts by opening the Desktop folder, but the desktop itself showed the usual wallpaper with nothing on it.

## Diagnosis

Shortcuts being present in the Desktop folder but not shown on the desktop points to the desktop icons being hidden — a display setting, not missing files. This is controlled by the `HideIcons` value under `HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\Advanced`. When `HideIcons` is set to `1`, the desktop hides all icons while the files remain in the Desktop folder.

## Resolution Steps

1. Confirmed the shortcuts existed in the Desktop folder — ruling out missing or deleted files.
2. Opened a Command Prompt and queried the setting: `reg query HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\Advanced /v HideIcons`
3. Confirmed the `HideIcons` value was set (icons hidden).
4. Changed the value to show icons: `reg add HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\Advanced /v HideIcons /t REG_DWORD /d 0 /f`
5. Restarted Windows Explorer (or the desktop refreshed) so the change took effect.
6. Confirmed the desktop icons appeared again.
7. Verified with the user that the shortcuts were visible on the desktop.

## Outcome

- `HideIcons` set to `0` via the registry.
- Desktop icons visible again.
- Shortcuts remain in the Desktop folder.
- Issue confirmed fixed.

## Notes

- The same setting can be toggled through the GUI without the registry: right-click desktop → View → Show desktop icons. Worth trying that first before using `reg add`.
- `HideIcons = 1` hides icons; `HideIcons = 0` shows them.
- If the setting reverts after a reboot or logon, check for a policy or script reapplying it — otherwise the fix won't stick.
- If the desktop icons are shown but shortcuts are missing, that's a different problem (files moved/deleted) — check the Desktop folder path (`C:\Users\<user>\Desktop`) and OneDrive Desktop redirection.
- Related: see the Elena Start menu / Critical Error ticket — another Explorer-related issue fixed without rebooting.
