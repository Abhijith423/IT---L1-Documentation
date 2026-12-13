# PrintStation C33 Offline After PC Restore – Marcus (Sales)

## Situation

Since IT restored Marcus's PC after its drive was replaced, the **Northline PrintStation C33 in 3rd Floor Engineering** showed **Offline** on his PC.

He needed it for **supplier quotes**. A **colleague had just printed to the same machine**, and the printer's **own test page came out too**. **Restarting his PC did not help**.

Marcus asked that his **other printers and saved settings be kept as they were**.

## Diagnosis

The printer was working — a colleague printed to it and its own test page came out — so the printer, network and driver were fine. The problem was **local to Marcus's PC**.

After the restore, the printer **port on Marcus's PC was pointing at the wrong address**. The printer's port needed to be updated to the correct IP, **without disturbing his other printers or settings**.

## Resolution Steps

1. Confirmed a colleague could print to the same printer, and the printer's own test page worked — ruling out the printer and network.
2. Confirmed restarting Marcus's PC did not resolve it — pointing to a local port configuration.
3. Opened **Printers & Scanners → [Northline PrintStation C33] → Printer Properties → Ports → Configure Port**.
4. Found the port was **pointing at the wrong address**.
5. **Changed the port address to 10.10.10.91** (the printer's correct IP).
6. Clicked **Apply**, then **OK**.
7. Printed a test page from Marcus's PC to confirm.
8. Confirmed **his other printers and saved settings were unchanged**.
9. Verified with Marcus that he could print supplier quotes.

## Outcome

- Port address corrected to **10.10.10.91**.
- PrintStation C33 no longer shows Offline on Marcus's PC.
- Test page printed successfully.
- Other printers and saved settings left as they were.
- Issue confirmed fixed.

## Notes

- The **printer was working for others** — the issue was Marcus's PC port pointing at the wrong address after the restore.
- The fix was made **only to the affected printer's port**, so the rest of Marcus's printers and settings were untouched, as requested.
- If the printer's IP changes in future, check the **port configuration** on affected machines.
- Worth checking whether **other restored PCs** have the same wrong port address — the restore may have deployed the old IP to other machines too.
- Related: see the **printer offline after replacement** ticket — same symptom and fix (port pointing at the old IP), and the **Devon Canyon C5540 setup** ticket for the same IP range.
