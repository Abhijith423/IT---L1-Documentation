# SOP-012: Scanner Acquisition Driver Installation — TWAIN x64 (`INC6649595`)

## Issue Symptom
User (**Natalia**) relocated to a hot-desk workstation (`NL-DSK-0626`) and reported inability to scan contracts using **ScanDesk Capture**, receiving the prompt: *"Install the ScanStation acquisition driver on this workstation."*

## Diagnostic Steps
1. Connected remotely to workstation `NL-DSK-0626` and launched **ScanDesk Capture**.
2. Inspected the **Scan** tab and verified that `ScanStation D70` was selected (`192.0.2.45`), but the client flagged a missing local acquisition driver.
3. Navigated to **Workstation ,  All tools > Driver installation** and confirmed that the **TWAIN x64** driver interface was not installed on this hot-desk machine.

## Root Cause
Because the user moved to a shared hot-desk workstation (`NL-DSK-0626`), the required **TWAIN x64** scanner acquisition driver had not yet been provisioned locally for **ScanStation D70**.

## Resolution Steps
1. Opened **ScanDesk Capture** on remote workstation `NL-DSK-0626`.
2. Navigated to **Workstation, All tools > Driver installation**.
3. Selected **TWAIN x64** under **Driver interface** and installed the acquisition driver package (`Installed - TWAIN x64 - ScanDesk workstation (TWAIN)`).
4. Verified under **Workstation tools > Scanner selection** that `ScanStation D70` showed **Connected** over LAN.
5. Returned to the **Scan** tab, confirmed the driver warning disappeared, and verified with the user (**Natalia**) that contract scanning operated properly.

## Verification
Confirmed with Natalia via chat that scanning worked cleanly on `NL-DSK-0626`, documented resolution notes, and closed ticket `INC6649595`.
