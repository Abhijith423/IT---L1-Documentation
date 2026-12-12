# S: Drive Credential Error After Password Change – Tyler

## Situation

Tyler reported that his password expired last week, so he changed it. Since then his S: drive wouldn't open — it said the user name or password is incorrect.

He was logged into Windows with the new password, and email worked fine. It was only the S: drive. Oliver had mentioned something about a saved password, but Tyler didn't know where that would be.

## Diagnosis

Windows and email worked with the new password, so the account itself was fine. The S: drive was failing because it was authenticating using cached credentials for the old password, stored in Windows Credential Manager.

The "saved password" Oliver mentioned was the stale credential. Because only the S: drive was affected, the problem was specific to the mapped drive's stored credential, not the account or the network.

## Resolution Steps

1. Confirmed Windows and email sign-in worked with the new password — ruling out an account or password problem.
2. Opened a Command Prompt.
3. Listed the stored credentials to find the stale S: drive entry: `cmdkey /list`
4. Deleted the stale credential for the S: drive: `cmdkey /delete:<target-name>`
5. Reconnected the S: drive, prompting for and accepting the new password.
6. Confirmed the drive opened successfully.
7. Verified with Tyler that the S: drive was accessible.

## Outcome

- Stale S: drive credential removed using `cmdkey /delete`.
- S: drive reconnected using the new password.
- Issue confirmed fixed.

## Notes

- Cached credentials were the root cause: the mapped drive kept using the old password after the password change.
- The "saved password" is stored in Windows Credential Manager; `cmdkey /list` shows the entries and `cmdkey /delete:<target>` removes a specific one.
- The same pattern applies to any service storing its own credential (Outlook, Teams, mapped drives, scheduled tasks, mobile devices): after a password change, clear the stored credential rather than resetting the password again.
- If the S: drive still fails after deleting the credential, check the drive's target path and whether the account has permission to the share.
- Related: see the Amara and Maya mapped drive credential tickets — identical root cause and fix.
