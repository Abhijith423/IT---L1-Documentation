# NorthMail Won't Start – Error 0xc0000135 (Missing .NET Runtime)

## Situation

Priya reported that **NorthMail would not open** on her laptop. Clicking it showed a box for a second saying it **couldn't start**, then nothing.

She had written down the error code: **0xc0000135**. NorthMail was **working when she left on Friday**, and she had **not installed anything**. Her **mail still worked on her phone**, confirming the account itself was fine.

Priya had a **client call at two** and needed the thread in NorthMail.

## Diagnosis

Error **0xc0000135** is the standard Windows error for **"application failed to initialise"** — commonly caused by a **missing .NET runtime** that the application depends on.

Checking the machine confirmed that **NorthMail's required .NET runtime (6.0) was not installed**. The application was failing at launch because its runtime dependency was absent, not because of a problem with her account or the mail service.

This explains why it worked on Friday and not now: the runtime was either removed, or NorthMail was updated to require a runtime that was never installed on this machine.

## Resolution Steps

1. Confirmed the error code **0xc0000135** and that the account worked on another device (phone) — ruling out a mail account issue.
2. Confirmed **NorthMail's required .NET 6.0 runtime was not installed** on the laptop.
3. Opened the **Company Software Portal**.
4. Located and **installed the .NET 6.0 runtime**.
5. Launched **NorthMail** and confirmed it opened successfully.
6. Confirmed Priya could access the thread she needed ahead of her **2pm client call**.

## Outcome

- .NET 6.0 runtime installed via the Company Software Portal.
- NorthMail launches and opens normally.
- Priya has access to her mail and the required thread before her client call.
- Issue confirmed fixed.

## Notes

- **Error 0xc0000135** is a missing-runtime error, not an account or mail-service fault — the phone working confirmed the account was fine.
- The required dependency was **.NET 6.0**, available from the **Company Software Portal**.
- If other users report NorthMail failing with the same code, the runtime may be **missing from the standard build** — worth checking the deployment image rather than fixing per machine.
- Related: see the **Cole Thompson WorkSuite 365 crash** ticket — a different launch failure (corrupted install) with a different fix (repair).
