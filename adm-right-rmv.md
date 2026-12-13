# Admin Rights Removal – Marcus (Quarterly Access Audit)

## Situation

The quarterly access audit flagged that Marcus's account was still an administrator on his PC.

IT had granted him admin rights a while ago to update a scanner driver, and it was meant to be temporary. Marcus confirmed he no longer needed admin rights and asked for them to be taken off.

## Diagnosis

Temporary elevated access had been granted to update a scanner driver and was never revoked. This is the same pattern as a previous audit finding — temporary admin access should have an expiry/removal date set at the time it was granted.

## Resolution Steps

1. Opened **Local Users and Groups** (`lusrmgr.msc`) on Marcus's PC.
2. Opened the **Administrators** group.
3. Confirmed Marcus's account was a member.
4. **Removed Marcus's account from the Administrators group.**
5. Confirmed he retained standard user access to his normal applications and files.
6. Verified with Marcus that everything he needs still works.

## Outcome

- Marcus's account removed from the local Administrators group.
- Standard user access confirmed working.
- Quarterly access audit finding resolved.

## Notes

- Admin rights had been granted temporarily to update a scanner driver and were not revoked afterwards.
- This is a recurring audit finding — temporary elevated access should have an expiry/removal date set at the time it's granted.
- Recommend checking for other accounts with temporary admin rights granted for similar driver/software tasks.
- Related: see the Keisha admin rights removal ticket — identical scenario (temporary admin for a beta test, never revoked).
