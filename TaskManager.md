# SOP-007: Workstation Performance Lag — Runaway Background Process (`INC9101362`)

## Issue Symptom
User (**Aisha**) on workstation `NL-LPT-0520` reported severe system sluggishness and application freezing lasting over an hour.

## Diagnostic Steps
1. Connected remotely to workstation `NL-LPT-0520` and opened **Task Manager** (`Ctrl + Shift + Esc`).
2. Inspected the **Processes** tab and sorted by **CPU** and **Memory** utilization, observing overall CPU usage spiked at **66–69%**.
3. Identified a stalled/runaway background process (`UpdateHelper.exe`) consuming **41.6% CPU**, **640 MB Memory**, and **1.5 MB/s Disk I/O**.

## Root Cause
A hung background updater process (`UpdateHelper.exe`) entered a resource-intensive loop, starving active foreground applications of CPU and disk bandwidth.

## Resolution Steps
1. Selected the runaway background process **`UpdateHelper.exe`** in **Task Manager > Processes**.
2. Clicked **End task** to terminate the hung process and release CPU and memory resources.
3. Monitored **Task Manager** for 30 seconds to confirm overall CPU and Disk usage returned to normal idle levels.
4. Messaged the user (**Aisha**) to confirm workstation responsiveness had returned to normal.

## Verification
Confirmed with the user that system freezing and lag were completely resolved, documented the RCA in ticket `INC9101362`, and closed the incident.
