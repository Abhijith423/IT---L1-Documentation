# Company Sites "Address Cannot Be Found" After Maintenance – Imani (HR)

## Situation

Imani from Human Resources reported that, since the maintenance notice said the internal sites were back, **company sites still said their address could not be found** on her PC. She needed the **staff directory**.

**Public websites opened normally**, and the **colleague next to her could open the same company pages**. **Closing and reopening the browser did not help**.

Imani asked that her **working connection and saved Wi-Fi networks be left alone**.

## Diagnosis

Public websites working and a colleague opening the same company pages confirmed the **network, internet and company sites were fine** — the problem was **local to Imani's PC**.

The company sites failing with "address cannot be found" while public sites work points to a **DNS resolution problem** on the machine — specifically a **stale DNS cache** left from before the maintenance. Closing and reopening the browser does not clear the OS-level DNS cache, which is why it didn't help.

## Resolution Steps

1. Confirmed public websites worked and a colleague could open the same company pages — ruling out the network and the sites.
2. Confirmed the issue was local to Imani's PC and persisted after reopening the browser.
3. Ran `ipconfig /all` to check the machine's network configuration and DNS servers.
4. Ran `ipconfig /displaydns` to review the DNS cache.
5. Ran `ipconfig /flushdns` to clear the stale DNS cache.
6. Reloaded the company sites and confirmed they resolved.
7. Verified with Imani that the staff directory and other company pages opened.
8. Left her working connection and saved Wi-Fi networks untouched, as requested.

## Outcome

- DNS cache flushed.
- Company sites resolve and open correctly.
- Staff directory accessible.
- Working connection and saved Wi-Fi networks left unchanged.
- Issue confirmed fixed.

## Notes

- **Public sites working + colleague unaffected** was the key clue — it ruled out the network and pointed to local DNS resolution.
- **Reopening the browser does not clear the OS-level DNS cache** — the stale entry persists, which is why the error continued.
- `ipconfig /all` confirms the DNS servers in use; `ipconfig /displaydns` shows cached entries; `ipconfig /flushdns` clears them.
- The **maintenance window** is the likely trigger — if internal addresses changed during maintenance, machines that had cached the old records would fail until the cache was flushed.
- If this recurs for other users, the **maintenance process** should include a DNS cache flush or a shorter DNS TTL for internal records.
- Related: see the **intranet DNS flush** ticket — identical cause and fix.
