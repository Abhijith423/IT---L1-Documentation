# Northline Monitor – DC-CRP-203: DNS Server Stopped & Virtual Disk Degraded

## Situation

Northline Monitor raised two correlated alerts on **DC-CRP-203 (10.20.30.203)**:

- **CRITICAL** — service "DNS Server" Stopped
- **MAJOR** — virtual disk 0 Degraded — Slot 2 Failed

Both were first seen **within four minutes of each other**.

Business contact: **Imani Johnson**.

## Diagnosis

The DNS Server service stopping and **virtual disk 0 becoming degraded due to a failed physical disk in Slot 2** on the same domain controller, within minutes of each other, pointed to a **storage fault causing the service failure** — not two independent problems.

With the physical disk failed and the array degraded, the DNS service could not continue and had stopped. The fix was to **replace/rebuild the failed disk in Slot 2 and restart the services**.

## Resolution Steps

1. Confirmed the **DNS Server service was stopped** and **virtual disk 0 was degraded due to Slot 2 failure** on DC-CRP-203.
2. Confirmed both alerts were raised within four minutes of each other — consistent with the storage fault causing the service failure.
3. Accessed the **services** and confirmed the DNS Server service state.
4. Accessed the **hardware/storage** view and confirmed **Slot 2 had failed**.
5. **Rebuilt the array / replaced the failed disk in Slot 2**.
6. **Restarted the slots / storage** to bring the disk back into service.
7. **Restarted the DNS Server service**.
8. Confirmed the **virtual disk was no longer degraded** and the **DNS Server service was running**.
9. Verified monitoring cleared both alerts.
10. Confirmed with the business contact (Imani Johnson) that the host was working normally.

## Outcome

- Failed disk in Slot 2 rebuilt/replaced.
- Virtual disk 0 no longer degraded.
- DNS Server service restarted and running.
- Both monitoring alerts cleared.
- Issue confirmed fixed.

## Notes

- The **two alerts were correlated** — the disk failure caused the DNS service to stop. Treating them as one fault (storage) was the right approach, not two separate fixes.
- **DNS Server stopped on a domain controller** is significant — it can affect name resolution for other hosts, so this was correctly treated as CRITICAL.
- **Restarting the service alone would not have fixed it** — the underlying disk failure had to be addressed first, otherwise the service would fail again.
- Worth checking **why Slot 2 failed** — age, batch, or an I/O issue — and whether the array is now fully healthy.
- Related: see the **APP-FTW-52 Slot 3 disk failure** ticket — same pattern (virtual disk degraded due to a failed physical disk), same fix (replace/rebuild), different host.
