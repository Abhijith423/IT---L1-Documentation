# Ubuntu Editor Cannot Save Over checklist-68.txt – Permissions Fix

## Situation

The user's **Ubuntu laptop** opens **`checklist-68.txt`** from **Documents**, but the **editor refuses to save over it**.

This is the user's **private working copy**. They need to **read and write** it, and **only their account** should have access.

## Diagnosis

The editor could open the file but **could not save over it** — that is a **file permissions** problem, not an editor fault. The file was not owned by, or not writable by, the user's account.

The requirement was: **owner read/write**, and **no access for anyone else** — i.e. permissions `600` (`-rw-------`) with the user as owner.

## Resolution Steps

1. Confirmed the file opened but could not be saved over — pointing to permissions, not the editor.
2. Checked the file's current ownership and permissions:

   ```bash
   ls -l ~/Documents/checklist-68.txt
