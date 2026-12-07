# New Printer Setup – Canyon ImageWorks C5540 (Level 3, Claims Area)

## Situation

Facilities installed a **new Canyon ImageWorks C5540** on **level 3 by the claims area**. The sticker on the front showed the IP address **10.10.30.95**.

Devon asked for it to be **set up on his PC**. When printing from Word, the **only printer in the list was the old floor printer**. He tried **Add device in Settings**, and it **didn't find anything**.

## Diagnosis

The printer was not appearing in the Add device search — consistent with a printer that is **not discoverable by auto-discovery** (common for network printers on a different subnet/segment, or with discovery protocols disabled).

Since the IP address was known (from the device label), the correct approach was to **add the printer manually by IP address** rather than relying on auto-discovery.

## Resolution Steps

1. Confirmed the new printer's IP address from the device sticker: **10.10.30.95**.
2. Opened **Settings → Bluetooth & devices → Printers & scanners**.
3. Chose **Add device → Add manually**.
4. Selected **Add a printer using an IP address or hostname**.
5. Entered the IP address **10.10.30.95** and completed the wizard, installing the **Canyon ImageWorks C5540** driver.
6. Set the new printer as needed and printed a **test page** from Word.
7. Confirmed with Devon that printing worked.

## Outcome

- Canyon ImageWorks C5540 added to Devon's PC by IP address.
- Printer appears in the Word print list alongside the old floor printer.
- Test page printed successfully.
- Issue confirmed fixed.

## Notes

- **Auto-discovery did not find the printer** — adding manually by **IP address** worked, since the IP was known from the device label.
- Worth confirming the printer has a **static IP or DHCP reservation** — if the address changes, the PC's port will need updating (see the **printer offline after replacement** ticket for this exact failure).
- If other users in the claims area need the printer, the same manual IP setup (or a shared/print-server queue) will be needed.
