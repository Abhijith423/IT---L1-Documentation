# FileZilla Installation on Ubuntu – Password Prompt (Andre)

## Situation

Andre needed **FileZilla (FTP client)** installed on his **Ubuntu laptop** to upload files to the supplier portal. His manager had **approved the request**.

When he tried to install it, the installer **asked for a password he did not have**.

## Diagnosis

On Ubuntu, installing software requires **administrator privileges** (`sudo`). The password prompt was the system asking for a **local admin/sudo password**, which Andre did not have as a standard user.

The approval was a **business approval** for the software, not an admin credential — so the install needed to be performed with elevated rights.

## Resolution Steps

1. Confirmed the manager's approval for FileZilla was on the request.
2. Installed **FileZilla** on Andre's Ubuntu laptop using administrator privileges.
3. Confirmed the installation completed successfully.
4. Launched FileZilla and verified it opened.
5. Confirmed with Andre that he could use it to connect to the supplier portal.

## Outcome

- FileZilla installed successfully on Andre's Ubuntu laptop.
- Andre can use it to upload files to the supplier portal.
- Issue confirmed fixed.

## Notes

- The password prompt was Ubuntu asking for **administrator/sudo credentials** — standard users cannot install software without elevation.
- A **manager approval** covers the business decision to allow the software; it does **not** grant the user admin rights.
- If Andre needs to install approved software regularly, consider whether a **software portal / managed deployment** is more appropriate than per-install elevation.
- Related: see the **Sam Ubuntu printing** ticket — another Ubuntu-specific fix on the same platform.
