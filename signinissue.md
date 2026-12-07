# NorthMail and Meetly Prompting for Sign-In Every Time – Sam

## Situation

Sam reported that **NorthMail and Meetly ask him to sign in every single time he opens them**.

He had **reset his password twice**, with no difference.

## Diagnosis

Because the prompt happens **every launch** and survives password resets, the problem is not the password itself — it's that the **saved sign-in/authentication state is not being retained**.

Common causes:

- **Cached credentials** in Windows Credential Manager are stale or corrupt, so the apps fall back to prompting
- The apps' **"remember me"/stay-signed-in setting** is off, or being reset
- A **third-party cleaner/privacy tool** clearing cookies and tokens
- **Browser settings** (if the apps run in a browser or web view) blocking cookies or clearing them on exit
- **Conditional Access / MFA policy** forcing re-authentication each session
- **Profile or sync issues** preventing the authentication token from persisting

## Resolution Steps

1. Confirmed the apps prompt for sign-in on **every launch**, despite two password resets — ruling out a wrong-password cause.
2. Cleared **stale cached credentials** (Windows Credential Manager) for NorthMail and Meetly.
3. Checked the apps' **"stay signed in"** settings and enabled them where available.
4. Checked for **privacy/cleaner tools or browser settings** clearing cookies/tokens on exit, and adjusted.
5. Signed in fresh to both apps.
6. Closed and reopened both apps several times to confirm the sign-in **persisted**.
7. Verified with Sam that he was no longer prompted each time.

## Outcome

- Sign-in state now persists for both **NorthMail and Meetly**.
- Sam is no longer prompted on every launch.
- Issue confirmed fixed.

## Notes

- **Resetting the password twice** was a clear sign the problem wasn't the password — repeated prompts across two apps point to **credential/session persistence**, not authentication failure.
- When multiple apps prompt every time, the common factor is usually **cached credentials or cookie/token clearing**, not the apps themselves.
- If this recurs, check **Windows Credential Manager** and any **privacy/cleaner software** first.
- Related: see the **Tyler mail password** ticket — cached credentials were the likely cause there too.
