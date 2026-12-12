# Meetly and Voice Recorder Not Picking Up Microphone – Maya (Marketing)

## Situation

Maya from Marketing reported that **since this morning nobody could hear her on Meetly calls**.

When she tested with the **Voice Recorder app**, that **didn't pick anything up either**. Her **headset worked fine on her phone**.

She mentioned she had **tidied up some app permissions the previous day after a training video**, and asked whether that could be it.

## Diagnosis

The headset working on her phone ruled out the hardware. **Both Meetly and Voice Recorder failing together** pointed to a **system-level microphone permission** issue, not an app-specific one.

Maya's own suspicion was correct: her **permission tidy-up the previous day** had turned off **microphone access** in Windows privacy settings, blocking **all apps** from using the microphone.

## Resolution Steps

1. Confirmed the headset worked on the phone — ruling out hardware.
2. Confirmed both **Meetly and Voice Recorder** failed — pointing to a system-level permission.
3. Opened **Settings → Privacy & security → Microphone**.
4. Found **microphone access** was **disabled** for apps (following the previous day's permission changes).
5. **Allowed microphone access** for apps, including **desktop apps**.
6. Confirmed **Meetly** could use the microphone and others could hear Maya on a test call.
7. Confirmed **Voice Recorder** picked up audio again.
8. Verified with Maya that the issue was resolved.

## Outcome

- Microphone access re-enabled in Windows privacy settings.
- Meetly calls work — others can hear Maya.
- Voice Recorder picks up audio.
- Issue confirmed fixed.

## Notes

- **Both apps failing together** was the key clue — it pointed to a **system-level permission**, not an app fault.
- The **permission tidy-up the previous day** was the cause — worth noting that training videos about privacy often lead users to over-restrict permissions.
- Check both the **master microphone toggle** and **"Let desktop apps access your microphone"** — Meetly and Voice Recorder are desktop apps.
- If the toggle is **greyed out**, it's usually controlled by **Group Policy / MDM** and must be changed at policy level.
- Related: see the **Jordan Meetly camera permission** ticket — same pattern (app can't access device, Windows privacy setting), different device (camera vs. microphone).
