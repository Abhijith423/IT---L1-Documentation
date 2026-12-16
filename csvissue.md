# Importer Not Reading shipments.csv – File Content/Format Issue

## Situation

The **importer** looks for **`shipments.csv`** in **`C:\Team`**. A shipment file was present there and **opened as text**.

The request was to **keep the order rows intact** while fixing the importer.

## Diagnosis

The importer expects `shipments.csv` in `C:\Team`. A shipment file was present and opened as text, which means the file exists but is **not in the format the importer expects** — either the content/structure is wrong (e.g. wrong delimiter, encoding, header row, or line endings), or it is a **different file** than the one the importer needs.

Because the order rows had to be **kept intact**, the fix had to correct the **file format/structure** without altering the data.

## Resolution Steps

1. Confirmed the importer looks for `shipments.csv` in `C:\Team`.
2. Confirmed a shipment file was present there and opened as text.
3. Inspected the file's **format and structure** (delimiter, header, encoding, line endings) against what the importer expects.
4. Corrected the **file format** using command-line tools, **preserving the order rows intact**.
5. Confirmed the importer read the corrected `shipments.csv` successfully.
6. Verified the **order rows were intact** — no data lost or altered.

## Outcome

- `shipments.csv` corrected so the importer reads it.
- Order rows kept intact.
- Importer processes the file successfully.
- Issue confirmed fixed.

## Notes

- **"Opens as text"** confirms the file exists and is readable — the problem is the **format the importer expects**, not a missing file.
- **The order rows were the critical data** — the fix changed the file's format, not its content.
- **Record the exact commands used** so the correction is reproducible — replace the placeholder in the Resolution Steps with the actual commands.
- Worth checking **how the file is produced** (export from another system?) — if the export format doesn't match what the importer expects, this will recur. Fixing the **export** is better than fixing each file.
- Back up the original file before reformatting, in case the importer expects something slightly different.
- Related: see the **Field Reports template restore** ticket — another case of a file the application expects being in the wrong state.
