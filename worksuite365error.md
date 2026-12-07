# WorkSuite 365 Closes Immediately on Launch – Cole Thompson (Facilities)

## Situation

Cole Thompson (Maintenance Planner, Facilities) reported that **WorkSuite 365 would not stay open** on his laptop.

- It **started**, then a couple of seconds later **disappeared** — no error message
- Everything else on the laptop worked fine
- He had **not installed anything new**

Cole asked for the issue to be looked at **remotely**.

## Diagnosis

The application launched but crashed silently within seconds, with no error and no recent installs. That pattern points to **corrupted application files or a damaged installation**, rather than a missing dependency, permissions issue, or user error — those usually produce an error message or fail to launch at all.

The standard fix for an Office/365-style application that starts and immediately closes is a **repair of the installation**, which replaces corrupted binaries and registry entries without requiring a full reinstall.

## Resolution Steps

1. Connected to Cole's laptop **remotely**.
2. Confirmed WorkSuite 365 launched and then closed within a few seconds (reproduced the fault).
3. Opened **Settings → Apps → Installed apps** (or Control Panel → Programs).
4. Selected **WorkSuite 365** and chose **Modify**.
5. Ran the **Repair** option, completing the repair process.
6. Relaunched WorkSuite 365 and confirmed it **stayed open**.
7. Verified with Cole that the application was working normally.

## Outcome

- WorkSuite 365 repaired via **Modify → Repair**.
- Application now launches and stays open.
- Issue confirmed fixed.

## Notes

- A **silent crash seconds after launch** with no error typically indicates **corrupted installation files**, not a configuration or permissions problem.
- **Modify → Repair** fixes this without a full reinstall and preserves user settings and data.
- If the repair does not resolve it, next steps would be a **full uninstall/reinstall**, or checking the **Windows Event Viewer → Application log** for the crash details.
- Worth checking whether **other users** on the same WorkSuite 365 build are affected — if so, the issue may be with the deployment rather than the individual machine.
