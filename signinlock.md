# Mapped Drive Credential Error and Account Lockouts – Amara

## Situation

Amara reported that her **S: drive** showed **"The user name or password is incorrect"** since returning from leave and setting a new password.

She could **sign in to Windows and email with the new password without any problem**. Her **account was also getting locked a couple of times a day**.

## Diagnosis

Windows and email worked with the new password, so the account itself was fine. The mapped drive was failing because it was authenticating using **cached credentials for the old password**, stored in **Windows Credential Manager**.

The stale credential was also causing the **repeated account lockouts** — every time the mapped drive tried to reconnect using the old password, it generated failed authentication attempts, which eventually tripped the account lockout policy.

## Resolution Steps

1. Confirmed Windows and email sign-in worked with the new password — ruling out an account or password problem.
2. Opened a **Command Prompt**.
3. Listed the stored credentials:

   ```cmd
   cmdkey /list

   cmdkey /delete <Target>
