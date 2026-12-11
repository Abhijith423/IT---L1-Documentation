# No Sound – Red X on Speaker Icon, Windows Audio Service (Priya)

## Situation

Priya reported **no sound at all** since she **uninstalled her old headset's software**. The **speaker icon showed a red X**. Her **new headset was plugged in**.

## Diagnosis

The **red X on the speaker icon** means Windows had **no working audio output device / the Windows Audio service was not running** — not that the headset was faulty.

Uninstalling the old headset's software had left the **Windows Audio service stopped**. With the service stopped, Windows reports no audio device (red X) even though a new headset is connected.

## Resolution Steps

1. Confirmed the **speaker icon showed a red X** — indicating the audio service, not the headset.
2. Opened **Services** (`services.msc`).
3. Located **Windows Audio**.
4. **Started** the service.
5. Set the **Startup type to Automatic**.
6. Clicked **Apply**.
7. Confirmed the **red X cleared** and sound worked through the new headset.
8. Verified with Priya that audio played normally.

## Outcome

- Windows Audio service started and set to **Automatic**.
- Red X cleared from the speaker icon.
- Sound works through the new headset.
- Issue confirmed fixed.

## Notes

- The **red X** was a **service problem**, not a headset problem — the new headset was fine.
- Uninstalling audio software can **stop the Windows Audio service**; setting it to **Automatic** prevents it failing after future reboots.
- If sound still fails, check **Windows Audio Endpoint Builder** (a dependency of Windows Audio) is also running, and confirm the **correct playback device** is selected.
- If the service **keeps stopping**, check the **Event Log** for the failure and the audio driver.
- Related: see the **Fatima print spooler** ticket — same pattern of a Windows service stopping and being restarted via `services.msc`.
