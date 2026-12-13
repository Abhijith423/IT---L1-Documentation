# Storage Controller Degraded – APP-FTW-52, Physical Disk Slot 3 Failed

## Situation

Northline Monitor raised a **MAJOR** alert:

- **Host:** APP-FTW-52 (10.20.32.52)
- **Check:** storage controller / virtual disk 0
- **State:** Degraded — physical disk Slot 3 Failed

A second drive in the same batch was showing early warnings, so the first needed replacing today. All services were running. Raised for the NOC hardware runbook; business contact Omar Hassan.

## Diagnosis

The storage controller reported **virtual disk 0 as degraded** because **physical disk Slot 3 had failed**. The array was still serving — services were running — but running degraded means reduced redundancy, and a **second drive in the same batch showing early warnings** increased the risk of a further failure.

The failed disk needed to be replaced and the array rebuilt to restore redundancy.

## Resolution Steps

1. Confirmed the monitoring alert: **Slot 3 failed, virtual disk 0 degraded** on APP-FTW-52.
2. Confirmed all services were still running.
3. Noted the **second drive in the same batch showing early warnings** — flagged as a risk.
4. **Replaced the failed physical disk in Slot 3** and **rebuilt the array**.
5. Confirmed the **virtual disk returned to healthy (not degraded)**.
6. Verified all services continued running normally.
7. Confirmed with the business contact (Omar Hassan) that the host was running normally.

## Outcome

- Failed disk in Slot 3 replaced and array rebuilt.
- Virtual disk no longer degraded.
- All services running normally.
- Issue confirmed fixed.

## Notes

- The array was **degraded but serving** — services were up, but redundancy was reduced. A second drive in the same batch showing early warnings raised the risk, which is why replacement was same-day.
- **Rebuild restored redundancy** — but the **second drive in the same batch with early warnings should still be monitored/replaced**. A rebuild only protects against the next failure if the remaining disks are healthy.
- **Batch-level disk failures** are worth raising with the supplier — if two drives from the same batch are failing, others may too.
- Worth confirming the **rebuild completed successfully** (not just started) and that the **virtual disk shows healthy** in the controller.
- Raised for the **NOC hardware runbook** — check whether the runbook should include **batch-failure escalation** (i.e. replacing all drives from a suspect batch, not just the failed one).
- Related: see the **fourth floor switch** and **RTR-BR-76 guest wireless** tickets — other monitoring-raised infrastructure faults.
