# PrintStation C33 Remote UI – Factory Default Admin Password

## Situation

During this week's **security review**, it was found that the **Northline PrintStation C33's Remote UI** still had the **factory-default admin login with a blank password**.

The request was to lock this down to the **device password standard**:

- At least **12 characters**
- At least one **upper case letter**
- At least one **number**
- At least one **symbol**

Any password meeting the standard was acceptable. The chosen password was to be recorded in the **ticket notes** and written on the **device label** so the next person on shift would not be locked out.

## Resolution Steps

1. Accessed the **Northline PrintStation C33** device.
2. Opened the **Remote UI** and logged in with the **factory-default admin account**.
3. Changed the admin password to one meeting the **device password standard**.
4. Confirmed the new password met all requirements (12+ characters, upper case, number, symbol).
5. Recorded the new password in the **ticket notes**.
6. Wrote the new password on the **device label**.
7. Logged in with the new password to confirm it worked.

## Outcome

- Factory-default blank admin password replaced with a compliant password.
- New password recorded in the ticket notes and on the device label.
- Remote UI admin login confirmed working with the new password.
- Security review finding resolved.

## Notes

- The device was still on the **factory-default admin login with a blank password** — a significant security exposure.
- New password meets the **device password standard**: 12+ characters, upper case letter, number, symbol.
- Password recorded in the **ticket notes** and on the **device label** to prevent lockout for the next person on shift.
- Worth checking **other PrintStation C33 devices** for the same factory-default condition during the security review.
