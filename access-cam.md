# Meetly Can't Access Camera – Windows Camera App Works (Jordan)

## Situation

Jordan reported that **Meetly kept saying it couldn't access his camera**, with a **client call at 2pm**.

The **Windows Camera app worked fine** — he could see himself in it. He had **restarted** and **plugged into the dock and out again**.

## Diagnosis

Since the **Windows Camera app worked**, the camera hardware, driver and USB connection were all fine. The problem was **app-level permission**: Windows privacy settings were blocking **desktop apps** from accessing the camera.

The relevant setting is **Settings → Privacy & security → Camera → "Let desktop apps access your camera"**. With that toggle **off**, Meetly (a desktop app) is denied camera access even though the built-in Camera app still works.

## Resolution Steps

1. Confirmed the **Windows Camera app worked** — ruling out hardware/driver.
2. Opened **Settings → Privacy & security → Camera**.
3. Checked the privacy settings and found **"Let desktop apps access your camera"** was **off**.
4. **Turned the toggle on** for **"Let desktop apps access your camera"**.
5. Reopened **Meetly** and joined a test call.
6. Confirmed Meetly could **access the camera** and video worked.
7. Verified with Jordan ahead of his **2pm client call**.

## Outcome

- Camera privacy setting enabled for desktop apps.
- Meetly can access the camera.
- Issue confirmed fixed before the client call.

## Notes

- The **Windows Camera app working** was the key clue — it ruled out hardware and pointed to **app-level permissions**.
- The relevant toggle is **Settings → Privacy & security → Camera → Let desktop apps access your camera**; per-app camera permissions are also listed below it and should be checked.
- If the toggle is **greyed out**, it is usually controlled by **Group Policy / MDM** — in that case it must be changed at policy level.
- If Meetly is not listed under per-app permissions, toggling **"Let desktop apps access your camera"** is the setting that applies.
- Related: see the **Sam Meetly notifications** and **Sam Meetly sign-in** tickets — other Meetly-specific permission issues.
