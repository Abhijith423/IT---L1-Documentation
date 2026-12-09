# Signature Pad Not Capturing – Capture Service Not Running – Amara

## Situation

Amara reported that the **signature pad at her desk lights up**, but when a customer signs, **nothing appears**, and **SignDesk says the capture service isn't running**.

It was **working yesterday**.

## Diagnosis

The pad lighting up means it is **receiving power and is detected** — so the hardware and USB connection are fine. The failure is at the **software layer**: SignDesk reports the **capture service isn't running**.

That points to the **SignDesk capture service** on the machine having **stopped or failed to start** (e.g. after a restart, update, or crash), rather than a fault with the pad itself.

## Resolution Steps

1. Confirmed the pad **lit up** — ruling out a dead pad or disconnected USB.
2. Confirmed **SignDesk reported the capture service isn't running**.
3. Opened **Services** (`services.msc`) on the machine.
4. Located the **SignDesk capture service**.
5. **Started the service** (and set it to start automatically if it was set to manual/disabled).
6. Reopened **SignDesk** and confirmed the service was detected.
7. Tested a signature on the pad and confirmed it **captured and appeared on screen**.
8. Confirmed with Amara that customer signing worked normally.

## Outcome

- SignDesk capture service started (and set to start automatically).
- Signature capture works — signatures appear on screen.
- Issue confirmed fixed.

## Notes

- The **pad lighting up** was the key clue — it ruled out hardware/USB and pointed to the **capture service**.
- The service had stopped since yesterday; if it **stops again**, check the **Windows Event Log** for the service failure and whether a dependency is failing.
- Setting the service to **start automatically** prevents it failing silently after a reboot.
- Related: see the **Ethan/Elena browser signing** tickets and the **SignDesk blocked by policy** ticket — all involve the pad working in one path but not another, pointing to the **software layer** rather than hardware.
