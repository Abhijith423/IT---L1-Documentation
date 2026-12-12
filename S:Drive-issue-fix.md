# S: Drive & HR Site Failures – Clock Drift / Windows Time Service – Zoe

## Situation

Zoe reported that since this morning her **S: drive wouldn't open** and the **HR site said her "session is invalid"**.

She noticed her **PC clock was 13 minutes out** compared to her phone. She had **fixed the time by hand before** and it **drifts again**.

## Diagnosis

The S: drive and HR site failures, combined with a **13-minute clock drift**, point to a **system clock problem** rather than separate faults with the drive and the website.

Kerberos authentication (used by domain resources like the S: drive and the HR site) tolerates only a **small time difference** (typically 5 minutes) between the client and the domain. A 13-minute drift causes **authentication failures** — the drive won't open and the HR site rejects the session as invalid.

The drift recurring after manual correction meant the **Windows Time service was not running or was paused**, so the machine was not syncing with a time source.

## Resolution Steps

1. Confirmed the PC clock was **13 minutes out** and that the S: drive and HR site failures coincided with it.
2. Opened **Services** (`services.msc`).
3. Found the **Windows Time** service was **paused/stopped**.
4. **Started the Windows Time service** and set it to run.
5. Ran a **time resync** from the Command Prompt:

   ```cmd
   w32tm /resync
