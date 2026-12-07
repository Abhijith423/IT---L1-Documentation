# Meetly Call and Meeting Pop-Ups Not Showing – Sam

## Situation

Sam reported that when someone calls him on **Meetly**, or a **Meetly meeting is starting**, he no longer gets the **pop-up notification**. He only finds out when someone messages him asking where he is.

**Email pop-ups still work fine**, so notifications in general are working.

## Diagnosis

Since email notifications work, the problem is not the Windows notification system as a whole — it is specific to **Meetly**. That points to one of:

- **Meetly notifications disabled** in the app's own settings
- **Do Not Disturb / Focus Assist** set to allow email but suppress Meetly
- **Meetly's notification permission** turned off in Windows notification settings
- Meetly running in a state where it **isn't raising call/meeting alerts** (e.g. signed out, or background mode restricted)

## Resolution Steps

1. Confirmed email notifications worked — ruling out a general notification failure.
2. Checked **Meetly's own notification settings** and enabled call/meeting pop-ups.
3. Checked **Windows notification settings** for Meetly and ensured notifications were allowed.
4. Checked **Do Not Disturb / Focus Assist** and ensured Meetly was not being suppressed.
5. Restarted **Meetly** and tested a call/meeting notification.
6. Confirmed with Sam that pop-ups now appear for calls and meetings.

## Outcome

- Meetly call and meeting pop-ups are showing again.
- Email notifications continue to work as before.
- Issue confirmed fixed.

## Notes

- The split (**email works, Meetly doesn't**) was the key clue — it pointed to a **Meetly-specific** notification setting rather than a system-wide problem.
- Common causes: **Meetly notifications disabled in-app**, **Windows notification permission for Meetly off**, or **Focus Assist/DND** suppressing Meetly while allowing email.
- If this recurs, check the **app's own notification settings first**, then **Windows notification settings for the app**.
- Related: see the **Sam NorthMail/Meetly repeated sign-in** ticket — another Meetly-specific issue on the same machine.
