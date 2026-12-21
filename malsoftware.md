# Speedy Cleaner 2026 – Unwanted Software Removal – Sofia

## Situation

Sofia installed **Speedy Cleaner 2026** some time ago from a **download site**. It now **scans on every start** and **blocks the desktop for a minute**.

She ran the **company antivirus**, which reported **no threats**. She asked for it to be **removed properly**.

## Diagnosis

This is **unwanted software / a potentially unwanted program (PUP)**, not necessarily malware. That is why the antivirus reported no threats — many AV products do not flag PUPs that run startup scans and nag screens.

The **scan on every start** indicates Speedy Cleaner 2026 had registered a **startup entry** (and possibly a scheduled task or service), which is why it ran on every boot and blocked the desktop while it scanned.

## Resolution Steps

1. Confirmed Speedy Cleaner 2026 was running a scan on every start and blocking the desktop.
2. Removed **Speedy Cleaner 2026** via **Settings → Apps → Installed apps** (or Control Panel → Programs and Features).
3. Checked **Startup** entries (Task Manager → Startup) and removed any Speedy Cleaner items.
4. Checked **Task Scheduler** and **Services** for leftover entries and removed them.
5. Checked for and removed any **leftover folders** from the download-site install.
6. Restarted the PC and confirmed the scan no longer ran and the desktop was not blocked.
7. Confirmed with Sofia that the issue was resolved.

## Outcome

- Speedy Cleaner 2026 removed.
- Startup scan no longer runs.
- Desktop is no longer blocked at start.
- Issue confirmed fixed.

## Notes

- **Antivirus reporting no threats does not mean the software is benign** — PUPs and adware often pass AV checks but still degrade the user experience.
- Software installed from **download sites** should be avoided; use approved sources or the software portal.
- If the scan still runs after uninstall, check **Startup**, **Task Scheduler** and **Services** for leftover entries — PUPs often leave these behind.
- This is the **third Speedy Cleaner 2026 ticket** (Omar and one other, plus this) — the same download-site PUP keeps appearing on endpoints. Worth raising with users/management and checking whether the **software restriction policy** should block these installers.
