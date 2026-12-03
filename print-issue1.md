# Printer Showing Offline After Replacement – Documents Stuck in Queue

## Situation

Since the floor printer was replaced, the user's computer showed the printer as **Offline** and documents were sitting in the **print queue**.

Key observations:

- Coworkers could print to the **same printer** without any trouble.
- The printer's own screen confirmed it was **connected to the network**.

Since other users could print successfully, the issue was isolated to the user's laptop rather than the printer itself.

## Diagnosis

Accessed the user's laptop and navigated to:

**Printers & Scanners → [Printer] → Printer Properties → Ports → Configure Port**

Found that the port was configured with the **old printer's IP address** (`10.10.10.93`), while the replacement printer was on a **new IP address** (`10.10.10.91`). The laptop was sending print jobs to the old address, which no longer responded.

## Resolution Steps

1. Accessed the user's laptop.
2. Opened **Printers & Scanners**.
3. Selected the printer and opened **Printer Properties**.
4. Navigated to the **Ports** tab.
5. Clicked **Configure Port**.
6. Changed the port IP address from `10.10.10.93` to `10.10.10.91` (the new printer's IP).
7. Clicked **Apply**, then **OK**.
8. Printed a **test page** to confirm.

## Outcome

- Port updated to the replacement printer's IP address.
- Test page printed successfully.
- Printer no longer shows as Offline and the queue cleared.
- Issue confirmed resolved.

## Notes

- The laptop was still pointing to the **old printer's IP address** after the hardware replacement.
- Coworkers were unaffected because their drivers/ports already pointed to the new address (or used a shared/print-server connection).
- If a printer is replaced in future, check the **port configuration** on affected machines and update to the new IP.
