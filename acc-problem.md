# Duplicate Account Causing Missing Emails – Maya Chen

## Situation

Zoe from Communications reported that **Maya Chen** said some of her emails were going missing.

When searching the directory, Zoe found **two Maya Chens**. Maya only ever uses **one** of the accounts.

## Diagnosis

There was a **second, inactive Maya Chen account** in Active Directory.

Having two accounts for the same person caused mail routing ambiguity — some emails were being delivered to the **unused account** instead of the one Maya actually uses, which is why messages appeared to go missing.

## Resolution Steps

1. Searched Active Directory and confirmed **two Maya Chen accounts** existed.
2. Identified the **second account as inactive** — not in use by Maya.
3. Checked the inactive account for mail/mailbox configuration and any data that needed preserving.
4. **Removed the second inactive account** from Active Directory.
5. Confirmed the remaining account was correct and mail was routing to it properly.
6. Verified with Zoe/Maya that emails were no longer going missing.

## Outcome

- Duplicate inactive Maya Chen account removed.
- Mail now routes to Maya's correct account.
- Missing email issue resolved.

## Notes

- Duplicate accounts cause **mail routing ambiguity** — messages can be delivered to the account the user never checks.
- Before deleting a duplicate account, **check for a mailbox or data** attached to it (aliases, forwards, files) so nothing is lost.
- Worth checking **why the duplicate existed** (e.g. created during a rehire, migration, or name clash) to prevent it recurring.
- If other users report missing mail, search the directory for **duplicate accounts** as an early check.
