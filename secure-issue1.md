# Suspected Trojan from Supplier Invoice Zip – James (Security Incident)

## Situation

James opened a **zip file from what looked like a supplier invoice email**. The **antivirus raised a red warning**.

The antivirus stated it had **dealt with it**, so James carried on, but his **manager advised him to log it**. Everything appeared normal afterwards.

James asked for the machine to be checked and the ticket closed off.

## Diagnosis

The red AV warning on opening a zip attachment is consistent with a **malicious payload — reported as a Trojan**. Although the antivirus claimed to have dealt with it, a single AV action is **not sufficient evidence** that the endpoint is clean, so a **full scan** was required.

Because this is a potential **security incident** (malicious attachment, possible execution), it was **escalated to the security team** in line with incident process.

## Resolution Steps

1. Ran a **full antivirus scan** on James's machine.
2. Reviewed the scan results and the AV detection history for the zip/attachment.
3. **Removed the identified Trojan** from the machine.
4. Confirmed the full scan completed with **no further detections**.
5. Checked the machine for signs of persistence or unusual activity after the detection.
6. **Escalated the incident to the security team** for review and any further action (e.g. email search for the same sender, blocking the sender/attachment, checking other recipients).
7. Confirmed with James that the machine was working normally and closed off the ticket with the security team informed.

## Outcome

- Full scan completed; **Trojan removed**.
- No further detections on the machine.
- Incident **escalated to the security team**.
- Machine confirmed working normally.
- Ticket closed off.

## Notes

- A **red AV warning on opening an email attachment** should always be logged, even if the AV says it dealt with it — AV actions can be partial, and the payload may have executed before detection.
- **Escalation to the security team** was the correct step: the same malicious email may have gone to **other recipients**, and the sender/domain may need blocking.
- The **supplier invoice** lure is a common phishing pattern — worth reminding users not to open unexpected zip attachments, even from known-looking suppliers.
- If the security team find indicators of compromise, the machine may need **reimaging** rather than just cleaning.
- Related: see the **Nisha ZipExtract Pro** and **Omar Speedy Cleaner 2026** tickets — different in kind (PUPs, not malware), but all three involve **downloads/attachments and AV results being taken at face value**.
