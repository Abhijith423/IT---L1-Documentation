# Browser Hijacked by SearchZen / Trojan Removal – Carlos

## Situation

Carlos reported that his **browser opened on a weird search site called SearchZen**, covered in ads, instead of the **intranet**. His **searches were also going through it**.

He ran the **antivirus scan** as the kitchen poster instructed, but it reported **no threats**, so he was unsure what else to do.

## Diagnosis

The symptoms — **browser homepage hijacked to SearchZen, ads injected, searches redirected** — are consistent with a **browser hijacker**, often installed alongside a Trojan or adware component that changes browser settings and shortcuts.

The **company antivirus reported no threats**, which is common for browser hijackers: many AV products do not flag the homepage/extension changes, and the malicious component may have been dormant or missed on the initial scan.

Because the AV gave a false negative, a **deeper scan and manual browser reset** were required.

## Resolution Steps

1. Ran a **deeper/full antivirus scan** and reviewed detection history.
2. **Removed the identified Trojan** from the machine.
3. **Reset the browser(s)** to default settings:
   - Restored the **homepage / startup page** to the intranet
   - Reset the **default search engine** away from SearchZen
   - Removed **unwanted extensions, toolbars and add-ons**
   - Cleared **cookies, cache and site data** as appropriate
4. Checked and corrected **browser shortcuts** (desktop/taskbar) in case they carried a redirect argument.
5. Restarted the browser and confirmed it opened on the **intranet** and searches used the **correct search engine**.
6. Confirmed with Carlos that the browser was back to normal.

## Outcome

- Trojan removed.
- Browser reset — homepage, search engine and extensions restored to normal.
- Browser no longer opens on SearchZen or routes searches through it.
- Issue confirmed fixed.

## Notes

- **A "no threats" result from the antivirus does not rule out a hijacker** — browser hijackers frequently evade AV detection, especially the settings changes themselves.
- **Resetting the browser** is essential after removing the malicious component: the hijack persists in the browser's own settings even after the malware is gone.
- **Check browser shortcuts** — hijackers often append a redirect URL to the shortcut's target, which survives a settings reset.
- If other users report the same SearchZen behaviour, treat it as a **wider infection** and check the network for the source.
- Related: see the **James Trojan from supplier invoice zip** ticket — another AV-flagged incident, but this one required a browser reset as well as removal.
