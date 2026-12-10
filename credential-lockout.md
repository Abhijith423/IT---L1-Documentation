# Mapped Drive Credential Error and Account Lockouts – Maya

## Situation

Maya reported that her **S: drive** showed **"The user name or password is incorrect"** after a **password change on Monday**.

She could **sign in to Windows and email with the new password without any problem**. Her **account was also getting locked a couple of times a day**.

## Diagnosis

Windows and email worked with the new password, so the account itself was fine. The mapped drive was failing because it was authenticating using **cached credentials for the old password**, stored in **Windows Credential Manager**.

The stale credential was also causing the **repeated account lockouts** — every time the mapped drive tried to reconnect using the old password, it generated failed authentication attempts, which eventually tripped the account lockout policy.

## Resolution Steps

1. Confirmed Windows and email sign-in worked with the new password — ruling out an account or password problem.
2. Opened **Credential Manager** (Control Panel → User Accounts → Credential Manager).
3. Located the **stored credential for the S: drive** holding the old password.
4. **Deleted the S: drive credential**.
5. Reconnected the **S: drive**, prompting for and accepting the new password.
6. Confirmed the drive opened successfully.
7. Monitored to confirm the **account lockouts stopped**.

## Outcome

- Stale S: drive credential removed from Credential Manager.
- S: drive reconnected using the new password.
- Account lockouts stopped.
- Issue confirmed fixed.

## Notes

- **Cached credentials** were the root cause: the mapped drive kept using the old password, which caused both the drive error and the lockouts.
- **Account lockouts** a couple of times a day are a strong signal of a stale credential retrying in the background — check **Credential Manager** early.
- The same pattern applies to any service storing its own credential (Outlook, Teams, mapped drives, scheduled tasks, mobile devices): after a password change, **clear the stored credential** rather than resetting the password again.
- **Credential Manager vs `cmdkey`:** both reach the same store. The GUI method used here (Credential Manager) is fine; `cmdkey /list` and `cmdkey /delete:<target>` do the same from the command line.
- Related: see the **Amara mapped drive credential** ticket — identical root cause and fix.
