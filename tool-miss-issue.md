# Export Tool Missing Badges Folder – C:\Team\Exports\Badges

## Situation

The **export tool** writes to **`C:\Team\Exports\Badges`**.

The user could open **Exports**, but the **Badges** folder was **missing**. It had been present on the old PC, and the **vendor says the tool won't create it**.

## Diagnosis

The export tool expects the **`Badges`** folder to already exist under `C:\Team\Exports` — it **does not create it**. On the new PC, `Exports` was present but `Badges` was missing, so the tool had nowhere to write.

The fix was to **create the `Badges` folder** manually so the tool could write to it.

## Resolution Steps

1. Confirmed `C:\Team\Exports` existed and could be opened.
2. Confirmed `C:\Team\Exports\Badges` was missing.
3. Confirmed the vendor's statement that the tool does not create the folder itself.
4. Created the missing folder:

   ```cmd
   mkdir "C:\Team\Exports\Badges"
