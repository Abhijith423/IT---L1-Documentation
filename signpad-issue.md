# Signing Pad Not Detected in Browser – sign.northline.corp

## Situation

Ethan reported that when he opens a document for signing in the **browser** at `sign.northline.corp` and presses **Begin signing**, the page reports **no signing device is available**.

However, when he uses **SignDesk on its own**, the pad **works fine**.

## Diagnosis

The pad itself is healthy — SignDesk standalone can see it. The failure is specific to the **browser-based signing flow** at `sign.northline.corp`.

Key distinction:

- **SignDesk standalone** talks to the pad directly through the OS
- **Browser signing** needs a **local helper component / browser extension** to hand the pad to the web page — this is what was missing or not running
- Browser security settings can also block the helper, and different browsers handle the local device bridge differently

## Resolution Steps

1. Confirmed the signing pad worked correctly in **SignDesk standalone** (ruling out hardware/driver).
2. Checked the **browser signing integration** — the local helper/extension that bridges the pad to `sign.northline.corp`.
3. Identified and resolved the issue with the helper/extension (installed/enabled it, or cleared the browser setting blocking it).
4. Reloaded `sign.northline.corp` and pressed **Begin signing**.
5. Confirmed the **signing device was detected** in the browser.
6. Completed a test signature with Ethan to verify.

## Outcome

- Browser signing at `sign.northline.corp` detects the pad again.
- SignDesk standalone continues to work as before.
- Ethan can complete document signing in the browser.
- Issue confirmed fixed.

## Notes

- The split behaviour (**standalone works, browser doesn't**) is the key clue — it points to the **browser integration layer**, not the pad, driver, or USB connection.
- The browser signing flow depends on a **local helper/extension**; if it's removed, disabled, or blocked by policy, `sign.northline.corp` will report no signing device.
- If this recurs, check the **helper component and browser extension** first, then browser security settings.
- Related: see the **SignDesk signature pad blocked by policy** ticket — both involve the pad working in one path but not another.
