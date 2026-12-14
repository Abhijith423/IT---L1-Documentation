# S: Drive & HR Site Failures – Clock Drift / Windows Time Service – Nisha

## Situation

Nisha reported that since this morning her **S: drive wouldn't open** and the **HR site said her "session is invalid"**.

She noticed her **PC clock was 7 minutes out** compared to her phone. She had **fixed the time by hand before** and it **drifts again**.

## Diagnosis

The S: drive and HR site failures, combined with a **7-minute clock drift**, point to a **system clock problem** rather than separate faults with the drive and the website.

Kerberos authentication (used by domain resources like the S: drive and the HR site) tolerates only a **small time difference** (typically 5 minutes) between the client and the domain. A 7-minute drift causes **authentication failures** — the drive won't open and the HR site rejects the session as invalid.

The drift recurring after manual correction meant the **Windows Time service was not running or was paused**, so the machine was not syncing with a time source.

## Resolution Steps

1. Confirmed the PC clock was **7 minutes out** and that the S: drive and HR site failures coincided with it.
2. Opened **Windows Time** service settings.
3. Checked the Windows Time service and found it was not running / paused.
4. **Started the Windows Time service** and set it to run.
5. Confirmed the clock **corrected to the correct time**.
6. Confirmed the **S: drive opened** and the **HR site accepted the session**.
7. Verified with Nisha that both were working.

## Outcome

- Windows Time service started and running.
- Clock corrected to the correct time.
- S: drive opens successfully.
- HR site accepts the session.
- Issue confirmed fixed.

## Notes

- The **clock drift was the root cause** — the S: drive and HR site failures were **symptoms of authentication failing due to time skew**, not separate problems.
- **Manual time correction doesn't stick** if the Windows Time service isn't running — the clock drifts again, which is exactly what Nisha had experienced.
- If the clock keeps drifting, check the **time source** (`w32tm /query /source`) and whether the machine can reach the domain time server.
- If the service **stops again**, check the Event Log and whether a policy or third-party tool is disabling it.
- Related: see the **Zoe clock drift** ticket — identical cause and fix.
