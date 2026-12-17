# Label Station Selecting A4 Instead of A6 – paper.cfg

## Situation

The **label station** reads one line from **`C:\Team\paper.cfg`** at startup.

Current stock is **A6**, and the vendor's setup sheet says that line should be **A6**. The station kept **selecting A4** instead.

## Diagnosis

The label station reads its paper size from one line in `C:\Team\paper.cfg` at startup. It was selecting A4 instead of A6, so the **value on that line in `paper.cfg` was not A6** — either it was still set to A4, or the file had an incorrect/old value.

The fix was to set that line to **A6** (as the vendor's setup sheet specifies) and restart the station so it reads the updated file.

## Resolution Steps

1. Confirmed the label station reads `C:\Team\paper.cfg` at startup.
2. Confirmed current stock is **A6** and the vendor setup sheet specifies **A6**.
3. Opened `C:\Team\paper.cfg` and checked the paper-size line.
4. Found it was set to **A4** (or not A6).
5. **Changed that line to A6** and saved the file.
6. Restarted the label station so it **re-read `paper.cfg` at startup**.
7. Confirmed the station selected **A6**.
8. Verified with the user that labels were printing correctly.

## Outcome

- `C:\Team\paper.cfg` paper-size line set to **A6**.
- Label station restarted and now selects **A6**.
- Issue confirmed fixed.

## Notes

- The station only reads `paper.cfg` **at startup** — so a change to the file requires a **restart** of the station to take effect.
- The **vendor's setup sheet** was the authority for the correct value (**A6**), and the current stock matched it — the config file was simply out of date or wrong.
- Worth checking **why the file said A4** — if another station or a setup script writes to `paper.cfg`, it may revert. Consider **making the file read-only** or checking what else writes to it.
- If a future stock change is needed, update `paper.cfg` and restart the station.
- Related: see the **Field Reports template restore** and **shipments.csv importer** tickets — all three involve **`C:\Team` files the application reads at startup**, and all three were fixed by correcting the file and restarting the app.
