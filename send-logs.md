# PC Not Sending Logs / Out of Compliance – Log Collector Service Stopped – Priya

## Situation

Priya reported that **IT security emailed to say her PC "isn't sending logs" and is out of compliance**. She didn't know what that meant but was asked to log a ticket.

## Diagnosis

The PC not sending logs means the **service responsible for collecting and forwarding logs** had **stopped or been paused**. With that service not running, the machine fails to report to the security/monitoring system, which is why it was flagged as **out of compliance**.

This is a **service state problem**, not a fault with the machine or the user's work — the PC was otherwise working normally.

## Resolution Steps

1. Confirmed the PC was working normally for the user — the issue was only log reporting.
2. Opened **Services** (`services.msc`).
3. Located the **log collection / monitoring service** (WebSCV).
4. Found the service was **paused/stopped**.
5. **Started the service** and set it to run.
6. Confirmed the service was running.
7. Confirmed the PC was reporting logs again and back in compliance.

## Outcome

- Log collector service (WebSCV) started.
- PC sending logs again.
- Compliance status restored.
- Issue confirmed fixed.

## Notes

- The PC was **otherwise working normally** — the issue was only the **log collection service** being stopped, not a fault with the machine or the user's work.
- **Services can stop for several reasons**: a crash, an update, a dependency failing, or a manual/policy change. Worth checking the **Event Log** for why WebSCV stopped, since a service that stops repeatedly needs a root-cause fix.
- **Set the service to Automatic** if it isn't already — starting it fixes today, but if it's set to manual it may not start after the next reboot (same pattern as the Windows Audio and Print Spooler tickets).
- Compliance flags like this are worth **prioritising** — a machine out of compliance may be **blocked from the network** or flagged in security reports, so it affects the user even though their work seems fine.
- Related: see the **Ethan/Henry Windows Update compliance** tickets — other cases where a machine fell out of compliance and was at risk of being blocked.
