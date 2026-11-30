# Ticket #01: Printer Error 0x000006ba — Print Spooler Disabled by Third-Party Optimizer

## Issue Symptom
User on workstation `NL-LPT-0602` reported being unable to print to `NL-PRINT-01 (Floor-Color)`. Opening the print queue displayed error `0x000006ba`: *"The local print spooler service is not running"*, and the **Print test page** option was unavailable.Last week an ad popped up offering to speed up my laptop, so I ran PC Speed Booster Pro and let it 'optimize' everything. It does feel a bit quicker, but now I can't print at all — Word says the printer isn't available and the printers in Settings all show as offline.

## Diagnostic Steps
1. Connected to remote workstation `NL-LPT-0602` and inspected **Printers & scanners > NL-PRINT-01 (Floor-Color)**.
2. Opened **Services** (`services.msc`) and checked the **Print Spooler** service status, finding it **Stopped** with its Startup type set to **Disabled**.
3. Checked the user's description and desktop notifications, discovering an unauthorized third-party utility (**PC Speed Booster Pro**) that had disabled 14 background Windows services during an automated "optimization" scan.

## Root Cause
An unapproved third-party optimization program (**PC Speed Booster Pro**) altered Windows service configurations and set the **Print Spooler** (`spoolsv.exe`) startup type to **Disabled**.

## Resolution Steps
1. Opened **Services** (`services.msc`) and double-clicked **Print Spooler**.
2. Changed **Startup type** from `Disabled` to **Automatic** and clicked **Apply**.
3. Clicked **Start** to bring the service status to **Running**, then clicked **OK**.
4. Uninstalled **PC Speed Booster Pro** via Windows **Installed apps** (`appwiz.cpl`) to prevent the software from disabling critical system services again.
5. Returned to **Printers & scanners > NL-PRINT-01 (Floor-Color)** and ran **Print test page**.

## Verification
Confirmed the test page printed successfully with zero errors in the print queue and advised the user against running unapproved third-party PC cleaner tools.
