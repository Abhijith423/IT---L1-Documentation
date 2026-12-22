# Print Queue Stuck on "Deleting" – Aisha

## Situation

Aisha reported that her **print queue had four documents** in it that had said **'Deleting' since yesterday** and wouldn't go away, and **nothing new would print**.

She had **restarted the laptop twice**, and IT had her **restart the Print Spooler service on Friday** — it came back for about a minute and then **everything froze up again**.

She had a **client pack that had to go out that afternoon**.

## Diagnosis

Documents stuck in **'Deleting'** that won't clear, with the Print Spooler restarting and then freezing again, point to **corrupt print jobs in the spooler's queue folder** — not a service that simply stopped.

The Print Spooler restart on Friday cleared the queue momentarily, but the **corrupt job files were still in the spool folder**, so the spooler picked them up again and froze. The fix was to **stop the spooler, clear the stuck job files from the spool folder, and restart the spooler**.

## Resolution Steps

1. Confirmed the four documents were stuck in **'Deleting'** and the spooler had frozen again after Friday's restart.
2. Opened a **Command Prompt** (elevated).
3. Checked the spooler service state:

   ```cmd
   sc query spooler
