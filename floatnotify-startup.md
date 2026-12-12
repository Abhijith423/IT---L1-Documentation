# Floating Notes Window Always on Top and Returning at Startup – Maya

## Situation

Maya reported that a **little notes window** was sitting in the **bottom corner of her screen** and **stays on top of everything**.

She **couldn't get it behind her spreadsheet** no matter what she clicked, and it was **covering the totals row she needed**. She had **closed it a few times** and it **comes back every morning when she turns the machine on**.

She thought she had **installed it years ago** and **didn't want it any more**.

## Diagnosis

The notes app was configured to **launch at startup** and to **stay always-on-top**. Closing the window only closed that session — it did not stop the app from starting again at the next boot, which is why it returned every morning.

The fix was to **stop it launching at startup** and remove/disable it so it no longer ran.

## Resolution Steps

1. Confirmed the notes window was **always-on-top** and **returning after every restart**.
2. Opened **Task Manager**.
3. Went to the **Startup apps** tab.
4. Located the **notes app** in the startup list.
5. **Disabled** it from starting at startup.
6. Ended the running instance of the notes app.
7. Restarted the machine to confirm it did **not** come back.
8. Verified with Maya that the window was gone and her spreadsheet totals row was visible.

## Outcome

- Notes app **disabled from startup**.
- Running instance ended.
- Window no longer returns after restart.
- Spreadsheet totals row no longer covered.
- Issue confirmed fixed.

## Notes

- **Closing a window does not stop an app launching at startup** — the startup entry is what makes it return every morning.
- **Task Manager → Startup apps → Disable** stops it launching without uninstalling it, which is often enough for an app the user no longer wants.
- If Maya wants it **fully removed**, uninstall it via **Settings → Apps → Installed apps** in addition to disabling startup — disabling alone leaves the app installed.
- If it still returns after disabling startup, check **Task Scheduler**, **services**, and the app's **own settings** (some note apps have a "start with Windows" option inside the app).
- Worth checking whether the app has a **"pin on top" / always-on-top** setting to turn off, in case Maya ever wants to use it again.
- Related: see the **Omar Speedy Cleaner** and **Nisha ZipExtract Pro** tickets — other cases of unwanted software being removed or disabled.
