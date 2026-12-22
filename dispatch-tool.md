# Dispatch Tool – Add B4 to bays.txt

## Situation

The **dispatch tool** reads **`C:\Ops\bays.txt`** from top to bottom, **one bay per line**.

**A1** and **A2** were already in the file. The request was to **add B4 at the end** so all three get their pickup.

## Diagnosis

The dispatch tool reads `C:\Ops\bays.txt` **in order, one bay per line**. B4 was missing from the file, so it was not being picked up.

The fix was to **append B4 as a new line at the end** of `bays.txt`, leaving the existing A1 and A2 lines unchanged and in order.

## Resolution Steps

1. Confirmed `C:\Ops\bays.txt` existed and contained **A1** and **A2**, one per line.
2. Confirmed the dispatch tool reads the file **top to bottom, one bay per line**.
3. Appended **B4** at the end of the file using the command line:

   ```cmd
   echo B4>> C:\Ops\bays.txt
