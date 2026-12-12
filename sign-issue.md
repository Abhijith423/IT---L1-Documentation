# Browser Signing – "No Signing Device Available" – James

## Situation

James reported that when he opens a document for signing in the **browser** at `sign.northline.corp` and presses **Begin signing**, it says **no signing device is available**.

However, when he uses **SignDesk on its own**, the pad **works fine**.

## Diagnosis

The pad itself is healthy — SignDesk standalone can see it. The failure is specific to the **browser-based signing flow** at `sign.northline.corp`.

The browser signing flow needs the **local signing integration enabled** — the bridge between the browser and the pad. If that toggle is off, the page reports no signing device even though the pad works in SignDesk standalone.

## Resolution Steps

1. Confirmed the signing pad worked correctly in **SignDesk standalone** (ruling out hardware/driver).
2. Checked the **local signing integration** for the browser flow at `sign.northline.corp`.
3. **Enabled the sign toggle** for the browser signing integration.
4. Reloaded `sign.northline.corp` and pressed **Begin signing**.
5. Confirmed the **signing device was detected** in the browser.
6. Completed a test signature with James to verify.

## Outcome

- Sign toggle enabled for the browser signing integration.
- Browser signing at `sign.northline.corp` detects the pad again.
- SignDesk standalone continues to work as before.
- Issue confirmed fixed and verified.

## Notes

- The split behaviour (**standalone works, browser doesn't**) is the key clue — it points to the **browser integration layer**, not the pad, driver, or USB connection.
- The browser signing flow depends on the **local signing integration being enabled**; if the toggle is off, `sign.northline.corp` will report no signing device.
- If this recurs, check the **sign toggle / browser integration** first, then browser extension and security settings.
- Related: see the **Ethan, Elena and Sofia** signing tickets — same symptom (standalone works, browser doesn't) and same fix area.
