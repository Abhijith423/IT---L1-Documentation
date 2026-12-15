# Field Reports Template – Restore Working Copy from Master

## Situation

**Field Reports** expects the working template at `C:\Team\active.tpl`.

The approved master template is at `C:\Team\Master\report-v3.tpl`.

The working copy needed to be **restored from the master**, while **keeping the master in place** for future resets.

## Diagnosis

Field Reports was failing because the expected working copy at `C:\Team\active.tpl` was missing or no longer matched the approved master. The approved master at `C:\Team\Master\report-v3.tpl` was intact, so the fix was to **copy the master over the working location** without modifying the master.

## Resolution Steps

1. Confirmed the approved master existed at `C:\Team\Master\report-v3.tpl`.
2. Confirmed the working copy at `C:\Team\active.tpl` was missing or incorrect.
3. Copied the master to the working location, overwriting the working copy:

   ```cmd
   copy /Y "C:\Team\Master\report-v3.tpl" "C:\Team\active.tpl"
