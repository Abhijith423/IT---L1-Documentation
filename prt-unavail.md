# Printers Unavailable on Ubuntu After Update – Sam

## Situation

Sam reported that he **could not print at all from his Ubuntu laptop** after **yesterday's update**:

- Every printer showed as **unavailable**
- The print dialog just **spun** without completing

Other people were printing to the **same printer** fine, so the issue was isolated to Sam's laptop, not the printer or network.

## Diagnosis

Since all printers became unavailable immediately after an update and other users were unaffected, the problem was local to the Ubuntu print service on Sam's laptop. The **CUPS (Common Unix Printing System)** service — which handles printing on Ubuntu — was not running after the update.

## Resolution Steps

1. Opened a **terminal** on Sam's Ubuntu laptop.
2. Checked the status of the CUPS print service.
3. Started the service with:

   ```bash
   sudo systemctl start cups

 ##status verified
   systemctl status cups
   
