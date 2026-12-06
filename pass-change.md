# Mail Password Rejected After Password Change – Tyler

## Situation

Tyler reported that he **changed his password that morning** as prompted by the expiry reminder. Afterwards, **mail kept reporting his password was wrong**.

He had typed it **three or four times** and asked for a password reset.

## Resolution

The issue was **closed by the user** before IT action was completed.

## Outcome

- Ticket closed by the user.
- No IT-side reset or fix was recorded.

## Notes

- A common cause of this behaviour is **cached credentials**: the mail client is still holding the **old password**, so the newly changed password is rejected until the cached credential is cleared (e.g. Windows Credential Manager, or re-entering the password in the mail profile).
- Another common cause is **replication delay** after a password change — the new password may not have reached all services immediately.
- Since the ticket was **closed by the user**, it is not confirmed whether the issue resolved itself, was worked around, or remains.
- If Tyler reports the same issue again, start by checking **cached credentials** in the mail client before resetting the password.
