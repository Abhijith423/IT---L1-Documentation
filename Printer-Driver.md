# SOP-006: Printer Driver Error (Code 43) Resolution (`INC8000854`)

## Issue Symptom
User (**Ravi Patel**, Finance) on workstation `NL-LPT-0633` reported inability to print to shared network printer **Northline PrintStation C33 - Receiving**, noting that nearby colleagues could print normally.

## Diagnostic Steps
1. **Isolated Scope:** Confirmed the issue affected only `NL-LPT-0633` while the shared printer functioned normally for other users.
2. **Checked Printer Status & Queue:** Opened **Printers & scanners** (`NL-LPT-0633`), observing ` PrintStation C33 - Receiving` listed as **Offline**.
3. **Identified Specific Error Code:** Opened the print queue and ran a test page, which failed with **Error - Printing**: *"The printer driver reported an error (Code 43). Windows could not render the test page. Update, roll back or reinstall the driver in Device Manager."*

## Root Cause
Corrupted or outdated **HelixPrint Universal Printing PCL 6** driver on workstation `NL-LPT-0633` triggered a Windows Device Manager **Code 43** rendering failure.

## Resolution Steps
1. Opened **Device Manager** (`devmgmt.msc`) on `NL-LPT-0633` and expanded **Print queues**.
2. Right-clicked **HelixPrint Universal Printing PCL 6** and opened **Properties > Driver**.
3. Clicked **Update Driver** to install the updated driver package (`Canyon Imaging`).
4. Returned to **Printers & scanners**, verified that `Northline PrintStation C33 - Receiving` changed from **Offline** to **Ready**, and cleared any stalled print jobs.
5. Executed **Print test page** to confirm proper rendering and output.

## Verification
Confirmed the Windows Printer Test Page printed cleanly with zero errors in the queue and notified the user prior to closing ticket `INC8000854`.
