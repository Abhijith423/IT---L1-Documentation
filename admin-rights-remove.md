# Admin Rights Removal – Imani (Quarterly Access Audit)

## Situation

The quarterly access audit flagged that Imani's account was still an administrator on her PC.

IT had granted her admin rights a while ago to test a beta of the timesheet app, and it was meant to be temporary. Imani confirmed she no longer needed admin rights and asked for them to be taken off.

## Diagnosis

Temporary elevated access had been granted to test a beta of the timesheet app and was never revoked. This is the same pattern as previous audit findings — temporary admin access should have an expiry/removal date set at the time it was granted.

## Resolution Steps

1. Opened Local Users and Groups (lusrmgr.msc) on Imani's PC.
2. Opened the Administrators group.
3. Confirmed Imani's account was a member.
4. Removed Imani's account from the Administrators group.
5. Confirmed she retained standard user access to her normal applications and files.
6. Verified with Imani that everything she needs still works.

## Outcome

- Imani's account removed from the local Administrators group.
- Standard user access confirmed working.
- Quarterly access audit finding resolved.

## Notes

- Admin rights had been granted temporarily to test a beta of the timesheet app and were not revoked afterwards.
- This is a recurring audit finding — temporary elevated access should have an expiry/removal date set at the time it's granted.
- Recommend checking for other accounts with temporary admin rights granted for similar beta tests.
- Related: see the Keisha and Marcus admin rights removal tickets — identical scenario (temporary admin for a beta test or driver update, never revoked). This is now the third audit finding of the same kind.
